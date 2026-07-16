# Unit Economics & Capacity Model

> All figures are pre-benchmark hypotheses (cross-checked against market research in `01-validation-report.md`). The model is deliberately simple — for a 2-person services firm the only three variables that matter are **price, founder-days, and win rate**.

## 1. The founding constraint: time, not money

This business needs ~€2.5k of cash to validate and essentially no capital to run. The scarce resource is **founder-days**. Model everything in founder-days (fd) and judge every offer on **€ revenue per founder-day consumed** (all-in: sales effort + prep + delivery + follow-up).

Assumed availability (side-start): **1.5–2 days/week per founder** ≈ 140–185 fd/year combined (46 working weeks). A fixed ~50 fd/year baseline goes to marketing, content refresh, admin, and the weekly founder session — before any client work.

## 2. Cost per engagement (all-in founder-days)

| Offer | Sales (incl. losses) | Prep/custom | Delivery | Follow-up | Total fd | Price hypothesis | €/fd |
|---|---|---|---|---|---|---|---|
| Boardroom Masterclass (half-day, both) | 1.5 | 1.0 | 1.0 | 0.5 | **4.0** | €4,250 avg | ~€1,050 |
| AI Leadership Program (3 half-days) | 2.0 | 2.0 | 3.0 | 1.0 | **8.0** | €16,000 | ~€2,000 |
| AI Opportunity Sprint (3–4 wks) | 2.5 | — | 12.0 | 1.5 | **16.0** | €18,000 | ~€1,100 |
| Fractional advisor (per month) | 0.2 | — | 3.0 | — | **3.2** | €4,000 | ~€1,250 |
| Compliance pack (attach) | 0 | 0.5 first time, then 0.1 | — | — | ~0.1 | €2,000 | very high |

Reading this table:
- **The Leadership Program is the engine** (~€2,000/fd) — masterclasses are the *door-opener* priced to convert, programs and retainers are where margin lives. Sales motion should always push 1→2/3/4.
- First deliveries will cost 2–3× these prep numbers (curriculum build). Treat that as capitalized R&D, amortized over every later delivery — and the reason not to gold-plate v0.1.
- A senior freelance AI consultant in NL bills roughly €1,100–1,600/day but only for delivered days, with dead time between gigs. The ladder model reaches similar €/fd *including* sales time, plus compounding assets (curriculum, brand, pain log) a day-rate freelancer never builds.

## 3. Year-1 scenarios (12 months after the validation sprint)

| | Conservative | Base | Strong |
|---|---|---|---|
| Masterclasses | 8 → €34k | 14 → €60k | 20 → €85k |
| Leadership Programs | 1 → €16k | 3 → €48k | 5 → €80k |
| Opportunity Sprints | 1 → €18k | 2 → €36k | 4 → €72k |
| Retainer-months | 0 | 6 → €24k | 18 → €72k |
| Compliance packs | 2 → €4k | 6 → €12k | 10 → €20k |
| **Revenue** | **€72k** | **€180k** | **€329k** |
| Client founder-days | 56 | 121 | 202 |
| + Baseline (marketing/content/admin) | 50 | 50 | 60 |
| **Total fd needed** | **106** | **171** | **262** |
| Implied days/week/founder | ~1.2 | ~1.9 | ~2.8 |
| Direct costs (insurance, tools, venues, travel, accountant, LLM subs) | ~€12k | ~€18k | ~€25k |
| **Pre-founder-comp profit** | **~€60k** | **~€162k** | **~€304k** |

Three honest observations:

1. **The Base case does not fit in 1.5 days/week.** It needs ~2 days/week/founder sustained. Either commit that time, or accept Conservative-case economics in year 1. This is the founders'-agreement conversation, with numbers.
2. **The Strong case is a full pivot-to-main-gig signal** — ~3 days/week each means ERM's other work and/or employment must shrink. Good problem, but pre-agree what triggers that decision (e.g. 2 consecutive quarters at Strong run-rate).
3. **Win-rate reality check:** Base needs ~14 masterclasses won. At a 25% win rate from qualified conversation → booking, that's ~56 qualified conversations ≈ 5/month. The 60-account list and 2 briefings/quarter in `04-validation-sprint-90-days.md` are sized to feed exactly this.

## 4. The ceiling — and why the product option exists

Two senior people selling their own days hit a hard ceiling around **€400–600k/yr** (full-time, strong utilization, premium pricing — consistent with per-partner boutique benchmarks). Beyond that, only four escape routes: hire associates (changes the identity), license curriculum to other trainers, productize into subscription offerings (refresher briefings, compliance updates), or **build the product the pain log points to**. The flywheel ambition is therefore not a nice-to-have — it is the only version of this that scales. Which is why gate G6 (pain-cluster signal) in the sprint doc is a first-class gate, not a footnote.

## 5. Sensitivities worth knowing (Base case)

- **Price −30%** (won on discounting): revenue €180k → ~€130k while fd stays ~flat → €/fd falls under €900, worse than freelancing. *Discipline on price beats volume; walk away rather than discount past the founding-client rate.*
- **Win rate 25% → 15%**: sales fd per booking rises ~60%; Base becomes ~€140k at ~2.2 d/wk. *Mitigate by selling through briefings (1-to-many) and referral gates in every engagement.*
- **One founder drops to 1 day/week**: capacity → Conservative regardless of demand. *Time commitment is the binding covenant, not revenue targets.*
- **Subsidy tailwind (upside, with fine print):** SLIM funds the *design* of learning programs (external consultants eligible) — not course fees — and sector O&O-fondsen reimburse training in specific CAOs (e.g. €1,500/employee in metaal & techniek). Where a client's sector fund applies, effective price resistance drops in exactly the segment (MKB) where it's highest; structure MKB deals as "learning-program design + delivery" to capture the SLIM-eligible part (see `02-offer-design.md`).
