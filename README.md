# PollPower White Paper

**A Renewable Energy Economy on Midnight**

This repository is the canonical, citable source for the PollPower White Paper and its addenda — the design rationale, architecture, and economic model behind a verified-renewable energy network being deployed in rural Kenya.

The work is published under [Creative Commons Attribution 4.0 International (CC BY 4.0)](./LICENSE). You may reproduce, translate, adapt, and redistribute it, in whole or in part, with attribution.

---

## What's in this repository

This release publishes the **thesis** of PollPower — the Preface and six Addenda that explain what the project is, how it works, and why the architecture is shaped the way it is.

The formal Kenya VASP-aligned regulatory disclosure document is a separate work product (see *Forthcoming* below).

| Document | What it covers |
|---|---|
| [Preface](./Preface.md) | Why this paper exists, who built it, and what it asks of the reader. |
| [Addendum A — Why Energy Becomes Money](./Addendum_A_Why_Energy_Becomes_Money.md) | The economic logic of pegging a token to the kilowatt-hour. Why physics-anchored units behave differently from fiat. |
| [Addendum B — Building the Network at the Edge](./Addendum_B_Building_The_Network_At_The_Edge.md) | Hardware, mesh topology, gateway architecture, and field-deployable unit economics. |
| [Addendum C — Making Trust Unfakeable](./Addendum_C_Making_Trust_Unfakeable.md) | Hardware attestation, multi-party gating (council + authority + meter), and the cryptographic spine that makes mints non-forgeable. |
| [Addendum D — A Day in the Network](./Addendum_D_A_Day_In_The_Network.md) | A walk-through of a single household's interaction with the network, beginning to end. |
| [Addendum E — The Economy We Are Building](./Addendum_E_The_Economy_We_Are_Building.md) | Cooperative ownership, settlement flows, member dividends, and rate immutability. |
| [Addendum F — The Wider Implications](./Addendum_F_The_Wider_Implications.md) | Power Purchase Agreements, carbon credits, distributed grid services, cross-border energy trade, and the platform-layer thesis. |

PDF and .docx exports of every document are in [`export/`](./export/).

### Companion analytical study

Alongside the descriptive whitepaper, an analytical companion document is published in [`study/`](./study/):

| Document | What it covers |
|---|---|
| [Tokenomics and Long-Run Societal Outcomes Study v11](./study/Tokenomics_and_Societal_Outcomes_Study_v11.md) | Rigorous structural analysis of the EBT system: parameter inventory and sensitivity, equilibrium at scale, failure modes, comparison to WIR / stablecoins / Odum, adoption scenarios, distributional effects, macroeconomic interactions, cross-border dynamics, collapse analysis, and political-economy posture. |

The Whitepaper describes **what PollPower is**. The Study analyzes **how it behaves under scrutiny**. Read the Whitepaper first.

### Forthcoming

**PollPower White Paper — Kenya VASP-aligned regulatory disclosure** (working title, version 10.x)

The formal regulatory disclosure document, addressed to the Capital Markets Authority of Kenya and prospective offerees of the Energy-Backed Token (EBT), is being held back from public release until the Draft VASP Regulations, 2026 are finalized.

Publishing a "compliant" disclosure against draft rules would either commit prematurely to provisions that may change, or require continuous reissue. Aligning with the regulator's own timeline is the appropriate posture.

When the regulations are finalized, the corresponding white paper will ship as a numbered version bump (e.g. `v10.1`) with a clear changelog and the same CC BY 4.0 license.

---

## Citing this work

If you reference this work in academic, journalistic, or policy contexts, please cite as:

> Lobb, Garrett. *PollPower: A Renewable Energy Economy on Midnight (White Paper v10.0)*. May 2026. Published under CC BY 4.0. https://github.com/PollPower/whitepaper

A `CITATION.cff` file is provided for tools that consume citation metadata.

---

## Status and authoritative source

This repository is the public, citable source. Operational mirrors are maintained at:

- `https://pollpower.energy/whitepaper` (canonical web version)
- Internet Archive Wayback Machine (immutable snapshot)
- Software Heritage (immutable code/document archive)
- SSRN (academic preprint, citable identifier)

In the event of any discrepancy between mirrors, this repository's tagged release is authoritative.

---

## Contributing

This is a published work, not an open-development project. We do not accept content pull requests against the main branch. If you have:

- **Found a factual error** — open an issue. We will publish errata.
- **Suggested a clarification** — open an issue. Substantive revisions ship as numbered version bumps with changelog.
- **Translated the work** — open an issue with a link to your translation. We will list it.

---

## Companion repositories

The smart contracts that enforce the rules described in this whitepaper are published openly:

- **[`PollPower/contracts`](https://github.com/PollPower/contracts)** — the Compact source for the Energy-Backed Token (EBT v8), TariffRegistry, Living Dividend v3 and the hardware-ring council (Multisig v8, 2-of-3), live on Midnight Preprod since 2026-11-26, with on-chain addresses, explorer links and design notes. Earlier generations (ProducerRegistry, community poll, the Preview pilot contracts) remain in the repository as history.

Hardware designs, firmware, and a formal specification will be published after the first real-world EBT mint is recorded.

---

## Contact

For inquiries about the project, partnership, regulatory engagement, or media:
**hello@pollpower.energy**

For security-sensitive disclosures:
**security@pollpower.energy** (PGP key linked at https://pollpower.energy/security)

---

*Published under CC BY 4.0. The work is yours to share, translate, adapt, and build on. Attribution is appreciated; sharing is the point.*
