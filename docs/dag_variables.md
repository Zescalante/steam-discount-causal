# DAG Information

## Variables

Outcome: Number of concurrent players at time t, Y(t)
Treatment/Exposure: Game gets discounted, D

Game Age, A, Observed
Calendar Time, CT, Observed
Price, P, Observed
Spillover (Other game discount affects this one), SO, Observed
Publisher Promotion, PP, Observed

Store Visibility, V, Unobserved
Stable Traits (genre appeal, game quality), ST, Unobserved
Popularity (interest surges, attention), PO, Unobserved
External Events (e.g. popularity surge unrelated to price drop, temporary outage), EE, Unobserved
Seasonal Sale, SS, Unobserved
Ongoing Support (DLC/Updates), OS, Unobserved
Competing Releases, CR, Unobserved

## Legend

Green Ellipse: Treatment variable
Grey Ellipse: Unobserved variable
Blue Ellipse, Black Border: Outcome
Blue Ellipes: Ancestor of outcome
Pink Ellipse: Ancestor of outcome and exposure
Pink Arrow: Biasing path
Green Arrow: Causal path


## Paths

D → P/V/PO → Y:  The main causal path. Total effect is the sum of P/V/PO. The effect I want to study.

| Path | How it’s handled | How to check |
| --- | --- | --- |
| D ← SS ← CT → Y | CT observed. Time-fixed effects to block. | Drop storewide sale windows. Check if results differ for off-sale discounts |
| D ← OS → Y | OS unobserved confounder. Not handled. | Pre-trends; placebo dates; sensitivity analysis; a limitations note |
| D ← OS → PO → Y | OS unobserved. Not handled. | Pre-trends; placebo dates; sensitivity analysis; a limitations note |
| D ← Y(t-1) → Y(t) | Design (comparison games matched on their pre-discount trajectory, or conditioning on pre-discount outcomes) | Pre-trends (leads); balance on pre-period trends |
| D ← Y(t-1) ← ST → Y(t) | ST stable. Game-fixed effects | Pre-trends (leads); balance on pre-period trends |
| D ← A → Y | A is observed confounder. Compare games of similar age (age bins, matching, or age-bin-by-time effects) | Balance on age |
| D ← ST → Y | ST stable confounder. Game-fixed effects | Pre-trends (leads); balance on pre-period trends |
| D ← SS → Y | SS is confounder. Time effects to block | Dropping windows |
| D ← SS → SO → Y | Time effects to block | Dropping windows? |
| D ← SS ← CT → CR → Y | Time-fixed effects to block. | Drop competing release windows. Check if results differ for off-sale discounts |
| D ← EE → Y | EE is an unobserved confounder. Not handled | Pre-trends (did a surge begin before the discount?), drop events with unusual spikes just before the discount, and sensitivity analysis |
| D ← PP → Y | PP is confounder. Flagging publisher-wide promotion days and control for them or restrict to isolated discounts | Dropping PP windows and comparing estimates with and without those events |
| D ← PP → SO → Y | Flagging publisher-wide promotion days and control for them or restrict to isolated discounts | Dropping PP windows and comparing estimates with and without those events |
| D → PO ← OS → Y | Collider path. Closed by default. No handling. Don’t adjust for PO | — |


## Notes

Some arrows (e.g. EE, SO, CR) into Y(t-1) were exluded from the DAG for visually clarity. These are implicitly assumed.