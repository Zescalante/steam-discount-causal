This is the README file

**Do discounts drive lasting engagement, or just a temporary spike?**

Below I include the directed acyclic graph (DAG) (generated with [dagitty](https://www.dagitty.net/dags.html#)) corresponding to the causal assumptions made in this study. Variable descriptions and full path information is found in [dag_variables.md](docs/dag_variables.md). Green arrows indicate causal paths from the treatment D (a game is discounted) to the outcome Y (log(mean daily concurrent players)).

![alt text](docs/DAG.png)

The paths (causal/backdoor/collider) generated from this DAG can be grouped as follows:

| Group | Paths (common cause) | Handled By | Checks |
| --- | --- | --- | --- |
| Causal paths | D → P/V/PO → Y | Not blocked | None |
| Stable per-game | ST | Game fixed-effects (FE) | Pre-trends; balance on trends |
| Common across games | SS, CT → SS, CT → CR (common part), SO (common part) | Time FE | Drop storewide-sale windows; sale vs. off-sale |
| Observed, game-specific | A, PP, Y(t-1), SO/CR (varying part) | Control, match, or exclude | Balance, drop PP and release windows; alternative controls |
| Unobserved, game-specific | OS, EE | Not handled | Pre-trends; spike-exclusion; sensitivity; limitations |
| Collider | D → PO ← OS → Y | Don’t adjust for PO | None needed |







## Data 

The raw datasets are not included in this repository. Download the dataset from the [source](https://data.mendeley.com/datasets/ycy3sy3vj2/1) and place within the data directory, labeling the folder as `raw`.

