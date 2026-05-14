# Addendum D: A Day in the Network

**Version 10.0 \| May 2026**

## D.1 What participation actually looks like

A whitepaper full of architecture diagrams can hide whether the system is something a person would actually want to use. This addendum is about the lived experience: what it feels like to be a consumer paying for energy, a producer earning from it, and a customer with a question that needs answering. The architecture is in service of these moments.

I'll take you through the four roles that interact with the network in Phase 1: the consumer, the producer, the operator (us, PollPower), and the regulator. Each gets a section and describes what the actual experience is like.

## D.2 The consumer's day

Imagine a woman named Amara living in a village outside Naivasha, Kenya. She has a smartphone (a low-end Android that took her three months to save for), an M-Pesa account, and a small business selling fruit at the local market. She needs to charge her phone and run a small radio at her stall during the day. Before today, that meant either paying a kiosk operator a flat fee per device (no metering, no transparency, sometimes she got cheated), or buying kerosene for a battery-powered lamp.

Today she walks past a PollPower-branded outlet at the market center. There's a QR code on each socket. She scans the one nearest her stall.

The PollPower app — which she installed last week after a friend showed it to her, completed Smile ID verification in 7 minutes, and forgot about — opens to a session screen. It shows: outlet number, current rate (32.20 KES per kWh), estimated cost for one hour of charging her devices (small, less than a kerosene lamp would cost). She enters how much she wants to deposit for the charge service. The app asks for confirmation, then triggers an M-Pesa payment from her wallet. The deposit locks into the network's escrow contract on the blockchain.

She plugs in her phone, charging at about 18 watts, and her radio playing music for the customers — say 10 watts. The app shows her, in real time, how much energy she's drawing. She watches her deposit decrease slowly. She stops paying attention; she's selling fruit.

Three hours later she packs up to go home. She unplugs both. The app notices the load drop and prompts: "End session?" She taps yes. The contract settles: she paid for the energy she actually used (about 0.08 kWh, costing her ~2.70 KES), and the rest of her deposit refunds back to her M-Pesa wallet within seconds.

That's the consumer's day. The architectural sophistication of the system is invisible to her. She paid for what she used, credited for what she did not, while using the payment rails she’s already accustomed to (Mpesa).

## D.3 The producer's day

Now imagine a man named Joseph. He lives near Karatina, Kenya, where land is cheaper and roof space is abundant. Six months ago he installed a 3kW solar array on his shed roof, paid for partly through a co-op loan, partly through savings. He attached one of PollPower's metered outlet stations to the array. He completed producer onboarding: the more thorough KYC, the Cooperative Member Agreement and the binding of his shed's energy access point to his individual wallet.

Joseph's shed sells energy during daylight hours. Anyone who comes to his shed with a phone can plug in to the metered outlet station and consume energy at the network's rate. The metering happens automatically; the gateway HSM signs each session; the settlement runs on the blockchain.

What Joseph sees: every time someone consumes energy from his shed, an EBT lands in his wallet. He can watch this happen in his app. By end of day, his app shows him: today, my shed delivered 7.4 kWh; I earned about 7.4 EBT (technically 6.43 EBT after the 86.96% producer slice; the math is shown in his app), and all that was earned is redeemable at the locked rate of 32.20 KES per EBT minted today, for a total of about 207 KES.

Joseph's choice, every day, is what to do with those EBT.

He can **redeem them for KES**. The KES lands in his M-Pesa account within minutes at the locked rate. This is what most producers will do most of the time — they need shillings for things they pay for in shillings like school fees, food, and business supplies.

He can **hold them as savings**. Each EBT is denominated in the work that went into producing it. If the Kenyan shilling weakens against international currencies (as it has done historically, and will likely continue to do), Joseph's EBT-denominated savings retain their kWh value. His savings are immune to the inflation that has eaten Kenyan savers' wealth for decades.

He can **spend them on energy elsewhere on the network**. If he travels, he can use his EBT at any other PollPower network stations to power his own devices at the 1 EBT = 1 kWh floor.

He can also **use them to pay other network participants**. If a barber or tailor on the network accepts EBT pricing for services, Joseph can transact in the energy economy directly, without converting to KES.

What Joseph notices over time is that his earnings are predictable. The rate per kWh he earns is the same every day. There's no haggling, no late payment, no payment to him that mysteriously vanishes. If his shed has problems (a panel cracks or a meter fails), the symptoms show up immediately in his app where in this case he can see production has dropped. He can call PollPower's support and if they need to send a technician, the dispatch is logged with no extra effort required.

What he also notices is that the network is fair. The producer split is the same for every meter on the blockchain.

## D.4 The operator's day

PollPower is the operator. Our role is making sure the network functions: hardware deploys correctly, the chain stays in sync, the Meter Authority signs attestations on time, customer issues get resolved, and the council ceremonies happen when they need to.

What our operations day looks like:

**Monitoring.** A dashboard shows: stations online, chain settlement throughput, support ticket volume, M-Pesa integration health. We aim for 99.5%+ station availability during pilot. Every metric has a runbook for what to do if it crosses a threshold.

**Customer support.** Tickets flow into a support queue, dual-language (English / Swahili), with bilingual agents. Most issues are simple: how do I top up my deposit? where's my refund? did this station charge me correctly? Some are complex: I think my meter is wrong; my settlement didn't match what I saw in the app. Complex tickets follow a specific dispute-resolution flow that ends in either a refund or a clear explanation backed by on-chain evidence.

**Field operations.** A small team of technicians, based regionally, deploys new stations, services existing hardware, and handles physical incidents. Each technician has a tablet with their station inventory and dispatch queue.

**Council coordination.** When the council needs to act — a meter authority rotation, a parameter change — the council coordinator (a PollPower role) drafts the proposal, sends it to all five admin members through their secure channel, and tracks signature collection. Once 3 of 5 sign, the ceremony executes.

**Regulatory liaison.** A dedicated person handles ongoing communication with the Capital Markets Authority (CMA) under Kenya's VASP framework, plus any Energy and Petroleum Regulatory Authority (EPRA) and Communications Authority (CA) touchpoints. Compliance documentation is exported from on-chain records on request, in formats regulators can consume.

## D.5 When something goes wrong

Disputes are inevitable. Our system is designed so that when a dispute happens, both parties have access to the same evidence, and that evidence leads to the same conclusion.

**A consumer disputes a charge.** Through the support flow, they describe what happened. Our agent pulls the blockchain record for the session: gateway key, signed reading, settlement transaction. The agent reviews the consumer's app log against the chain's record. If the chain agrees with the consumer's claim (the kWh is wrong, the deposit didn't refund, the settlement landed wrong), the agent processes a refund directly to the consumer's M-Pesa account from PollPower's operational account. The chain doesn't care whether the operator refunds — it just records the original settlement; refunds are PollPower's customer-experience commitment, not a blockchain-level mechanism.

**A producer disputes a settlement.** Same process in reverse: the agent pulls the chain blockchain record and compares it to what the producer expected. Most producer disputes turn out to be calibration drift on a meter (where their actual delivery was lower than they thought) rather than the chain misbehaving. We send a technician to recalibrate the device as necessary.

**A station outage.** The customer is at the outlet and the app says “session in progress”, but the outlet isn't powering on. They call customer support. Our agent confirms the station is offline (real-time monitoring), apologizes, and either refunds the consumer's deposit (if the deposit hadn't yet locked) or queues a credit (if the deposit had locked). We dispatch a technician as required.

**A regulatory inquiry.** The regulatory authority in Kenya, the Capital Markets Authority, asks for a specific record — a particular consumer's transaction history, a certain producer's earnings or any settlement's details. We pull the blockchain evidence, format it for the regulator and deliver it within the agreed timeframe.

Disputes resolve against the same record that every party to the network can read for themselves — which means a consumer who's wrong can be shown why, a producer who's right doesn't have to argue, a regulator who needs proof doesn't have to ask politely, and at no point does anyone need to take PollPower's word for any of it.

## D.6 The Solar Dividend

Every settlement on the network reserves 1.86% for the **Solar Dividend Fund**. About 0.0186 EBT per kWh delivered — roughly 0.60 KES at current rates — set aside automatically, on chain, for households who can't yet afford to pay for energy directly.

The fund pays for their meter access. A qualifying household can plug in and draw energy without locking a deposit; their session draws against the dividend's balance instead. As the network grows, the fund grows with it. The more energy delivered across the network, the more energy is freely available to people who otherwise wouldn't have it.

This is a structural part of the network's design - a programmed split baked into the minting event. PollPower's growth path runs through people who don't currently have reliable energy access — the same people inflation-eroded savings have been hardest on. Giving them baseline access first lets them participate in the broader economy that PollPower is building. A network that serves only people who can already pay leaves most of the addressable market unserved.

The pilot deployment partners with local cooperatives and community organizations to identify qualifying households. As the network reaches scale, the long-term aim is for the fund to cover baseline household electrification — lighting, cooking, phone charging — for the lowest-income decile in any region we operate in.

The mechanism is on chain from day one. The dividend cannot be quietly defunded by an operator who's having a bad quarter, because no operator controls it: the split is enforced in-circuit by the EBT contract.

## D.7 The regulator's day

Kenya's Virtual Asset Service Providers Act (No. 20 of 2025) created the legal framework that PollPower operates under. The Capital Markets Authority is the licensing authority.

Our regulatory engagement, day to day, looks like a normal regulator-licensee interaction: documentation requests, compliance reviews, periodic audits. The technology is unusual; the regulatory engagement is not.

## D.8 What the experience adds up to

For a consumer: a way to charge her phone and run her radio without being cheated. For a producer: a way to earn predictable income from his solar panels, with savings that can't inflate away. For us: a system that runs without requiring us to be trustworthy. For Kenya's regulators: a fully auditable network with a clear compliance story.

Each of those is a different reason to participate. The network's job is to make all four work simultaneously. None of them require any of the others to compromise. That alignment is rare. It's why this approach feels worth the investment to build.

## D.9 Where to read more

- **Addendum A — Why Energy Becomes Money** — the economic model that makes these everyday transactions feel different from existing payment systems.

- **Addendum B — Building the Network** I— the hardware that delivers the experience described here.

- **Addendum C — Making Trust Unfakeable** — the protocol guarantees that back the consumer experience.

- **Addendum E — The Economy We're Building** — pilot economics, growth model, regulatory licensing path, cooperative producer structure.

If a single line summarizes this addendum: **the architecture exists in service of moments where a consumer plugging in their radio at the market and a producer watching his savings grow in physics rather than promises.**
