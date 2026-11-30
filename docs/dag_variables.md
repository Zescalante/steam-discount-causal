# Deciphering the DAG 

## Variables

- **Outcome**: Number of concurrent players at time t, Y(t)
- **Treatment/Exposure**: Game gets discounted, D

### Observed

- **Game Age, A**, the time elapse (in days) since release of the game
- **Calendar Time, CT**
- **Price, P**, current price on day t
- **Spillover, SO**, interference, comparision games could lose players to the treated game
- **Publisher Promotion, PP**, indicator of a publisher-wide discounting of games

### Unobserved 

- **Store Visibility, V**, a measure of a game's visibility on Steam
- **Stable Traits, ST**, assumed as unchanging aspects of the game (genre appeal, game quality)
- **Popularity, PO**, interest surges, attention on the game
- **External Events, EE**, outside events causing popularity surges unrelated to a game's price drop, temporary Steam site outage, etc.
- **Seasonal Sale, SS**, sales discounting a wide array of games (unrelated by publisher, genre, etc.)
- **Ongoing Support, OS**, this covers DLC/updates leading to a game's discount or a rise in popularity PO
- **Competing Releases, CR**, alignment of game releases influencing one another's player counts

## Legend

- **Green ellipse**: Treatment variable
- **Grey ellipse**: Unobserved variable
- **Blue ellipse**, black border: Outcome
- **Blue ellipse**: Ancestor of outcome
- **Pink ellipse**: Ancestor of both outcome and exposure
- **Pink arrow**: Biasing path
- **Green arrow**: Causal path


## Paths

D → P/V/PO → Y:  The main causal path. Total effect is the sum of P/V/PO.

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

| Group | Paths (common cause) | Handled By | Checks |
| --- | --- | --- | --- |
| Stable per-game | ST (both rows) | Game fixed-effects (FE) | Pre-trends; balance on trends |
| Common across games | SS, CT → SS, CT → CR (common part), SO (common part) | Time FE | Drop storewide-sale windows; sale vs. off-sale |
| Observed, game-specific | A, PP, Y(t-1), SO/CR (varying part) | Control, match, or exclude | Balance, drop PP and release windows; alternative controls |
| Unobserved, game-specific | OS (both rows), EE | Not handled | Pre-trends; spike-exclusion; sensitivity; limitations |
| Collider | D → PO ← OS → Y | Don’t adjust for PO | None needed |
| Causal paths | D → P/V/PO → Y | Not blocked | None |

## Notes

Some arrows (e.g. EE, SO, CR) into Y(t-1) were exluded from the DAG for visual clarity. These are implicitly assumed.