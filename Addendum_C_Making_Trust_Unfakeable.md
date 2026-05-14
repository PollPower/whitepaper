# Addendum C: Making Trust Unfakeable

**Version 10.0 \| May 2026**

## C.1 The thing we're trying to prevent

Imagine you're an attacker who has decided to steal value from PollPower. Your goal: get EBT into your wallet that doesn't correspond to any real energy you delivered.

The least complex version of the attack is to just write a database entry claiming you produced energy. That will fail immediately because EBT lives on a public blockchain, and we don't have a database to write to that would trigger the minting event.

The next level of attack is to try to compromise PollPower's own settlement key and submit a settle() transaction code claiming you produced energy. If our system worked the way most systems work — with a single privileged operator key — this could succeed. The chain would happily mint to whichever wallet you specified and we’d have no defense.

So our threat model is straightforward: **single-key compromise must not be able to fabricate energy production**. This addendum is about how we make that true.

## C.2 The trust hierarchy

Three independent parties have to agree before EBT mints:

Council (council approves: "we trust this gateway hardware")\
│\
v Council ceremony adds gateway pubkey to ProducerRegistry\
│\
Meter Authority (authority confirms: "this gateway is approved right now")\
│\
v Authority issues short-lived attestation\
│\
Gateway (gateway signs: "this is the real reading")\
│\
v Hardware secure element produces the session signature\
│\
EBT Contract (verifies all three; mints only if all valid)

Each layer is independent and each holds keys the others don't, so compromising one doesn't affect the others. Even compromising two of three keys will still fail to validate energy production - all keys in the chain must match or EBT will not mint.

The contracts that implement this hierarchy are deployed and operational on the Midnight blockchain (Preview network) as of May 2026. Every claim that follows in this addendum can be verified against the live contract state, not just against PollPower's word.

## C.3 The council

The **council** is the human governance body of the network. In the pilot, it consists of five admin keys held in Tangem hardware rings each council member can wear — small NFC devices with CC EAL6+ certified secure elements that hold an Ed25519 keypair internally. Tapping the ring against a phone produces a signature; the private key never leaves the physical ring.

The council's job is slow and deliberate. It sets the rules of the system and the people authorised to operate it within those rules. The council's responsibilities are:

- Designate the Meter Authority — the operational service that approves individual gateways

- Approve a new producer for the on-chain ProducerRegistry

- Revoke a compromised producer, Authority, or council key

- Adjust network parameters that require ceremony rather than continuous operation.

- Authorise contract upgrades or emergency procedures.

The council does not approve individual gateways. That responsibility is delegated to the Meter Authority because gateway provisioning happens too often in the field to gate every install on a multi-party ceremony. The Authority operates within the trust granted to it by the council; if the Authority is ever compromised, the council revokes it.

Council decisions require a **3-of-5 threshold**. Three of the five rings must independently sign the same proposed action before the chain accepts it. A single ring's compromise such as a physical loss, theft or malicious operator, cannot unilaterally do anything.

The 3-of-5 rule isn't a policy. It lives in code, on chain. The contract holds the five admin keys and the rule itself, so even PollPower can't override it without three of the five signatures lining up. Anyone can read the contract; anyone can submit a proposal; anyone can trigger an approved action once it's been signed three times.

C.4 The Meter Authority

The council can move slowly because it doesn't need to make frequent decisions. The actual **per-session attestation** of "is this gateway currently approved to produce energy" needs to happen continuously, in real time, for every settlement. Doing that with a 3-of-5 council ceremony per session would take days. We need an operational layer that's faster.

That layer is the **Meter Authority Service**. It is an off-chain service operated by PollPower that holds a single Ed25519 keypair and issues approvals of meters on the network. The Meter Authority's pubkey is recorded in the EBT contract's state — placed there by council ceremony — and the contract verifies the authority's signature in-circuit before minting.

The flow is straightforward:

1.  A gateway sends a session reading to the settlement relayer.

2.  The relayer asks the Meter Authority Service: "is this gateway approved? give me an attestation."

3.  The authority checks its database (which gateways has the council approved?), and if the gateway is in the approved set, signs with its private key.

4.  The relayer bundles the gateway's signed reading with the authority's signed attestation and sends both into the EBT contract's settle() call.

5.  The contract verifies both signatures in-circuit. If either fails, no EBT mints.

The consequences of the meter authority’s compromise is bounded. Its key signs attestations that expire within hours. If the authority key is compromised, the council can ceremony-revoke and replace it.

Critically, the authority cannot fabricate energy production. It can only attest — saying "this gateway is currently approved." It cannot claim that energy was delivered, nor can it sign for a gateway that isn't in its approved set. The hardware-side signature still has to come from real metering hardware, which the authority does not control.

## C.5 The gateway

The third signature in the chain of approvals comes from the gateway itself, and this one is the bedrock. Every other signature is verifying that some authority blesses the gateway; the gateway's own signature is verifying that **the energy was actually delivered**.

The gateway's signature is what makes the meter reading impossible to deny later. Together, the signature, the reading itself, and the gateway's public key — which the council registered when the gateway was approved — give any auditor everything needed to verify the chain of custody.

This is what we mean by **hardware-attested measurement**. The trust isn't "PollPower says the meter is honest." The trust is "the cryptography proves this meter signed this reading."

## C.6 What the EBT contract actually does

When the contract’s settle() code is called with the three signatures bundled in, the contract runs through the following in-circuit checks. Any failure aborts the mint:

1.  **The contract is initialized.**

2.  **The amount is positive.** No zero-energy settlements.

3.  **The session has not already been settled.** A \_settledSessions Set tracks every sessionID that has minted EBT. Replay produces a chain-rejected transaction.

4.  **The Meter Authority's attestation has not expired.** Compares expiresAt against the chain's actual block time — the *chain's* clock, not the caller's. Even if the caller lies about the current time, the chain knows.

5.  **The Meter Authority's signature verifies.** The contract has the authority's key in record; it verifies the attestation against that key via the off-chain witness pattern.

6.  **The gateway's signature verifies.** The contract uses the gateway key from the attestation (which the authority just signed) to verify the gateway's session signature.

7.  **The EBT minting split amounts (producer, operations, dividend, Global DAO) match the policy.**

Only if all seven checks pass does the contract execute the mint:

- 1 EBT (split per policy) is added to the four recipient accounts.

- \_totalSupply increments.

- The sessionID is added to \_settledSessions.

- A settlement counter increments for accounting.

The contract's state is intentionally minimal. It doesn't store a list of approved meters (the approved-gateway list lives off-chain in the Meter Authority's database; the contract just verifies signatures from the authority). It doesn't track historical readings (those are off-chain after settlement). It only stores what's needed to enforce future settlements: balances, total supply, settled sessions, the authority pubkey, the split policy, and the recipient addresses.

## C.7 PollPower’s Claim

PollPower's claim is that the mint path is gated by independent parties whose roles cannot be combined: the gateway's chip signs the reading, the Meter Authority signs the gateway's approval, and a 3-of-5 council multi-signature gates who can receive the mint. The first two are verified on the blockchain inside the settlement circuit; the third is enforced by the contract's design. No single key, including PollPower's, can complete the path alone.

## C.8 Where to read more

- **Addendum A — Why Energy Becomes Money** — what these contracts are securing.

- **Addendum B — Building the Network** — the physical hardware that produces the gateway signature.

- **Addendum D — A Day in the Network** — what these contracts feel like to use.

- **Addendum E — The Economy We're Building** — the institutional setup (Pawacoin, cooperatives, regulatory) that surrounds the cryptographic core.

If a single line summarizes this addendum: **single-key compromise of any party, including PollPower, cannot fabricate energy production. Three independent keys must agree, in-circuit, before any EBT mints.**
