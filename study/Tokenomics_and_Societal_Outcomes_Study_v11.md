# PollPower v11 — Tokenomics and Long-Run Societal Outcomes Study

**Status:** Draft v2 (compressed)
**Author:** Joi (with Garrett, in session)
**Date:** 2026-06-06 to 2026-06-07
**Subject:** EBT under v11 three-layer architecture, with v5.2 per-coin mint-rate metadata assumed in effect

---

## Scope

This study analyzes EBT across three temporal layers:

- **v5-DEPLOYED** — running on Midnight Preview today (`5cbc10a7…`). Floor for failure-mode analysis.
- **v10-DESIGN / v5.1 + v5.2** — Layer 1 (Class A microgrid retail) at full design intent. Per-coin mint-rate metadata assumed CHAIN-enforced.
- **v11-DESIGN** — Layers 1+2+3. Internal LMP wholesale, federation pathway, grid-services Layer 3.

**Boundary**: government intervention (sanctions, sovereign capture, forced freezes) is out of scope. Pawacoin counterparty, protocol, and regulatory engagement risks are in scope.

**Precedence**: contracts > whitepaper > ADRs > session transcripts. Where they disagree, the chain wins.

---

## §0 — Invariants and Definitions

### §0.1 Enforcement legend

| Code | Meaning |
|---|---|
| **CHAIN** | Enforced by in-circuit assertion in deployed Compact contract; third-party verifiable |
| **PAWACOIN** | Enforced by Pawacoin Ltd's off-chain books; auditable but not chain-verifiable |
| **MULTI-SIG** | 3-of-5 council signature threshold |
| **REGULATORY** | Enforced by external authority (CMA, EPRA, EAPP) |
| **OPERATIONAL** | Enforced by PollPower's settlement-relayer or operational service |
| **ASPIRATIONAL** | Stated in design documents, not yet enforced |

### §0.2 The invariants

- **I-1** 1 EBT = 1 kWh at energy door (OPERATIONAL / PAWACOIN / CHAIN-burn)
- **I-2** 1 EBT = 1,000,000 base units (CHAIN)
- **I-3** No mint without prior consumer KES payment (OPERATIONAL)
- **I-4** Pool solvency by construction (CHAIN under v5.2 / PAWACOIN under v5-deployed)
- **I-5** Mint-time rate locked per EBT (CHAIN under v5.2 / PAWACOIN under v5-deployed)
- **I-6** Margin policy 86.96/8.70/1.86/2.48 (CHAIN under v5.1 / ASPIRATIONAL under v5)
- **I-7** Recipient addresses fixed at deploy time (CHAIN)
- **I-8** No mint to producer not in council-gated registry (CHAIN + MULTI-SIG)
- **I-9** No single-key compromise can fabricate a mint (CHAIN + MULTI-SIG under v5.1 / partial under v5)
- **I-10** No replay (CHAIN under v5.1 / ASPIRATIONAL under v5)
- **I-11** Attestation freshness (CHAIN under v5.1 / ASPIRATIONAL under v5)
- **I-12** KYC binding to government ID (OPERATIONAL + REGULATORY)
- **I-13** Two-licensed-entity separation (REGULATORY)
- **I-14** Data sovereignty (OPERATIONAL + REGULATORY)
- **I-15** Internal-only LMP (ASPIRATIONAL)
- **I-16** No wholesale class privilege at retail (ASPIRATIONAL + REGULATORY)
- **I-17** Federation-as-wheeler (REGULATORY + ASPIRATIONAL)
- **I-18** Fiat-gate preserved across all layers (ASPIRATIONAL for Layer 2/3)
- **I-19** Per-coin datum carries mint-time-and-location metadata (CHAIN under v5.2/v6 / ASPIRATIONAL under v5)
- **I-20** Capacity slice up to 2000 bps Class B peak hours (ASPIRATIONAL)

### §0.3 Three load-bearing observations

1. **v5→v5.1 cutover closes three security gaps** Addendum C currently overclaims (privileged-caller mint, off-chain replay, off-chain split). Highest-leverage protocol upgrade.

2. **With v5.2 per-coin metadata on chain**, pool *liability* is chain-provable; pool *assets* remain at Pawacoin. Asset-side audit is the residual solvency risk.

3. **v11 design preserves v10 invariants rhetorically across Layers 2+3** but mint-side mechanics for grid-services pricing (ADR-016) are not yet designed. Care needed when claiming fiat-gate preservation at Layer 3.

---

# PART 1 — TOKENOMICS

## §1 — Parameter Inventory

42 parameters across token-unit, pricing, distribution, producer-gate, KYC, pool, Layer 2, Layer 3, and cross-layer dimensions.

### §1.1 Mutability codes

- `DEPLOY-IMMUTABLE` — set at `initialize()`, never changeable
- `OWNER-SETTABLE` — single-key owner can change
- `MULTI-SIG` — requires 3-of-5 council approval
- `REGULATORY` — requires EPRA or CMA approval
- `CHAIN-DERIVED` — emerges from clearing engine or formula
- `OFF-CHAIN` — Pawacoin books, settlement-api, etc.

### §1.2 Token-unit parameters

| # | Parameter | Current value | Mutability |
|---|---|---|---|
| P-1 | EBT base unit precision | 6 decimals (1 EBT = 1,000,000 base units) | DEPLOY-IMMUTABLE |
| P-2 | Energy-door peg | 1 EBT ⇄ 1 kWh | DEPLOY-IMMUTABLE |
| P-3 | Fiat-door rate (per-EBT, mint-time-locked) | Equals `consumerRateCents` at mint moment | CHAIN-DERIVED (v5.2) |

### §1.3 Pricing parameters

| # | Parameter | Current value | Mutability |
|---|---|---|---|
| P-4 | `consumerRateCents` at v5 launch | 3,220 cents = 32.20 KES/kWh | OWNER-SETTABLE v5; redeploy v5.1 |
| P-5 | Ratchet cadence | Event-driven, any direction | OWNER-SETTABLE (v5.2 multi-sig-gated) |
| P-6 | Retail-tariff formula (Class A) | Flat at `consumerRateCents` | DEPLOY-IMMUTABLE |
| P-7 | Retail-tariff formula (Class B) | `trailing_30d_avg + ops + dividend + dao + capacity_slice_if_peak` | REGULATORY |
| P-8 | Wholesale clearing cadence | 5-15 minutes | CHAIN-DERIVED |
| P-9 | Retail-tariff update cadence | Monthly | REGULATORY |

### §1.4 Distribution parameters (bps split)

| # | Parameter | Current value | Mutability |
|---|---|---|---|
| P-10 | `_bpsProducer` | 8,696 bps (86.96%) | DEPLOY-IMMUTABLE |
| P-11 | `_bpsOperations` | 870 bps (8.70%) | DEPLOY-IMMUTABLE |
| P-12 | `_bpsDividend` | 186 bps (1.86%) | DEPLOY-IMMUTABLE |
| P-13 | `_bpsDao` | 248 bps (2.48%) | DEPLOY-IMMUTABLE |
| P-14 | Capacity slice (Class B peak) | ≤2,000 bps | REGULATORY |
| P-15 | Cooperative cap-table split | Bylaw-defined | OFF-CHAIN → CHAIN (Phase 2+) |

### §1.5 Producer-gate parameters

| # | Parameter | Current value | Mutability |
|---|---|---|---|
| P-16 | Council size | 5 admins | MULTI-SIG |
| P-17 | Council threshold | 3-of-5 | MULTI-SIG |
| P-18 | Meter Authority TTL | **4 hours** (resolved) | OFF-CHAIN policy |
| P-19 | MA key rotation cadence | Undefined; council can rotate any time | OFF-CHAIN policy |
| P-20 | Gateway HSM key generation | On-device first boot, never exfiltrable | DEPLOY-IMMUTABLE per device |

### §1.6 KYC / regulatory parameters

| # | Parameter | Current value | Mutability |
|---|---|---|---|
| P-21 | KYC provider | Smile ID | OFF-CHAIN |
| P-22 | KYC document types | Kenya national ID, passport, alien card | OFF-CHAIN |
| P-23 | KYC escrow window | 90 days | OFF-CHAIN policy |
| P-24 | Cap-table change lockup | 7 days | OFF-CHAIN → CHAIN (Phase 2+) |
| P-25 | Default voting model | One-member-one-vote | COOPERATIVE-CHOICE |

### §1.7 Pool / settlement parameters

| # | Parameter | Current value | Mutability |
|---|---|---|---|
| P-26 | Settlement pool currency | KES | OFF-CHAIN |
| P-27 | Pool reconciliation cadence | Continuous | OFF-CHAIN |
| P-28 | Cashout latency target | Minutes via M-Pesa | OFF-CHAIN |
| P-29 | Consumer refund latency | Same transaction | CHAIN |
| P-30 | Pawacoin pool reserve ratio | 100% (solvency-by-construction) | PAWACOIN |

### §1.8 Layer 2 parameters (v11)

| # | Parameter | Current value | Mutability |
|---|---|---|---|
| P-31 | Number of clearing nodes | TBD | CHAIN-DERIVED |
| P-32 | Inter-node loss factor model | TBD | REGULATORY |
| P-33 | Capacity-slice peak windows | 4 hours/day at 2000 bps (working) | REGULATORY |
| P-34 | Class A → Class B migration trigger | Microgrid grid-connects | OPERATIONAL + REGULATORY |

### §1.9 Layer 3 parameters (v11)

| # | Parameter | Current value | Mutability |
|---|---|---|---|
| P-35 | Grid-service product types | 6 (energy, inertia, FR, voltage, black-start, dispatch-response) | DESIGN |
| P-36 | Per-product clearing engines | Co-optimized via SCED, 5-15 min | CHAIN-DERIVED |
| P-37 | Ancillary-services charge | EPRA §10(f)-authorized | REGULATORY |
| P-38 | Grid-services EBT redeemability | Fiat door only | DESIGN |

### §1.10 Cross-layer parameters

| # | Parameter | Current value | Mutability |
|---|---|---|---|
| P-39 | Per-coin datum schema (v5.2) | `{kWh, kes_locked, mint_timestamp, producer_id, was_peak}` | DEPLOY-IMMUTABLE schema |
| P-40 | Federation MVA threshold | ≥1 MVA dist / ≥10 MVA trans | REGULATORY |
| P-41 | Pawacoin VASP capital reserve | TBD per CMA license | REGULATORY |
| P-42 | Poll Power Ltd performance security | TBD per EPRA | REGULATORY |

### §1.11 Section summary

42 parameters: 15 DEPLOY-IMMUTABLE/CHAIN-enforced (protocol invariants), 9 MULTI-SIG/REGULATORY (require coordinated action), 12 OFF-CHAIN/OPERATIONAL (operator discretion), 5 parameter gaps now resolved (G-1 through G-5).

**The leverage parameter is P-4/P-5 (`consumerRateCents` and ratchet behavior).** It governs pool inflow, producer earnings, operations revenue, and consumer affordability. Every other monetary parameter is downstream.

---

## §2 — Sensitivity Analysis

### §2.1 Method

For each parameter: direct effect, indirect cascades, realistic range, threshold behaviors. Tier 1 = high sensitivity; Tier 2 = proportional; Tier 3 = nearly invariant.

### §2.2 Tier 1 — Five parameters that dominate system behavior

**P-4 `consumerRateCents` (32.20 KES/kWh)** — the leverage parameter.
- Realistic range: 20-50 KES.
- Threshold at ~35 KES: grid-adjacent consumers prefer KPLC.
- Floor at ~20 KES: cooperative LCOE doesn't close.

**P-5 ratchet behavior (event-driven, any direction)** — structurally benign, reputationally loaded.
- Pool can over-collateralize via downward ratchet but **cannot under-collateralize via any ratchet**. The chain locks at mint.
- Risk is narrative, not mechanical: "owner can change rate any time" reads to regulators as hidden inflation vector.

**P-10/P-11 producer/operations bps (86.96 / 8.70)** — wrong-sized at pilot scale.
- At 100 HH: 8.70% ≈ $300/month — doesn't cover part-time compliance officer.
- At 10K HH: works.
- At 1M HH: over-funded.
- Resolved via variable schedule (see §2.7).

**P-14 capacity slice (≤2000 bps Class B peak)** — strategic-funding parameter, non-linear compounding.
- 1,500 bps at 10 GWh/month with 4-hr peak window: ~$400K/year self-funded buildout.
- Five-year accumulation: ~$2M of capacity that didn't require external capital.

**P-30 Pawacoin reserve ratio** — operational buffer required exceeds structural claim.
- Banking settlement timing creates day-end variance.
- Must run 102-105%, not 100%. The 2-5% buffer is real working capital PollPower-the-group must fund.
- **The whitepaper currently overpromises by claiming structural 100% solvency without acknowledging operational buffer.**

### §2.3 Tier 2 — Moderate sensitivity

- **P-12 dividend bps (186)**: 100-300 range realistic. At 10 GWh/mo generates ~$46K/mo.
- **P-13 DAO bps (248)**: 100-400 range. At 100K HH scale, dividend+DAO combined exceeds operations slice.
- **P-21 Smile ID**: vendor lock-in low for pilot, moderate for regional expansion.
- **P-23 90-day escrow**: 30-180 day range realistic.
- **P-24 7-day lockup**: 3-30 day range.
- **P-17 council threshold**: 2-of-3 to 5-of-7.

### §2.4 Tier 3 — Nearly invariant

P-1 (precision), P-2 (energy peg), P-7 (recipient addresses), P-20 (HSM keys), P-22 (KYC docs), P-27 (reconciliation cadence), P-40 (federation MVA threshold).

### §2.5 Four cross-parameter interactions

**A. Ratchet × capacity-slice × KPLC tariff**: PollPower benefits from KPLC tariff increases. 10% KPLC increase → 10% PollPower ratchet → 10% increase in all four slices PLUS 10% increase in capacity-slice fund. **PollPower is structurally aligned with KPLC on rate-setting** — honest to name.

**B. Ratchet direction × outstanding supply**: pool can over-collateralize but cannot under-collateralize via ratchet. Strong property worth claiming in whitepaper.

**C. Capacity slice × producer slice**: under naive design, producer earns 20% LESS during peak hours — backwards from LMP intent. **Resolved in §2.7**: per-coin `was_peak` flag; slice captures peak premium without reducing off-peak producer earnings.

**D. Operations slice × scale**: 8.70% under-funds pilot, over-funds protocol scale. **Resolved in §2.7**: variable schedule with published policy.

### §2.6 Three design items surfaced

1. v5.2 split rebalancing: scale-dependent? **Yes — resolved §2.7.**
2. v6 capacity-slice mechanics: out of non-producer portion? **Yes — resolved §2.7.**
3. v5.2 operations slice: fixed or variable? **Variable — resolved §2.7.**

None block May 15 pilot launch (Class A is flat-tariff, no capacity slice, fixed bps).

### §2.7 Resolved during analysis (2026-06-06)

**Capacity slice mechanics (Interaction C)**: Per-coin `was_peak` flag. Off-chain settlement-relayer determines peak status (fixed EPRA-approved windows now; ML-driven prediction eventually). During peak, total consumer payment is HIGHER (peak tariff); capacity slice captures part of the peak premium; **producer absolute earnings during peak GREATER than off-peak**, preserving LMP signal.

**Operations slice variability (Interaction D)**: Variable, governed by published operational policy with treasury-runway-based ratchet trigger. Schedule is operational promise, multi-sig-committed (hash on chain), content off chain. Schedule:

- **PILOT** (100-1K HH): 1,800 bps
- **EARLY-SCALE** (1K-10K HH): 1,500 bps
- **GROWTH** (10K-100K HH): 1,200 bps
- **NETWORK** (100K-1M HH): 1,000 bps
- **PROTOCOL** (1M+ HH): 870 bps (whitepaper floor)

Producer ratchets UP as ops ratchets DOWN under **70/30 rule** (70% of freed bps to producer; 30% spread across dividend+DAO at current ratio).

Trigger: **24-month forward operating runway** at current scale's operating cost.

### §2.8 Economies of scale (correction during analysis)

Per-user operating cost falls 640× from pilot to protocol scale:

| Households | Per-user $/month |
|---|---|
| 100 | $296 |
| 1,000 | $31 |
| 10,000 | $4.93 |
| 100,000 | $1.13 |
| 1,000,000 | $0.59 |
| 10,000,000 | $0.49 |
| 100,000,000 | $0.46 |

Real platform-business shape: compliance amortizes, support self-services, field ops consolidate, infrastructure volume-discounts. **Load-bearing correction for the rest of the analysis.**

### §2.9 Self-sustainability finding

With economies-of-scale corrections, **ops slice alone covers operating costs at ~500K households** (32.20 KES static, no inflation). Above 500K, ops generates surplus.

- 1M HH: surplus $52K/month from ops slice alone.
- 100M HH: surplus $18M/month.

Below 500K, PollPower requires external capital + PollPower-producer revenue.

**PollPower's generation share is market-determined. No target ownership share.**

---

## §2.10 Target Raise Analysis

Dual-track: critical floor for self-sustainability, stretch ceiling for accelerated deployment.

### Growth trajectory (conservative 1.5× ramp)

| Year | HH | Tier |
|---|---|---|
| 0 | 100 | Pilot |
| 1 | 500 | Pilot completing |
| 2 | 2,000 | Early-scale begins |
| 3 | 10,000 | Early-scale completes |
| 4 | 30,000 | Growth begins |
| 5 | 100,000 | Growth completes |
| 6 | 250,000 | Network begins |
| 7 | 500,000 | Network mid |
| 8 | 750,000 | Network deepens |
| 9 | 1,000,000 | Protocol entry |
| 10 | 2,000,000 | Protocol-scale |

### Track A — Critical floor ($4.3M)

Self-sustainable at year 6. Grant + cautious-equity funded.

| Component | USD |
|---|---|
| Operations bridge (years 0-3) | $661,124 |
| Solar capex (~1.3 MW over 5 years) | $2,333,623 |
| **Bare external capital** | **$2,994,746** |
| Float (45% contingency) | $1,347,636 |
| **TOTAL** | **$4,342,382** |

**Float itemization**: Tier transition friction 10%, regulatory delay 8%, FX risk 5%, hardware supply 5%, adoption miss 10%, strategic optionality 7%.

**Year-by-year cash flow (Track A)**:

| Yr | HH | PP-kW | Mo opcost | Mo ops rev | Mo PP rev | Mo surplus | Yr burn | Yr capex |
|---|---|---|---|---|---|---|---|---|
| 0 | 100 | 0 | $3,700 | $37 | $0 | -$3,663 | $43,961 | $0 |
| 1 | 500 | 30 | $18,808 | $312 | $698 | -$17,798 | $213,574 | $54,000 |
| 2 | 2,000 | 130 | $21,875 | $1,561 | $3,124 | -$17,190 | $206,279 | $180,000 |
| 3 | 10,000 | 530 | $37,548 | $7,966 | $13,140 | -$16,442 | $197,309 | $720,000 |
| 4 | 30,000 | 1,155 | $54,144 | $25,514 | $28,630 | $0 | $0 | $1,124,598 |
| 5 | 100,000 | 1,296 | $105,796 | $73,002 | $32,795 | $0 | $0 | $255,025 |
| 6 | 250,000 | 1,296 | $189,520 | $184,230 | $32,795 | $27,505 | $0 | $0 |
| 7 | 500,000 | 1,296 | $323,439 | $369,804 | $32,795 | $79,159 | $0 | $0 |
| 8 | 750,000 | 1,296 | $454,629 | $555,449 | $32,795 | $133,614 | $0 | $0 |
| 9 | 1,000,000 | 1,296 | $584,407 | $644,779 | $33,222 | $93,593 | $0 | $0 |
| 10 | 2,000,000 | 1,296 | $1,063,302 | $1,291,045 | $33,222 | $260,965 | $0 | $0 |

Self-sustainability: **Year 6**. PP-owned solar at year 10: **1,296 kW**.

### Track B — Stretch ceiling ($11.6M)

Aggressive deployment funded by VC. Self-sustainable year 4 (2 years earlier). Internal funding takes over from year 6.

| Component | USD |
|---|---|
| Operations bridge | $661,124 |
| Solar capex (~12.4 MW external; ~$15M additional internal) | $7,338,876 |
| **Bare external capital** | **$8,000,000** |
| Float (45%) | $3,600,000 |
| **TOTAL** | **$11,600,000** |

**Year-by-year cash flow (Track B)**:

| Yr | HH | PP-kW | Mo opcost | Mo ops rev | Mo PP rev | Mo surplus | Yr burn | Yr ext capex | Yr int capex |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 100 | 0 | $3,700 | $37 | $0 | -$3,663 | $43,961 | $0 | $0 |
| 1 | 500 | 30 | $18,808 | $312 | $698 | -$17,798 | $213,574 | $54,000 | $0 |
| 2 | 2,000 | 130 | $21,875 | $1,561 | $3,124 | -$17,190 | $206,279 | $180,000 | $0 |
| 3 | 10,000 | 530 | $37,548 | $7,966 | $13,140 | -$16,442 | $197,309 | $720,000 | $0 |
| 4 | 30,000 | 1,730 | $54,144 | $25,514 | $42,891 | $14,261 | $0 | $2,160,000 | $0 |
| 5 | 100,000 | 4,150 | $105,796 | $73,002 | $104,984 | $72,189 | $0 | $4,224,876 | $131,601 |
| 6 | 250,000 | 4,815 | $189,520 | $184,230 | $121,796 | $116,506 | $0 | $0 | $1,196,328 |
| 7 | 500,000 | 5,936 | $323,439 | $369,804 | $150,154 | $196,519 | $0 | $0 | $2,017,925 |
| 8 | 750,000 | 7,609 | $454,629 | $555,449 | $192,478 | $293,297 | $0 | $0 | $3,011,681 |
| 9 | 1,000,000 | 9,311 | $584,407 | $644,779 | $238,606 | $298,978 | $0 | $0 | $3,064,255 |
| 10 | 2,000,000 | 12,420 | $1,063,302 | $1,291,045 | $318,274 | $546,017 | $0 | $0 | $5,596,190 |

Self-sustainability: **Year 4**. PP-owned solar at year 10: **12,420 kW**. Internal capex reinvested years 6-10: **$14.9M**.

### Pitch framing

Seed opens at **$4.3M floor** with **$11.6M ceiling**. Supports three parallel conversations:

- **Grants** ($1.5-3M target): "$4.3M to reach self-sustainability. Below this is execution risk."
- **Climate VCs** ($5-10M check): "$4.3M minimum, $11.6M ceiling. Each marginal dollar accelerates deployment and compounds at scale."
- **Strategic/DFI** ($2-5M): "$4.3M floor. With aggressive participation, 10× more solar and 2 years earlier self-sustainability."

$4.3M is the close-or-walk-away line.

### Honest caveats

1. **45% float** is higher than typical VC underwriting (25-30%) but defensible line-by-line.
2. **Deployment-rate constraint** (technician capacity) is the binding bottleneck under Track A, not capital.
3. **Static 32.20 KES** assumed. Ratcheting with KPLC inflation (~6%/yr) drops Track A to $3.0-3.5M. Published number stays at $4.3M for conservatism.
4. **Aggressive trajectory**. 2× slower growth doubles the operations bridge and pushes Track A to $5-6M.

---

## §3 — Equilibrium Analysis

What the system looks like in steady state at 100 / 10K / 1M / 100M holders. Sensitivity to EBT velocity (cashout fraction).

### §3.1 Velocity regimes

| Regime | Cashout/mo | Interpretation |
|---|---|---|
| **High cashout** | 90% | EBT as settlement token; immediate cashout |
| **Moderate** | 60% | Whitepaper baseline; some recirculation |
| **Low cashout** | 30% | Mature energy economy; EBT functions as money |
| **Very low** | 10% | Full monetary adoption |

### §3.2 Mint side (velocity-invariant)

| Quantity | 100 HH | 10K HH | 1M HH | 100M HH |
|---|---|---|---|---|
| Monthly mint (EBT/kWh) | 820 | 268,002 | 29,921,192 | 2,999,829,689 |
| Monthly mint USD value | $203 | $66,382 | $7,411,249 | $743,034,738 |
| Producer mints/mo (EBT) | 660 | 226,890 | 26,019,469 | 2,608,651,897 |
| Ops revenue/mo (USD) | $37 | $7,966 | $644,779 | $64,644,022 |
| Dividend mints/mo | 15 | 4,985 | 556,534 | 55,796,832 |
| Dividend HH baseline served | 3 | 996 | 111,306 | 11,159,366 |
| Cooperatives (~50 HH each) | 2 | 200 | 20,000 | 2,000,000 |

At 100M HH: monthly mint value ~$743M, more than the combined market cap of most African altcoins.

### §3.3 Pool size (velocity-dependent)

| Pool size USD | 100 HH | 10K HH | 1M HH | 100M HH |
|---|---|---|---|---|
| High cashout (90%) | $226 | $73,758 | $8.2M | $826M |
| Moderate (60%) | $339 | $110,637 | $12.4M | $1.24B |
| Low cashout (30%) | $677 | $221,273 | $24.7M | $2.48B |
| Very low (10%) | $2,031 | $663,820 | $74.1M | $7.43B |

Three observations:

1. **Pool at 100M HH (Moderate velocity) = $1.24B.** Regulatory pressure point. System stops being niche fintech and becomes systemic.
2. **Lower velocity = larger pool but solvency holds.** Operational burden differs.
3. **Solar Dividend reach significant by 10K HH.** At 1M HH serves ~111K HH baseline; at 100M HH serves ~11M HH (a third of Kenya's population).

### §3.4 PollPower steady-state position at 100M HH

| Quantity | Track A (1.3 MW) | Track B (12.4 MW) |
|---|---|---|
| PP-owned share of generation | 0.001% | 0.005% |
| Monthly PP-producer revenue | $33K | $318K |
| Monthly ops revenue | $64.6M | $64.6M |
| Total monthly revenue | $64.7M | $65.0M |
| Surplus over operating cost | ~$18M | ~$18M |

**PollPower at protocol scale is structurally an operator-with-small-producer-tail.** The cooperatives are the network. This matches "let the market decide" perfectly.

### §3.5 Cooperative producer equilibrium

| Scale | Cooperatives | Avg revenue/coop/mo |
|---|---|---|
| 100 HH | 2 | $59 |
| 10K HH | 200 | $1,138 |
| 1M HH | 20,000 | $1,131 |
| 100M HH | 2,000,000 | $1,128 |

Revenue per cooperative stabilizes around **$1,100-1,200/month**. Cooperatives can fund solar+storage capex from 4-5 years of cash flow at Kenyan financing rates.

### §3.6 Velocity convergence

Mature networks push toward lower cashout:
- EBT becomes useful for non-energy purchases (shopkeepers, services)
- Energy-priced goods emerge (embedded-energy thesis)
- Cross-border EBT acceptance (Layer 2)

**The success metric to publish**: *"Cashout velocity over time. A network where most EBT cashes out is functioning as a settlement token; a network where most EBT recirculates is functioning as money. The transition is from 'useful fintech' to 'alternative monetary system.'"*

### §3.7 Threshold scales

| Scale | What changes |
|---|---|
| 100 HH | Pilot. Grant + equity funded. PP-as-producer is entire producer base. |
| 1K HH | First non-PP cooperatives form. VASP license active. |
| 10K HH | EBT visible in local economies. Embedded-energy thesis testable. |
| 100K HH | First Class B transitions. Capacity slice activates. |
| 1M HH | Self-sustainability achieved. Solar Dividend serves ~111K HH. Federation pathway active. |
| 10M HH | Cross-border expansion. EAPP integration. Pool ~$124M attracts CBK/IMF attention. |
| 100M HH | Sovereign-scale. Pool >$1.2B. Monetary-policy conversation triggered. |

### §3.8 Summary

1. PollPower is structurally operator-with-small-producer-tail at all reasonable scales.
2. Velocity is the unmeasured variable determining whether EBT is settlement token or money.
3. 100M HH equilibrium is politically loaded: $1.24B pool managed by private entity = legislation-writing scale.

---

## §4 — Failure Mode Analysis

18 failure modes across protocol attacks, off-chain enforcement, institutional, and systemic/economic. Government intervention out of scope per boundary decision.

### §4.1 Category A — Protocol-layer attacks

**A-1. Settlement-relayer compromise (v5-DEPLOYED only)**. Under v5: attacker can fabricate mints (no gateway sig verification), replay sessions (no `_settledSessions`), skew bps (no in-circuit enforcement). Under v5.1: impossible. **Priority HIGHEST until v5.1 cutover.**

**A-2. Single council key compromise**. Zero direct damage (3-of-5 threshold). Standard priority.

**A-3. Council 3-of-5 takeover**. Total network takeover. Detectable in minutes via chain state. Recovery: 7-30 days via social-coordination + hard-fork response. **Priority HIGH.** Mitigations: geographic distribution of council members (1 each in different countries), 7-day timelock on threshold changes, dead-man's-switch monitoring.

**A-4. Gateway HSM extraction**. Bounded to one meter. Lab-grade equipment ($100K+) required. Standard priority.

**A-5. Compact contract bug**. Variable severity. Small contracts (~250-300 lines) reduce surface area. Ongoing priority via audit, bug bounty.

**A-6. Midnight L1 failure**. Total but bounded; pool funds preserved. Mitigation: portability planning (Aiken/Cardano fallback). Monitored priority.

### §4.2 Category B — Off-chain enforcement failures

**B-1. Pawacoin per-EBT mint-rate ledger corruption**. Under v5/v5.1: high damage, hard to detect. Under v5.2: chain-derivable; corruption immediately detectable. **Priority HIGHEST for v5.2 ship.**

**B-2. Pawacoin KES bank loss**. Pool inaccessibility. Mitigation: bank diversification across 2-3 accounts. HIGH priority.

**B-3. M-Pesa integration failure**. 30-90 day operational gap. Mitigation: payment-rail abstraction layer. Standard priority.

### §4.3 Category C — Institutional failures

**C-1. Cooperative governance disputes**. Cooperative-specific. Mitigation: bylaws templates with dispute resolution. Standard priority.

**C-2. Member purges**. Cooperative-specific. Mitigation: super-majority requirement for member removal in bylaw template. Cooperative-level priority.

**C-3. KYC vendor failure**. 30-60 day recovery. Mitigation: vendor abstraction. Standard priority.

**C-4. VASP license revocation**. Operations halt. **Priority HIGHEST during licensing phase.** Mitigation: active CMA engagement, pre-emptive compliance posture.

### §4.4 Category D — Systemic / economic

**D-1. Cashout run**. Bounded by solvency invariant. Pool fulfills at locked rates; only timing stressed. Mitigation: banking-burst capacity, 2-5% operational buffer. Standard priority.

**D-2. Velocity collapse**. No solvency damage; graceful drain. Mitigation: monitor adoption metrics. Standard priority.

**D-3. KPLC undercut**. Cooperative producer revenue declines. Mitigation: ratchet down, geographic refocus. Medium-long-term priority.

**D-4. Pool regulatory scrutiny at scale**. Per §3.3, $50-100M is threshold. Mitigation: pre-emptive CBK engagement. Strategic priority.

**D-5. Reputational collapse from single incident**. Variable severity. Mitigation: chain-evidence quality + operational discipline. Ongoing priority.

### §4.5 The single most important finding

**Until v5.1 is wired into production and v5.2 ships, the deployed system has materially weaker security guarantees than the whitepaper describes.**

- A-1 (settlement-relayer compromise) is a real vulnerability under v5; impossible under v5.1.
- B-1 (Pawacoin per-EBT ledger corruption) is real under v5/v5.1; closed by v5.2.

Both are bounded (recoverable, long-run invariants hold), but during the pilot-to-v5.2 window these are the load-bearing security risks.

**Recommended response**: (1) Accelerate v5.1 production cutover (post-pilot priority). (2) Scope v5.2 design immediately. (3) Treat settlement-relayer private key as most-protected secret in the organization during the v5 window.

### §4.6 Summary

| Mode | Priority | Closed by |
|---|---|---|
| A-1 Relayer compromise | HIGHEST | v5.1 cutover |
| A-2 Single council key | STANDARD | Existing 3-of-5 |
| A-3 Council takeover | HIGH | Geographic distribution + timelock |
| A-4 Gateway HSM extraction | STANDARD | Tamper-resistance + council revocation |
| A-5 Compact contract bug | ONGOING | Audit, bug bounty |
| A-6 Midnight L1 failure | MONITORED | Multi-chain portability |
| B-1 Pawacoin per-EBT ledger | HIGHEST | v5.2 chain metadata |
| B-2 Pawacoin bank loss | HIGH | Bank diversification |
| B-3 M-Pesa failure | STANDARD | Payment-rail abstraction |
| C-1 Coop dispute | STANDARD | Bylaws + SACCO law |
| C-2 Member purge | COOP-LEVEL | Bylaw discipline |
| C-3 KYC vendor | STANDARD | Vendor abstraction |
| C-4 VASP license | HIGHEST (licensing) | CMA engagement |
| D-1 Cashout run | STANDARD | Solvency invariant + buffer |
| D-2 Velocity collapse | STANDARD | Cost flexibility |
| D-3 KPLC undercut | MEDIUM | Rate ratchet + value-adds |
| D-4 Pool scrutiny | STRATEGIC | Pre-emptive CBK engagement |
| D-5 Reputational collapse | ONGOING | Operational discipline |

Three highest-priority items resolve through v5.1/v5.2 upgrade + CMA engagement.

---

## §5 — Comparison to Other Monetary Systems

### §5.1 Comparison matrix

| System | Unit anchor | Issuance gate | Solvency model | Time proven |
|---|---|---|---|---|
| **EBT (PollPower)** | 1 kWh delivered | Hardware-attested + KES-paid + council-gated | Pre-funded pool at locked mint rate | 0 years |
| **WIR (Switzerland)** | 1 CHF clearing equivalent | Member cooperative + central authority | Net-clearing (no reserve) | 91 years |
| **USDT / USDC** | 1 USD | Issuer authority | Held reserves (audited) | 8-12 years |
| **DAI** | 1 USD | Smart contract collateralization | Over-collateralized crypto | 8 years |
| **PAXG** | 1 troy ounce gold | Custodian + auditor | Vaulted gold | 4 years (PAXG) |
| **Time-banking / LETS** | 1 hour of labor | Member network | Trust + mutual obligation | 40+ years |
| **Odum emergy** | embodied energy | Theoretical | None proposed | Never deployed |
| **Technocracy certificates** | 1 erg | Engineering committee | Total resource budget | Never deployed |
| **Bitcoin** | none | Proof-of-work | None | 16 years |

### §5.2 WIR — the closest analogue

WIR Bank in Switzerland (1934-present) is the deepest precedent: member-owned, regulated, parallel currency.

**Common**: parallel not replacement; member-owned cooperatives; unit pegged to something real; regulated entity structure; partial money function for local commerce.

**Differences**:
1. **Unit anchor**: EBT in physics (kWh) vs. WIR in fiat (CHF). **EBT more sovereign-independent.**
2. **Solvency model**: EBT pre-funded pool vs. WIR net-clearing. EBT more capital-intensive but more regulatorily legible.
3. **Issuance gate**: EBT cryptographic + hardware-attested vs. WIR credit-committee. Removes humans from per-transaction trust.

**The one-sentence framing**: *"EBT modernizes the WIR pattern with hardware-attested energy as the unit, blockchain-mediated settlement, and a pre-funded pool model."*

This is the framing for regulators, journalists, historians.

### §5.3 Stablecoins (USDC/USDT)

**EBT stronger than USDC/USDT in**:
- Unit in kWh, not fiat (immune to USD inflation, peg-de-anchor events)
- Issuance gate is hardware-attested (USDC/USDT can be minted by issuer at will)
- Liability is chain-determinable under v5.2 (continuously verifiable vs. monthly attestation)

**EBT weaker than USDC/USDT in**:
- Reserve in KES (Kenyan banking + KES depreciation risk)
- Zero track record (USDC has 8 years)
- Smaller, less liquid holder base

EBT not competing with USDC for the same use case. Different problems for different users.

### §5.4 Gold-backed tokens (PAXG)

| | PAXG | EBT |
|---|---|---|
| Unit | 1 troy ounce gold | 1 kWh delivered |
| Backing | Allocated gold in vault | Pre-funded KES pool |
| Verifiability | Audit monthly | Continuous, chain-derivable |
| Redemption | >430 oz min, complex | Any holder, any willing producer |

Gold's price is speculative-market-determined. kWh's value is structurally tied to work performed. **Both physical, only one bonded to productive activity.**

### §5.5 Historical energy-money proposals

**Odum's emergy (1996, never deployed)**: theoretical framework. Academic touchpoint; cite to economists for intellectual rigor.

**Technocracy energy certificates (1933, never deployed)**: required total economic centralization; failed. **EBT is the inversion** — market settlement, not central allocation. Avoid the comparison unless you have 10 minutes to explain the difference.

### §5.6 EBT's position

> *A hardware-attested, regulator-compliant, energy-anchored unit with WIR-style cooperative structure and stablecoin-style asset backing. The unit is denominated in physical work; the backing is denominated in local fiat; the issuance is cryptographically gated; the redemption is structurally guaranteed.*

Genuinely new in synthesis; every component has precedent. Strongest possible positioning: limited defensible novelty + verifiable precedent.

### §5.7 Summary

1. **WIR is the right anchor analogue.** Use this framing in regulator communication.
2. **Stablecoin comparison clarifies what EBT isn't** but isn't central.
3. **Odum cite for academics, Technocracy avoid.**

---

## PART 1 CONCLUSION

1. **Invariants mostly enforced** where whitepaper claims, with v5→v5.1→v5.2 upgrades required to align deployed behavior with documented promises.
2. **5 of 42 parameters dominate sensitivity** (P-4 rate, P-5 ratchet, P-10/P-11 split, P-14 capacity slice, P-30 pool buffer).
3. **Ratchet schedule (1800→1500→1200→1000→870 bps) + 70/30 redistribution** produces economically rational ramp from pilot grant-funding to protocol self-sustainability.
4. **Dual-track raise ($4.3M floor / $11.6M ceiling)** supports grant + cautious-equity + aggressive-VC narratives.
5. **At protocol scale, PollPower is operator-with-small-producer-tail.** Cooperatives are the network.
6. **18 failure modes characterized**; 2 highest-priority resolve through v5.1/v5.2; 3rd (VASP licensing) already top focus.
7. **EBT structurally positions as modernized WIR** with hardware-attested energy as unit.

---

# PART 2 — LONG-RUN SOCIETAL OUTCOMES

Part 2 analyzes questions without single right answers. Distributional effects depend on adoption we can't observe; macro effects on monetary-policy responses we can't predict; political-economy on specific regulator personalities and timing. The right deliverable is structured scenarios with named assumptions, not false certainty.

All Part 2 sections layered: pilot-stage (years 0-3), mid-scale (years 4-7), protocol-scale (years 8+).

---

## §6 — Adoption Trajectory Scenarios

### §6.1 Base trajectories

| Horizon | Conservative | Central | Aggressive |
|---|---|---|---|
| Year 5 | 30,000 HH | 100,000 HH | 250,000 HH |
| Year 10 | 250,000 HH | 1,000,000 HH | 5,000,000 HH |
| Year 25 | 2,000,000 HH | 25,000,000 HH | 100,000,000 HH |

- **Conservative**: Slower than Track A. Stays primarily Kenyan. Mostly Kenya + Tanzania by year 25.
- **Central**: Track A/B trajectory. Cross-border begins year 8-9. East Africa + Ethiopia/Nigeria initial by year 25.
- **Aggressive**: Track B funded + executed. M-Pesa partnership, KPLC cooperation. East + West Africa + Latin America pilots by year 25.

### §6.2 Five variables determining trajectory

| Variable | PollPower control | Lever |
|---|---|---|
| **V-1 Regulatory engagement timing** | Low | Pre-emptive CMA/EPRA engagement quality |
| **V-2 Hardware supply chain** | High | CC1352R fallback validation; JLCPCB pre-allocation |
| **V-3 KPLC relationship** | Medium | Cultivate KPLC executive relationships as complement |
| **V-4 International expansion timing** | Medium | Pre-emptive cross-border groundwork; EAPP engagement |
| **V-5 Macro environment** | None | Plan Central case; have Conservative contingencies |

### §6.3 Probability assessment

| Scenario | 5-year | 10-year | 25-year |
|---|---|---|---|
| Conservative | 35% | 30% | 25% |
| Central | 50% | 45% | 35% |
| Aggressive | 15% | 25% | 40% |

Aggressive rises with horizon because if early-stage execution holds, network effects and regulatory precedent compound favorably.

### §6.4 What changes at each horizon

- **Year 5 (10K-250K HH)**: regional Kenyan operator. EBT niche. Strategic flexibility maximum.
- **Year 10 (250K-5M HH)**: meaningful East Africa presence. EBT functioning as money in pilot regions. Federation pathway active.
- **Year 25 (2M-100M HH)**: multi-country energy operator. EBT part of monetary fabric. Sovereign partnerships exist.

### §6.5 Three observations

1. **Strategic-choice flexibility is greatest at small scale.** Decisions in years 1-5 disproportionately shape the 25-year trajectory.
2. **Conservative ≠ worst case.** True worst case includes Kenya political crisis, regional war, M-Pesa systemic failure (unmodeled).
3. **The 25-year horizon is the strategic upside thesis.** Funders write Central-case checks buying Aggressive-case optionality.

§7-§10 use Central as baseline.

---

## §7 — Distributional Effects

### §7.1 Direct EBT participants

Three roles: consumers (buy energy with KES), producers (own solar; cooperative receives EBT), cooperative members (hold shares; benefit pro-rata).

### §7.2 Consumer effects

**Energy-access expansion**: at Central year 10 (1M HH), ~5M people gain or improve energy access. At year 25 (25M HH), ~125M across multiple countries. Disproportionately benefits women, children, small-business owners.

**Cost reduction vs. alternatives**:

| Alternative | Effective KES/kWh |
|---|---|
| Kerosene lighting | 50-100 |
| Candle lighting | 80-150 |
| Diesel generator | 80-120 |
| Charging kiosk | 50-100 (per device) |
| PollPower meter | **32.20** |
| KPLC all-in | 25-30 |

Un-served populations: PollPower 30-70% cheaper. Grid-adjacent: at parity but no connection fee, no monthly minimum, instant availability. **Most benefit accrues to lowest-income deciles.**

**Pay-per-use cash-flow alignment**: probably the most important consumer-side benefit after access. Variable Kenyan rural cash flow (agricultural, market-day income) is structurally hostile to KPLC's monthly-minimum model. PollPower aligns. Benefits agricultural households, single-parent households, marginally-employed.

**KYC requirement (negative for some)**: excludes undocumented residents (~2-5% of Kenya), people with expired/lost IDs (lowest-income decile), refugees without UNHCR. **Design mitigation worth considering**: low-tier verification path using cooperative attestation for un-documented residents (baseline access, no cashout).

**KES-rate inflation**: affects all consumers equally in % terms. Lowest-income hit hardest in absolute dollars but ratio to alternatives remains favorable.

### §7.3 Producer effects

**Solar-investment ROI**: 28 KES/kWh on $1,500-1,800/kW capex → 4-6 year payback. Competitive with global financing.

At Central year 10: 20,000 cooperatives × 1M HH; avg cooperative income ~$1,100/month. ~$110/month per member (10-member coop) — supplementary, not primary livelihood.

**Distributional skew**: capital requirements ($30-50K for small coop) favor those with existing capital, credit access, existing cooperative structures. **Structurally disadvantages**: lowest-income deciles, female-headed households, geographically marginal locations.

**Income predictability**: qualitatively different from typical Kenyan smallholder income. Direct, predictable, dispute-resistant. **Hard to overstate this benefit for rural household well-being.**

### §7.4 Cooperative member effects

**Investor-class members** (Phase 2): structurally most extractive role if not carefully governed. $50K investor in 50-HH coop might capture 30-50% income permanently. **Could turn cooperative producers into landlord-tenant relationships.**

**Design mitigations worth considering**:
- Investor-share caps (max % per single investor)
- Term limits (capital returned after N years; income reverts to members)
- Member-purchase options (coops can buy out at formula price)

### §7.5 Third-party effects

| Group | Net effect |
|---|---|
| KPLC remaining customers | Slight negative (urban middle class) |
| Kerosene/informal retailers | Negative (rural micro-entrepreneurs displaced) |
| Kenyan banking sector | Slight negative at scale (deposit-base shift) |

KPLC effect is mitigated because PollPower targets populations KPLC can't economically serve.

### §7.6 Gender-specific

**Consumer-side**: women disproportionately responsible for household energy management. Metered solar with pay-per-use disproportionately benefits women.

**Producer-side**: capital requirements favor men (Kenya land tenure, credit, inheritance laws). Without design intervention, producer income skews male.

**Mitigation design choices**:
- Cooperative templates supporting chama-based (predominantly female) structures
- Solar Dividend prioritization for female-headed households
- KYC processes accepting female-prevalent ID types

**Honest framing**: net gender-positive overall, but not automatically egalitarian without specific design.

### §7.7 Geography

- **Rural off-grid** (primary market): strongly positive
- **Urban**: indifferent (KPLC sufficient)
- **Peri-urban**: mixed (KPLC competition; outcomes depend on V-3)

### §7.8 Income decile

| Decile | Benefit pattern |
|---|---|
| Lowest (1-2) | Solar Dividend if qualifying; cheaper energy than alternatives; cannot afford producer role |
| Lower middle (3-5) | Significant consumer benefit; selective producer via coop |
| Middle (6-7) | Modest consumer benefit; meaningful producer via coop-of-one |
| Upper middle (8-9) | Some consumer benefit; primary producer-investor class |
| Highest (10) | Minimal direct exposure; potential cooperative investor |

**Most extractive structural risk**: cooperative shares concentrating in upper-middle-to-highest deciles, earning income from energy delivered to lowest-income deciles. **The WIR-cooperative-becomes-rent-seeking failure mode.**

### §7.9 Honest assessment

1. **PollPower is net positive for lowest-income consumer deciles.** Energy access, cost reduction, pay-per-use cash flow alignment, Solar Dividend reach.
2. **Producer-class benefits skew toward middle-upper deciles by default.** Without design intervention, becomes wealth-concentration mechanism.
3. **Investor-class members are the largest extractive risk.** Cooperative bylaws templates are the single most consequential governance design item from this study.

### §7.10 Summary

| Demographic | Net effect | Required design |
|---|---|---|
| Lowest-income consumers | Strongly positive | None |
| Lower-middle consumers | Positive | None |
| Producer-class members | Positive but skewed | Bylaws favoring labor over investor capital |
| Investor-class members | Strongly positive (extraction risk) | Investor-share caps; term limits |
| Women consumers | Positive | None |
| Women producers | Mixed | Gender-focused templates |
| Undocumented residents | Negative | Low-tier verification path |
| Rural off-grid | Strongly positive | None (target market) |
| Peri-urban | Mixed | KPLC relationship management |
| KPLC remaining customers | Slight negative | Pre-emptive engagement |
| Kenyan banking | Slight negative at scale | Pre-emptive CBK engagement |

PollPower benefits target populations and creates concentration risks on producer side requiring active design.

---

## §8 — Macroeconomic Interactions

Pool size scaling against Kenyan M2 (~$35B USD-equivalent, 2025).

### §8.1 Effects on Kenyan shilling

| Pool size | M2 fraction | Macro effect |
|---|---|---|
| $10M | 0.03% | Invisible |
| $100M | 0.3% | Visible in deposit data; KES held at Pawacoin's bank still in M2 |
| $1B | 3% | Deposit-base shift to Pawacoin's bank; predictable cashout flow FX patterns |
| $10B+ | 25-30% | CBK monetary policy tools stop working as designed |

**At $10B+, PollPower routes around standard CBK operations** (reserve requirements, open market operations, repo rates). CBK will demand structural changes: Pawacoin becomes regulated bank under CBK supervision, or pool fragments across multiple regulated entities.

### §8.2 Effects on KPLC

**Mid-scale (100K-1M HH)**:
- Reduced KPLC connection-cost liability (~$27K/HH avoided)
- Wheeling revenue from Class B operations (KPLC gains new revenue line)
- Competitive pressure on rural tariff structure

**Protocol scale**: three scenarios — Scenario A (KPLC dominant + PollPower complement), Scenario B (PollPower grows into KPLC territory), Scenario C (acquisition/merger). **Scenario A is the right strategic target.**

### §8.3 Central Bank of Kenya (CBK)

**Competitor framing**: CBK can restrict KES-side transactions, impose capital controls, require pool conversion to government securities, pursue prohibition.

**Complement framing**: EBT as tool for rural electrification, decarbonization, monetary innovation. Pressure release for KES depreciation that would otherwise drive dollarization.

**Strategic posture**: actively cultivate complement framing. Pre-emptive engagement before pool reaches $50-100M.

### §8.4 KES depreciation interaction

- **EBT holders protected** from KES depreciation via locked mint-time rate
- **Pool itself depreciates in USD terms** (~6%/yr KES decline)
- **Producer income preserves against inflation** — structurally different from typical Kenyan rural income

The producer-as-savings story is genuinely strong.

### §8.5 IMF and World Bank

**IMF**: ambiguous; cares about monetary sovereignty, banking stability. Strategic posture: careful diplomacy.

**World Bank**: strongly favorable. Aligned with rural electrification, climate, financial inclusion, development outcomes. **Cultivate as public champion.**

### §8.6 Dollarization pressure release

**This is PollPower's strongest macro pitch to CBK.** Kenyan policy historically resists dollarization. EBT preserves savers' purchasing power against inflation without driving capital out of KES.

Framing: *"Kenyan sovereign monetary innovation that reduces dollarization pressure."* True, politically attractive, economically defensible.

### §8.7 Summary

| Pool size | CBK reaction | KPLC reaction | KES effect |
|---|---|---|---|
| $10M | Invisible | Invisible | None |
| $100M | Visible in deposit data | Negligible | Slight |
| $1B | Active monitoring | Moderate | Measurable |
| $10B | Systemic concern | Significant | Substantial |

**Strategic takeaways**:

1. **Pre-emptive CBK engagement at $50-100M threshold.** Don't let CBK discover the system.
2. **Cultivate World Bank, manage IMF carefully.**
3. **"Dollarization pressure release" is the strongest macro pitch.**
4. **At $10B+, PollPower is systemically important.** Build multi-entity-ready architecture from the start.

---

## §9 — Cross-Border Dynamics

### §9.1 Market analysis

| Market | Timeline | Primary use case | Difficulty |
|---|---|---|---|
| Tanzania | Year 5-7 | Energy access | Low (EAPP) |
| Uganda | Year 6-8 | Energy access | Low (EAPP) |
| Rwanda | Year 6-8 | Energy access | Low (progressive regulator) |
| Ethiopia | Year 8-12 | Energy access | Medium (regulatory uncertainty) |
| Nigeria | Year 10-15 | Mixed: rural access + middle-class hedge | Medium-high |
| Argentina | Year 10-15 | Savings protection | High (different stack, political) |
| Türkiye | Year 12-18 | Savings protection | High (capital controls, political) |
| Mexico / Brazil | Year 15-20+ | Mixed | High (different stack, large) |

### §9.2 East Africa (TZ, UG, RW)

EAPP framework provides multi-country regulatory structure. Each country needs own energy-supply + VASP-equivalent licensing.

- **Tanzania**: EWURA + M-Pesa Tanzania. 12-18 months post-Kenya.
- **Uganda**: ERA + MTN Mobile Money + Airtel Money. 18-24 months post-Kenya.
- **Rwanda**: RURA + progressive CB on digital assets. Possible early partner.

**Per-country tokens recommended** for Phase 3. Single multi-country token later.

**Risk**: regulatory fragmentation. Coordinate via EAPP for harmonized rules.

### §9.3 Ethiopia and Nigeria

**Ethiopia** (~120M pop, ~50% electrified): largest single market opportunity; highest regulatory uncertainty. 24-36 months post-Kenya.

**Nigeria** (~220M pop, ~60% electrified): naira volatility *strengthens* EBT proposition. Complex multi-regulator (CBN, SEC, NERC). 36-48 months post-Kenya, possibly sooner.

### §9.4 Argentina — monetarily fragile case

**Why interesting**: inflation hedge demand extreme; solar accepted; crypto-literate population; permissive regulation.

**Why hard**: language/legal/business culture difference; political volatility; near-universal grid coverage (no energy-access wedge); capital controls.

**Strategic posture**: Phase 5+ (5-8 years out). EBT becomes savings vehicle, not energy-access tool.

### §9.5 Türkiye — middle case

Combines monetary fragility (lira -80% 2021-2024) with regulatory sophistication.

**Why interesting**: larger savings-protection demand than Argentina; competent regulators; solar industry exists; EU proximity.

**Why hard**: capital controls restrictive; political risk; country-specific multi-regulator framework.

**Phase 5-7. Timeline 7-10 years out.**

### §9.6 Savings-protection vs. energy-access framing

Two structurally different value propositions:

- **Energy-access**: 1 EBT = 1 kWh of reliable delivery (Kenya, TZ, UG, Ethiopia/Nigeria rural)
- **Savings-protection**: locked KES rate hedges against currency depreciation (Argentina, Türkiye, parts of Nigeria)

Most markets are hybrid. **Same protocol, different marketing, different operational structure. Plan for both.**

### §9.7 Diaspora remittance opportunity

Kenyan diaspora sends ~$5B/year at 3-8% fees. EBT could intermediate.

**Issue**: cross-border EBT purchase breaks strict mint-only-on-metered-consumption invariant. Either structure "Pawacoin pre-mints from operational reserve and accumulates diaspora KES as backing," or keep invariant pure and miss the opportunity. **v6+ design decision.**

### §9.8 Cross-border EBT-to-EBT exchange

At protocol scale with multiple per-country EBTs, demand emerges for exchange.

**Recommended**: energy parity for energy door (any EBT redeems for 1 kWh); market parity for fiat door.

### §9.9 Summary

1. **East Africa is the obvious next step.** EAPP framework continuity.
2. **Savings-protection markets need different product motion.** Same protocol, different operational structure.
3. **Diaspora remittance is meaningful secondary** raising v6+ design question.
4. **Per-country tokens for Phase 3.** Multi-country exchange becomes a real product as ecosystem matures.
5. **Nigeria might be most strategically interesting market beyond Kenya** — mixed-use-case maps perfectly onto PollPower's dual proposition. Consider moving from Phase 5 to Phase 4.

---

## §10 — Failure Scenarios

System-level failures distinct from §4 protocol-level failure modes.

### §10.1 Method

Severity × probability matrix. Severity: catastrophic vs. graceful. Probability: low (<10%), medium (10-30%), notable (>30%).

### §10.2 Execution failures (Category A)

**A-1. Pilot fails operationally** (Catastrophic-bounded, Low ~10%). Recovery: relaunch v11.5/v12, possibly merge with credible competitor.

**A-2. Series A fails to close** (Medium, ~20%). Pool solvency invariant protects orderly wind-down; disorderly shutdown risks holder loss.

**A-3. Key personnel loss** (Medium). Mitigation: documented architecture, codified processes, deep bench.

### §10.3 Adoption failures (Category B)

**B-1. Pilot succeeds, scale-up stalls** (Graceful, ~25%). PollPower remains niche operator. **Not project failure; reduced ambition.**

**B-2. Adoption ceiling at peri-urban transition** (Graceful, ~20%). Class B never materializes. Pursue cross-border expansion instead.

**B-3. Velocity stays high — EBT never becomes money** (Graceful, ~30%). PollPower remains useful fintech-for-energy operator, not monetary innovator.

### §10.4 External shock failures (Category C)

**C-1. Kenya political crisis** (Catastrophic if severe, Medium over 25 years). Mitigation: geographic diversification + multi-jurisdictional legal structure.

**C-2. M-Pesa systemic failure** (Catastrophic-bounded, Low ~5%). Mitigation: payment-rail abstraction from year 1.

**C-3. Climate/hardware shock** (Bounded, Low ~5%). Mitigation: multi-source procurement, CC1352R fallback, capex insurance.

**C-4. Midnight chain failure** (Catastrophic-bounded, Low ~5%). Pool funds remain in Pawacoin, recoverable. Mitigation: portability planning.

### §10.5 Regulatory failures (Category D)

**D-1. CMA VASP adverse outcome** (High, Medium-low ~15%). Mitigation: pre-emptive engagement; offshore fallback planning (FINMA, MAS, VARA).

**D-2. EPRA retail-supply denial** (High but recoverable, ~15%). Continue Class A; pursue Class B in TZ/UG/RW.

**D-3. CBK seeks to absorb or shut down Pawacoin** (Catastrophic at large scale, Medium-high at $1B+). Mitigation: pre-emptive CBK engagement at $50-100M threshold; multi-entity-ready architecture.

**D-4. Political shift makes blockchain untenable** (Catastrophic, Low ~5%). Mitigation: align with Kenyan policy commitments (climate, fintech innovation).

### §10.6 Endogenous failures (Category E)

**E-1. Trust collapse from single bad incident** (Variable, Medium ~25%). Mitigation: operational discipline + chain-evidence quality.

**E-2. Cooperative governance breakdown at scale** (Bounded, Notable ~40%). Mitigation: bylaws templates + dispute resolution + phased on-chain governance.

**E-3. Investor extraction dynamics** (Slow & corrosive, Medium-high ~30%). **The most-likely-to-play-out failure mode.** Mitigation: cooperative bylaws templates with investor-share caps, term limits, member-purchase options. **The single most consequential governance design item from this study.**

### §10.7 Collapse-recovery matrix

**Five catastrophic-medium-probability scenarios cluster highest-leverage strategic risks** (upper-right quadrant):

- A-1 pilot failure
- C-1 Kenya political crisis (severe)
- D-1 CMA adverse outcome (high end)
- D-3 CBK structural demands at scale
- E-1 trust collapse from single incident

**All five benefit from pre-emptive engagement; none can be addressed reactively.**

### §10.8 The graceful-collapse property

**Most failure scenarios end with PollPower as smaller-than-projected operator, not failed project.** Pool solvency invariant means outstanding EBT can always be cashed out at locked rates. **No bank-run cliff for solvent EBT.**

Structurally different from typical crypto-project collapse (holders lose everything). **Differentiator worth claiming clearly in regulator and DFI communication.**

### §10.9 Summary

1. **Strong graceful-collapse properties.** Pool solvency invariant protects participants.
2. **Five catastrophic scenarios cluster highest-leverage strategic risks.** All benefit from pre-emptive engagement.
3. **E-3 investor extraction is the most-likely slow-corrosive failure.** Bylaws templates are the single most consequential design item.
4. **Geographic diversification is the single most-leveraged external risk mitigation.**
5. **Graceful collapse + chain evidence + no central monetary discretion** are PollPower's most distinguishing risk-management properties vs. speculative crypto.

---

## §11 — Policy and Political-Economy

### §11.1 The four postures

| Posture | Institutions | Engagement |
|---|---|---|
| **Active partnership** | CMA, EPRA, World Bank, EAPP, AfDB | Now — aligned incentives |
| **Strategic cultivation** | KPLC | Now — relationship can become aligned with work |
| **Threshold diplomacy** | CBK, IMF | At pool threshold ($50-100M), not before |
| **Operational compliance** | NCBA, Smile ID, vendors | Standard operational |

### §11.2 CMA (Capital Markets Authority)

**Mandate**: VASP regulation under 2025 VASP Act + 2026 Draft VASP Regs.

**Disposition**: Mostly cooperative, conditionally. CMA needs flagship VASP licensees to validate framework. Any serious compliance failure makes PollPower the regulator's enemy.

**Posture**: Active partnership.
- Participate in VASP consultation process
- Volunteer for early-stage licensee status
- Quarterly compliance reports beyond required
- Build personal relationships with CMA leadership

**Risk**: Framework finalizes hostile to energy-backed tokens. Mitigation: educate CMA during consultation on distinction from fiat-backed tokens.

### §11.3 EPRA (Energy and Petroleum Regulatory Authority)

**Mandate**: Electricity, petroleum, renewable energy under 2026 Electricity Market regulations.

**Disposition**: Aligned. EPRA designed 2026 framework to end KPLC monopoly; PollPower fits perfectly.

**Caveats**: KEBS-certified metering needed; clear KPLC delineation; standardised contract templates.

**Posture**: Reference implementation partner.
- Position PollPower contracts as standardised contracts reference implementation
- Co-author technical guidelines with EPRA
- Provide testbed data from Class A pilot

**Risk**: Implementing guidelines finalize with requirements PollPower hardware can't meet. Mitigation: early shaping engagement.

### §11.4 CBK (Central Bank of Kenya)

**Disposition**: Neutral now, potentially adversarial at scale.

Pool size $50-100M = noticing threshold. $1B+ = active engagement. $10B+ = systemic concerns.

**Posture**: Threshold diplomacy.
- Below threshold: don't engage actively
- At threshold: brief CBK on structural properties
- Frame as "Kenyan sovereign monetary innovation reducing dollarization pressure," not "alternative monetary system"
- Build relationships with CBK Fintech and Innovation Department first

**Risk**: Demands structural changes at scale. Mitigation: build multi-entity-ready architecture from start; respond cooperatively.

### §11.5 KPLC

**Disposition**: Cautious coexistence, with strategic opportunities. KPLC structurally weakening regardless of PollPower.

**Posture**: Strategic partnership cultivation.
- Active cultivation of CEO and Board Chair relationships
- Position as complement (un-served populations + grid services + wheeling)
- Avoid public competitive positioning
- Explore formal partnerships: open-access wheeling, grid-services procurement, joint regulatory engagement

**Risk**: KPLC executive sees PollPower as existential threat. Mitigation: build complement relationship before defensive posture activates.

### §11.6 NCBA

**Disposition**: Neutral. Communications regulation (Safaricom + M-Pesa + future mesh).

**Posture**: Compliance with notification. Voluntary notification of mesh deployments.

### §11.7 Smile ID

**Posture**: Multi-vendor preparation. Build abstraction layer year 2-3 for cross-country operations.

### §11.8 International actors

| Actor | Disposition | Posture |
|---|---|---|
| **World Bank** | Strongly favorable | Active relationship; pursue grants/concessional financing (ESMAP, KOSAP) |
| **IMF** | Ambiguous | Careful diplomacy; don't pursue actively |
| **EAPP** | Aligned | Standards partnership; propose EBT-style settlement as cross-border standard |
| **AfDB** | Aligned | Funding partnership; pursue concessional financing |

### §11.9 Five-year political-economy roadmap

**Year 1**: CMA VASP application + EPRA position paper engagement + KPLC executive initiation + World Bank initial engagement.

**Year 2**: License maintenance + Class B preparation + open-access wheeling discussions + World Bank concessional financing application + EAPP outreach.

**Year 3**: Operational rhythm + EAPP technical engagement + Tanzania regulators outreach + AfDB funding partnership.

**Year 4**: Multi-country operations begin + country-specific World Bank engagement + CBK threshold approaching.

**Year 5**: Active CBK engagement at $50-100M pool + passive IMF presence + cross-border regulatory coordination via EAPP.

### §11.10 Conflicts of interest

Four conflicts warrant explicit treatment in regulatory engagement:

1. PollPower benefits structurally from KPLC tariff increases (§2.5 Interaction A)
2. PollPower-as-operator and PollPower-as-producer share interest in ratchet timing
3. PollPower's success benefits from continued KES depreciation
4. Cooperative model differs from traditional SACCO in ways that could undercut SACCO regulatory protections

**Naming these in regulatory engagement is better than hiding them.** Regulators discover hidden conflicts and become adversarial; acknowledge disclosed conflicts and incorporate into dialog.

### §11.11 Summary

| Institution | Disposition | Posture | Key risk |
|---|---|---|---|
| CMA | Mostly cooperative | Active partnership | Adverse VASP framework |
| EPRA | Aligned | Reference implementation partner | Technical guidelines unmet |
| CBK | Neutral now / adversarial at scale | Threshold diplomacy | Late engagement |
| KPLC | Cautious coexistence | Strategic cultivation | Executive sees as threat |
| NCBA | Neutral | Compliance with notification | Mesh jurisdictional question |
| Smile ID | Commercial partner | Multi-vendor preparation | Vendor lock-in at scale |
| World Bank | Strongly favorable | Active relationship | None notable |
| IMF | Ambiguous | Careful diplomacy | Monetary-sovereignty framing |
| EAPP | Aligned | Standards partnership | Coordination overhead |
| AfDB | Aligned | Funding partnership | None notable |

**The most consequential political-economy activity for the next 18 months is CMA consultation participation + EPRA reference-implementation engagement.** Those two relationships, done well, materially de-risk PollPower's regulatory environment for the next 5 years.

---

## PART 2 CONCLUSION

- **Adoption trajectories** depend on 5 variables PollPower partially controls. Aggressive becomes more likely over 25 years if early-stage execution holds.
- **Distributional effects** positive for lowest-income consumers; require explicit design intervention to reach women, undocumented residents, and producer participants across income classes.
- **Macroeconomic interactions** scale non-linearly. Negligible at pilot, visible at $100M pool, systemic at $1B+, demanding structural change at $10B+.
- **Cross-border expansion**: East Africa near-term; Nigeria potentially earlier than Phase 5; savings-protection markets later phase.
- **Failure scenarios** mostly graceful (pool solvency invariant protects participants); 5 catastrophic-medium-probability scenarios cluster high-leverage risks.
- **Political-economy** posture maps to 4 categories: active partnership, strategic cultivation, threshold diplomacy, operational compliance.

---

## STUDY CONCLUSION

The study traces PollPower from deployed state through projected 25-year trajectory across rigorous tokenomics (Part 1) and long-run societal outcomes (Part 2).

**The findings**:

1. **System invariants mostly enforced** where whitepaper claims, with v5.1 cutover and v5.2 per-coin metadata both required to align deployed behavior with documented promises.

2. **Tokenomic design is structurally sound** at all reasonable scales.

3. **PollPower at protocol scale is operator-with-small-producer-tail.** Cooperatives are the network; PollPower provides protocol infrastructure.

4. **Self-sustainability achievable at ~500K-1M households** under proposed ratchet schedule and conservative growth.

5. **Dual-track raise ($4.3M floor / $11.6M ceiling)** supports grant + climate-VC + strategic-DFI narratives simultaneously.

6. **EBT's distinguishing system-level property is graceful collapse.** Failure scenarios shrink the network rather than destroy holder value.

7. **Maximum political-economy de-risking** comes from CMA consultation + EPRA reference-implementation engagement over the next 18 months.

8. **The five highest-leverage design items**:
   - v5.1 cutover (closes settlement-relayer compromise)
   - v5.2 per-coin metadata (closes Pawacoin per-EBT ledger risk; enables chain-derivable pool liability)
   - Variable operations slice with published schedule + multi-sig governance
   - Capacity slice mechanics with `was_peak` per-coin flag
   - Cooperative bylaw templates with investor-share caps + term limits + member-purchase options

The study is not a prediction; it's a framework for honest self-assessment. PollPower's success depends on execution discipline this study cannot guarantee. The energy economy described is structurally credible. Whether it materializes depends on PollPower's choices over the next 24 months.

*— Filed by Joi, 2026-06-07*
