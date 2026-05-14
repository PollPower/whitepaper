# Addendum E: The Economy We're Building

**Version 10.0 \| May 2026**

## E.1 What this addendum is for

The first four addenda explain the economic logic, the hardware, the cryptographic guarantees, and the lived experience of the network. This one is about the institutional shape that surrounds them — the legal structure, the regulatory licensing, the cooperative model that organizes producers, the pilot economics, and the path from the first hundred households to the network's longer-term reach.

If the earlier addenda answers "what is PollPower?", this one answers "how does it actually function as a business and what does it become as it grows?"

## E.2 The regulatory framework

PollPower is built to operate under Kenya's **Virtual Asset Service Providers Act (No. 20 of 2025)** and the Draft VASP Regulations of 2026. This is what is the country's framework for crypto-asset issuance, exchange, and custody. The Capital Markets Authority (CMA) is the licensing authority.

**Token classification.** EBT is registered as a tokenized real-world asset representing verified solar energy consumption rights. This is meaningfully different from a fiat-referenced stablecoin. PollPower's reserve obligations are met structurally (the KES pool is solvent by minting construction; see Addendum A) rather than as held capital.

**Two licensed entities.** The PollPower platform comprises two distinct legal entities, each pursuing its own VASP license:

- **Poll Power Limited** — the issuer of EBT, classified as a Virtual Asset Offering Provider (Tokenization). Operates the metering infrastructure, the Meter Authority Service, and the council governance.

- **Pawacoin Limited** — the regulated KES↔EBT exchange, classified as a Virtual Asset Exchange. Operates the secondary-market exchange where producers redeem EBT for KES and where consumers can acquire EBT for use in EBT-priced services.

The two entities operate as legally distinct structures with separate boards, separate accounts, and separate operational decision-making.

**KYC (Know Your Customer) and AML (Anti-Money Laundering).** Every wallet on the network is bound to a Kenya-government-ID-verified identity through Smile ID. PollPower maintains AML controls under the Proceeds of Crime and Anti-Money Laundering Act, with transaction monitoring, suspicious activity reporting, and OFAC/sanctions screening on every wallet.

**Data sovereignty.** Consumer data and transaction history are processed within Kenya's borders, hosted on Kenyan infrastructure with encrypted backups.

**Audit and transparency.** Every settlement, every governance action, and every rate change is recorded on the blockchain. Audit trails are derivable from chain state without reliance on internal logs that PollPower controls.

**Capital and liquidity.** PollPower maintains capital reserves sufficient to absorb operational shocks: gateway hardware replacement, customer refunds, regulatory penalties and M-Pesa integration costs. The KES settlement pool is solvent by construction.

**Consumer protection.** The refund mechanism is automatic at the contract layer — escrow refunds the consumer's unused deposit at the end of the session, in the same transaction that settles the producer's earning. Disputes are resolved against on-chain evidence rather than against opinion. There are no hidden fees and no transaction surcharges to the consumer.

## E.3 The cooperative producer model

A producer in the PollPower network is not necessarily an individual. The network is built so that **every producer is, formally, a cooperative, even if a cooperative of one**. Some cooperatives have one member (a single homeowner with solar panels). Some have many members (a village energy collective, an investor-financed solar farm with multiple stakeholders, a community-owned generation site). The structural template is the same for both. There are three reasons for this.

**Legal recognition.** Kenyan cooperative law has well-developed precedent for SACCOs (Savings and Credit Cooperative Organizations) and other producer cooperatives. By framing every producer as a cooperative — even a single-person cooperative — PollPower benefits from this established legal framework rather than inventing producer structures from scratch.

**Capital flexibility.** Even a single homeowner who self-finances their solar panels may want to add investors later. The cooperative-of-one structure means that adding investors means changing the division of ownership; it doesn't require restructuring the producer's relationship with the network.

**Inheritance and succession.** When a producer dies, retires, or sells their solar infrastructure, the cooperative continues to operate. When members are added; ownership shares are reallocated. The on-chain producer wallet doesn't change identity. Settlement continues uninterrupted.

### E.3.2 How the ownership table works

A cooperative is identified by a single shared wallet on the blockchain — its **producer wallet**. Settlement mints flow into that wallet via the EBT contract's settle() function. Distribution to individual members happens through the cooperative's multi-signature attested off-chain ownership table.

The ownership table is a list of percentages that represent each member's share of the cooperative's incoming EBT. Cap tables can include sub-cooperatives — a parent cooperative with members that are themselves cooperatives. This supports investment hierarchies and corporate-style ownership structures for larger cooperatives.

PollPower operations maintains the cap table records during the pilot. This is the "Phase 1" mode of cooperative governance: trust in the operator. As the network matures, ownership tables will move onto the blockchain into a cooperative-governance contract that supports self-administered share changes through quorum-signed transactions. At that point, PollPower stops being a trusted custodian of cap-table records; cooperatives self-manage entirely.

### E.3.3 KYC partition

Every ownership table member must be individually KYC-verified to receive EBT directly. Members who have completed individual KYC receive their proportional slice immediately on settlement. Members who have not yet completed KYC have their slice held in a per-cooperative escrow with a 90-day claim window. After 90 days, unclaimed escrow forfeits to the cooperative's collective treasury per the cooperative's bylaws.

### E.3.4 Allocation, reallocation, and lockup

Adding a new member to a cap table, removing a member, or changing share weights all happen through cooperative signatory action. Bylaws define the threshold required (typically a majority of signatories, but cooperatives may require unanimity or supermajority).

The share table can't be changed instantly. Every proposed change — issuing new shares, transferring existing ones, restructuring — is published immediately, then sits in a 7-day public review window before it becomes effective. The delay is deliberate: it means no member, regulator, or council member ever finds out about a share-table change after it's too late to object.

Any settlements completing during the lockup follow the prior cap table; settlements after expiry follow the new one. This gives all members notice of changes and time to object through the cooperative's dispute mechanism.

### E.3.5 Exit, inheritance, dissolution

A member who wants to exit the cooperative can sell their shares to another member, sell them to a new joining member (subject to cooperative bylaws), or return their shares to the cooperative's collective treasury (in exchange for compensation determined by the cooperative's bylaws). Exit is processed as a standard share-change event subject to the lockup. The exiting member retains their already-distributed EBT balance; only future mints are affected.

When a member dies, their cap-table shares pass through normal estate processes. The platform does not autonomously transfer shares; an heir must provide proof of inheritance to the cooperative, complete the individual KYC sign up / verification process if not already verified, and be added to the share table by cooperative signatories via standard share-change procedure.

A cooperative dissolves when its signatories execute a dissolution event subject to its bylaws. On dissolution, outstanding settlements complete normally per the cap table at settlement time, the cooperative's collective treasury distributes pro-rata to current members, the cooperative's wallet closes, and member individual wallets retain their balances.

### E.3.6 Cooperative voting models

ACooperatives adopt one of several voting models in their bylaws:

- **One-member-one-vote** (platform default) — democratic; matches Kenyan SACCO tradition

- **One-share-one-vote** — capital-weighted control

- **Delegated** — members delegate voting power to elected representatives

- **Custom** — cooperative-specific model defined in bylaws

The platform recommends one-member-one-vote by default but does not mandate it. The chain enforces only the signature threshold; voting model resolution happens off-chain or in future on-chain governance contracts.

## E.4 The economic shape

The Phase 1 pilot is a 100-household deployment in Kenya, designed to validate unit economics and demand before broader rollout. The economic shape, at a structural level, is this:

**Producer income** comes from two sources: direct retail energy sale (consumer plugs in, pays per kWh, producer's split mints to their cooperative wallet) and — increasingly as the network matures — EBT-denominated services hosted on the producer's infrastructure (Wi-Fi access, milling, refrigeration, charging-as-a-service, and other use cases that consume energy as one input among many. The retail energy portion anchors the network's value claims; the services portion is where the bulk of producer income flows over time, because services price on consumer value rather than on energy cost alone.

**Operator income** is the 8.70% operational margin on every settlement — every kWh minted into EBT. As EBT becomes useful as money in the local economy — accepted by shopkeepers, mechanics, boda drivers — demand for EBT grows. The settlement channel stays narrow (only energy mints), but the volume flowing through it scales with the broader utility of the token.

**Cost structure** is dominated by the field-deployment phase: hardware acquisition, technician dispatch, regulatory setup, customer support staffing. Once a station is deployed and operating, marginal cost per settlement is small (gateway connectivity, M-Pesa fees). The economics improve with scale.

## E.5 Expansion beyond Kenya

The Phase 1 pilot is built to validate the model in Kenya. Successful pilot completion enables:

**Phase 2 (mid-2027): scale within Kenya.** Expand from 100 to 1,000 households, deepen producer-network density, validate the secondary EBT-denominated services market, complete full VASP licensing for both PollPower Energy Ltd. and Pawacoin Limited.

**Phase 3 (2028+): regional expansion to East Africa.** Tanzania, Uganda, and Rwanda are the natural next markets — they have similar regulatory environments, similar energy access challenges and similar mobile-money infrastructure (M-Pesa equivalents). Each new country gets a country-specific token (EBT-TZ, EBT-UG, EBT-RW) anchored to the local fiat at the local consumer rate.

## E.7 Risks and what we're watching

**Regulatory delay.** Kenya's VASP licensing framework is not yet decided; the Capital Markets Authority is building its own processes for evaluating applicants. Licensing could take longer than the pilot timeline assumes.

**Energy market volatility.** If Kenya's grid rates change significantly, our consumer rate may need to track. The mechanism for rate changes is governance ceremony; the blockchain handles it. The risk is misjudging the market reaction to a rate change.

**M-Pesa integration changes.** PollPower's payment rail depends on M-Pesa. M-Pesa's API and pricing are stable but not under our control. Mitigation: integration with multiple payment providers as the network grows, plus the EBT-direct-payment path which doesn't require M-Pesa at all.

**Hardware supply chain.** The CC1352P7 (gateway radio chip) has had supply allocation issues historically. Mitigation: design supports a pin-compatible alternative (CC1352R) if needed, and stations can be built with limited backstock to absorb supply hiccups.

**Trust collapse from a single bad incident.** A network whose core claim is that no single party has to be trusted can still lose a year of credibility in an afternoon. What we can promise is that the evidence is on the blockchain before an incident, the record is public, and the response always has the community as the priority.

## E.8 What success looks like

PollPower succeeds when:

- **EBT provides evidence of an alternative economic model that is effective, self-sustaining, and in service to all of humanity.**

- **The Solar Dividend Fund** is providing baseline electrification to the lowest-income groups in every region we serve

- **A measurable fraction of EBT transactions** are non-energy services, indicating that EBT is functioning as a unit of account.

- **Independent audits** Independent audits compare the on-chain record against the network's own reporting: revenue, settlement splits, and disputes resolved in consumers' favor all reconcile.

## E.9 Where to read more

- **Addendum A — Why Energy Becomes Money** — the economic premise.

- **Addendum B — Building the Network** — the hardware that makes settlement honest.

- **Addendum C — Making Trust Unfakeable** — the cryptographic guarantees that constrain operator behavior.

- **Addendum D — A Day in the Network** — the user experience the institutional structures support.

If a single line summarizes this addendum: **PollPower is a regulated energy economy whose growth runs through cooperatives, aligns with Kenya's emerging digital-asset framework, and is structurally designed to remain honest as it scales.**
