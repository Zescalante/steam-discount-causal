# Limitations of the Analysis

Here I list the limitations of both the dataset and the analysis. What can/can't this study reveal.

---

- Spillover interference likely: Comparision games could lose players to the treated game. Violates no-interference assumption. Depending on the analysis carried out, a treated game's discount pulls players from comparison games, so those controls are contaminated and DiD could overstate the effect. If games within the same genre life each other, DiD will understate the effect. How to mitigate: compare the control definitions, and need to use controls from different genres or publishers.

- Selection bias: We consider only the top-played games, and excude later releases that release within the dataset history. Also, publishers choose when to discount, so I'm estimating the the effect for games that discount (average treatment of treated group, ATT), not what would happen for randomly-assigned discounts. Hence this analysis is likely not generalizable to the entire Steam catalogue.

- External events: This is an unobserved confounder that could heavily impact the treatments/controls, and the analysis as a whole, but only if it's tied to discount timing. 

- DLC/Game Updates: Influence from developer support of a game is not handled in this analysis. Unobserved, not controlled, and likely biases both discount odds and player counts upward. Information on game updates is not available in this dataset, so correlation analysis with the outcome is beyond the scope of this study.

- Outcome as proxy: Concurrent players aren't revenue, new buyers, or individual retention.

- Time: This dataset contains history ending in 2020, so any findings may not carry to today.

- Parallel Trends: This is untestable (pre-trends is only partial evidence), and heterogeneity results are exploratory 