# Addendum A: Why Energy Becomes Money

**Version 10.0 \| May 2026**

## A.1 The shape of the problem

Modern economies all have the same central trick: a government promises that pieces of paper (or digits in an account) are worth something, and we agree to that promise because everyone else does too. When the promise holds, the system works. When it weakens — through inflation, capital controls, devaluation, or political collapse — savings vanish. People who did real work to acquire that paper end up holding less than they earned.

Kenya, like most of the global south, has lived this story for decades. Kenyan savers lost roughly half their purchasing power to currency drift between 2014 and 2024. Every time the shilling weakened, the work that had bought those shillings was retroactively diminished. The work didn't change. The promise did.

What if we anchored money to something that didn't drift? Something measurable, supply-constrained, and equivalent across borders?

## A.2 The Energy-Backed Token

A kilowatt-hour is a unit of physical work. It takes the same amount of solar input to produce 1 kWh, regardless of where the sunlight was harvested. It can be measured by hardware, signed cryptographically, and verified by anyone.

PollPower issues a token — the Energy-Backed Token, or EBT — with a single immutable rule:

> **1 EBT = 1 kWh. Always.**

Every EBT in existence corresponds to one kilowatt-hour of solar energy that was generated, paid for, and delivered. There is no presale, no airdrop, no fiat-purchase path through PollPower. Tokens come into existence only when someone consumed energy and someone else produced it.

Once an EBT exists, anyone holding it has a guarantee: they can redeem it for 1 kWh of energy from any willing producer in the network, today, tomorrow, or in a decade. That floor never moves.

## A.3 Fiat-gated proof of consumption

Minting an EBT requires a strict sequence:

1.  A consumer pays for energy.

2.  The consumer consumes that energy through a registered meter.

3.  Hardware-signed proof of the consumption flows onto the blockchain.

4.  Settlement runs: 1 EBT minted per kWh delivered.

This foundational concept is what we call **fiat-gated proof of consumption**. There is no way to get an EBT without that sequence. The only path to EBT existing is through real solar work, paid for in real money, delivered through metered hardware. This in effect delivers a claim for energy to whomever contributed it.

This matters because the resulting token is bonded to physical reality. Every EBT in someone's wallet represents a kilowatt-hour that already happened.

## A.4 The two-door model

Once minted, an EBT can leave its holder's wallet through one of two doors.

The **fiat door** sends the EBT back the way it came. A producer holding an EBT can redeem it for the locked-in fiat rate — the consumer rate at the moment the EBT was minted. Tomorrow, if the network's consumer rate adjusts, newly-minted EBT will lock-in at the new rate, but EBT minted under the old rate continues to redeem at the old rate. Each EBT carries the rate it was born under. Essentially, this boils down to a “cash-out” mechanism, returning the EBT to the FIAT currency from which it came.

The **energy door** is the route an EBT takes when it’s spent on something priced in energy. The clearest example is electricity itself: PollPower honors the immutable rule of 1 kWh per token at any point of service. Beyond that, EBT can serve as general money where the price for goods and services are set by what any buyer and seller agree upon.

The market dynamics between these two options are quite different. In the FIAT world, businesses operate in a framework of scarce monetary supply whose value is continually deflating. In the EBT world, supply is continually expanding yet maintains its stable valuation.

This makes the supply economics elegant. The network's KES pool is funded once, at the moment of minting. As long as EBT recirculates within the energy economy, the pool stays untouched. When someone elects to leave the energy economy entirely, their EBT converts and the corresponding KES is redeemed. The pool is by construction always exactly large enough to cover all outstanding redemption demand.

## A.5 What the revenue split funds

When 1 EBT is minted (= 1 kWh delivered, = 32.20 KES paid by the consumer), the contract distributes it atomically across four recipients:

- **86.96% to the producer** — the registered owner of the meter that delivered the energy.

- **8.70% to operations** — the running costs of the network: gateway hardware maintenance, customer support, regulatory compliance, M-Pesa integration fees.

- **1.86% to the Solar Dividend Fund** — distributed to qualified low-income households so that even those who can't afford regular consumption have access to baseline energy.

- **2.48% to the Global DAO Pool** — community-directed initiatives: network expansion, research grants, ecosystem development.

These splits are enforced in-circuit by the EBT contract. The divisions themselves can be adjusted through network governance, but the fact of the split is structural - participants in the network get their fair share.

## A.6 Energy as a unit of account

The 1 EBT = 1 kWh floor matters most in what it makes possible beyond direct energy purchase.

A pharmaceutical company knows the energy cost to manufacture a pill. Maybe it's 0.3 kWh. That number is stable. It doesn't track inflation. If the pharmaceutical priced the pill in EBT — 0.3 EBT — the price would drift only when the manufacturing energy intensity changed, which is rare.

Compare that to the same pill's fiat price. It drifts with currency value, distributor markup, pharmacy markup, supply chain costs, and political markup at every border. A pill priced at 100 KES in 2024 might cost 130 KES in 2026 with no underlying change to the work involved.

When goods and services start being priced in EBT, a parallel economy emerges. The FIAT economy still works. People can use whichever pricing they prefer. But for goods where the input cost is dominated by energy (and that's a surprising amount of the global economy), EBT pricing is structurally more stable than FIAT pricing.

## A.7 Where to read more

- **Addendum B — Building the Network** — how the metering and gateway infrastructure produces the trustworthy "energy delivered" signal that gates minting.

- **Addendum C — Making Trust Unfakeable** — the smart contract architecture that enforces fiat-gated proof of consumption on chain, including the multi-sig governance that prevents any single party from cheating the system.

- **Addendum D — A Day in the Network** — what participation feels like for consumers, producers, and shopkeepers.

- **Addendum E — The Economy We're Building** — pilot economics, growth model, regulatory licensing, cooperative producer structure.

If a single line summarizes this addendum: EBT exists so that work can be saved at the same value at which it was earned, regardless of how anyone's FIAT currency moves.
