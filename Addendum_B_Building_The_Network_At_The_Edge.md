# Addendum B: Building the Network

**Version 10.0 \| May 2026**

## B.1 Trustless Design

If PollPower is going to live up to the promise in Addendum A — that 1 EBT really does equal 1 kWh, then the hardware doing the measuring has to be honest. Honest in a way that an attacker can't override, that a rural village can rely on, and that an auditor can verify after the fact.

This addendum is about the physical layer. What we put in the field, why each piece is there, and how they minimize or eliminate the trust required in the system.

## B.2 The shape of a station

A PollPower station is the physical place where energy gets sold. It consists of a solar array, a charge-buffering battery, and one or more metered outlets. Each station occupies about a 5 x 5 meter square and can be located close to any community in need of power or communication connectivity. A consumer arrives at a station, scans the QR code on the outlet with their phone, locks a deposit, plugs in the device they wish to power, draws as much energy up to what they paid for, and walks away. Real-time metering tracks every watt-hour. Any unused deposit refunds automatically to the consumer.

The station has three jobs:

1.  **Generate solar energy reliably.** Panels draw energy into batteries which exist to buffer cloudy hours and let the metered outlets deliver consistent power.

2.  **Sell that energy in measured kWh increments.** Metering hardware tracks energy usage. Registered, heavily tamper-resistant, and unique device IDs tied to the meters cryptographically sign that the energy was delivered.

3.  **Talk to the rest of the network.** Radio mesh technology at the station bounces the metering data back to the internet, where it is permanently recorded on the blockchain.

Each of these jobs is handled by a discrete subsystem, but they share a single circuit board: the **Gateway HAT**, which sits on top of a Raspberry Pi Zero 2W (a small computer) which adds the radio, sensors, and relays needed for the role. The same HAT design works whether the station is a single-outlet kiosk or a multi-outlet community center; only the peripherals change.

## B.3 The Gateway Clarity HAT

The HAT is the brain of the metering apparatus. Built around a Texas Instruments CC1352P7 sub-GHz radio chip, it provides:

- **Two metered AC outlets**, each fed through a relay and a current sensor. The CC1352P7 reads each outlet's draw in real time at sub-watt resolution.

- **A solar PV monitoring channel**, to track production into the on-station battery.

- **A battery monitoring channel**, for state-of-charge and load tracking.

- **A radio**, sub-GHz Wi-SUN at 868 MHz with internal +20 dBm power amplifier, capable of mesh communication across kilometers.

- **A tilt actuator interface**, station design includes a sun tracking feature, for adjusting the panel tilt to face the sun optimally, and to fold panels in during inclement weather.

- **Auxiliary relays** for station lighting and Starlink power cycling.

In a station, the Pi Zero 2W runs the metering software and the local web app. The HAT sits beneath the application logic and exposes a clean API: "tell me the current outlet draw."

## B.4 Hardware-attested measurement

The most important property of the metering apparatus isn't accuracy — it's **integrity**. If a meter reads 0.95 kWh when 1 kWh was actually delivered, this is a calibration issue we can fix. If a meter reads 100 kWh when 1 kWh was delivered, this is an attack. We need to make the second case impossible to fake from outside the device.

Each gateway has a tamper-resistant chip inside it (a Texas Instruments CC1352P7) that holds its own secret signing key. When the gateway is first set up, the chip generates the key on its own and locks it away in protected memory. The key is never visible to the Pi the gateway sits on, never exposed over the network, never printed anywhere. The Pi can ask the chip to sign a meter reading — "this much energy, at this time, from this session" — and the chip will sign. But the Pi cannot read the key itself, and neither can anyone with the physical device short of cracking the chip open in a lab.

This matters because it means the signature on a meter reading is evidence of something specific: the reading came from this particular piece of hardware, in this particular place, at this particular moment. It can't be forged from a copy of the firmware. It can't be replayed from a recording. To produce a valid signature you need the chip, and the chip is in the gateway.

When a session ends, the gateway signs the reading with its own key, and the signature travels onto the blockchain alongside the reading. Before minting any tokens, the contract checks that signature. If the reading was changed in transit, the check fails. Only a real reading from a real gateway gets through. This is what we mean by "honest hardware."

This technique also gives us a second useful property: **revocability**. If a gateway's hardware is physically compromised (or simply replaced), the council can revoke that gateway's key from the on-chain registry. Any future attempt to settle with a reading from that gateway will fail, even though the hardware security module still works as designed. The trust is bounded to "this specific physical device, which the council still trusts."

(See Addendum C for the contract-side verification logic, and the gateway-signing specification document for the firmware integration detail.)

## B.5 Talking across the village

Stations don't operate in isolation. The network needs them to:

- **Forward each other's settlement transactions** when individual stations lose Starlink connectivity but a neighbor still has it.

- **Coordinate energy availability** so an app can show "outlet A is busy, outlet B is free."

For this we use **Wi-SUN field area network** at 868 MHz, the IEEE-standardized sub-GHz mesh protocol. The CC1352P7's built-in power amplifier delivers ~+20 dBm, which is enough for kilometers of range on rural Kenyan terrain. The mesh is self-healing: stations route around failed nodes, and adding a new station is plug-and-play - once the radio is registered to the network, neighbors pick it up on their own.

Wi-SUN handles the **village layer**. Backhaul to the wider internet is provided by **Starlink** at the gateway level. Our regional gateways host a Starlink terminal and bridge between the local Wi-SUN mesh and the public internet. A village can have dozens of stations on Wi-SUN talking to a single Starlink-equipped gateway.

Layered on top of the physical network is **Reticulum/LXMF**, an overlay protocol that provides cryptographic addressing and store-and-forward messaging. Reticulum lets us send messages between any two endpoints in the network. A consumer paying with M-Pesa from a phone, and a producer running a station deep in a Wi-SUN-only zone, can exchange the data needed to settle a session without either needing a direct connection to the other.

## B.6 When the connection fails

A station designed for rural Kenya has to handle disconnection gracefully - and our golden rule is simple: **consumption records are never lost**.

If Starlink goes down, the station continues metering and queues consumption records locally. Energy delivery doesn't stop. When connectivity returns, the queued records sync to the chain and settlement runs.

If the gateway fails, neighboring stations continue operating independently. They route their data through alternative paths in the Wi-SUN mesh until a route to the Internet is restored.

If the local internet drops entirely (village-level outage), the Wi-SUN mesh keeps working. Consumer apps connected to the local Wi-Fi can still complete sessions; settlement gets queued and runs when external connectivity returns.

Each station maintains 30 days of local storage for consumption records and settlement state. The central infrastructure keeps permanent records with encrypted backups, hosted on Kenyan soil to comply with data sovereignty requirements.

## B.7 Security posture

PollPower's security posture is built around three principles:

1.  **No public endpoints.** All external services are accessed via outbound connections from the network. The central infrastructure is not exposed to the public internet; even our own admin tools come in through a hardened tunnel. There is no surface for a remote attacker to scan.

2.  **Hardware-backed keys at every level.** The gateway hardware security module secures the meter signing key. The PollPower governance multi-sig uses Tangem hardware rings (CC EAL6+ certified secure elements) for admin signatures. The off-chain Meter Authority Service holds its key in encrypted-at-rest storage during pilot, with a clear migration path to an hardware security module in production. No production key lives in software memory beyond the moment of use.

3.  **Audit-ready logs.** Every settlement, every governance action, every rate change is recorded on chain (where audit is permanent and public) and in our internal logs (where the original network event is retained). VASP regulators who request an audit trail get a complete one.

The security model is "verify the math." Every claim in this whitepaper that hangs on a cryptographic primitive — meter integrity, multi-sig governance, in-circuit signature verification — is something an outside party can confirm with publicly-accessible tools.

## B.8 Identity and KYC (Know Your Customer)

When a consumer downloads the PollPower app, their registration creates a Midnight wallet. The wallet's coin public key is bound to the user through Smile ID — a Kenyan identity verification provider — using government ID (national ID, passport, alien card) and a live selfie match.

Their wallet seed is generated on-device at KYC. The seed is encrypted with a PIN the user picks during onboarding, and the user receives a recovery phrase to keep safe. We are actively working toward cooperative-trustee recovery, where loss of phone is genuinely not loss of wallet — but at pilot launch, the phrase remains the canonical backup.

Producers go through a more intensive onboarding: in addition to the consumer-grade KYC, they sign a Cooperative Member Agreement that establishes their producer status, their meter ownership, and their share of any cooperative pool they participate in.

Both identity paths are designed to take less than 10 minutes from app install to first transaction-eligible state. This is an incredibly fast turnover time from registration to usage, compared to traditional crypto-based FIAT linked systems.

## B.9 What we expect to learn

The Phase 1 pilot is a 100-household deployment in Kenya. The point of running it isn't to prove the technology works — we know it works, the components are off-the-shelf and the integration is engineering. The point is to learn:

- **Where the actual UX friction lives** for consumers paying via M-Pesa to receive solar energy through metered outlets.

- **What real consumption patterns look like** when energy is priced clearly and deposit-refunded transparently — versus the current Kenyan baseline of unpredictable utility billing and informal payment systems.

- **What goes wrong, in the field, that we didn't predict.**

What comes after the pilot — expanded coverage, new use cases, regional growth into East Africa — is shaped by what the pilot teaches us. The hardware specification and protocol design were built to be expandable, but the Bill of Materials commitment and field deployment for any next phase wait until the current deployment shows us what to optimize for.

## B.10 Where to read more

- **Addendum A — Why Energy Becomes Money** — the economic premise that this hardware serves.

- **Addendum C — Making Trust Unfakeable** — what happens to a gateway's signed reading once it reaches the chain.

- **Addendum D — A Day in the Network** — the user experience these systems deliver.

- **Addendum E — The Economy We're Building** — pilot economics, deployment plan, and growth projections.

If a single line summarizes this addendum: **the measurement of energy is a fact the hardware enforces, not a number anyone in the chain — consumer, producer, or PollPower — is trusted to report honestly.**
