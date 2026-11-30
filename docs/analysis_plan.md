
# Motivation and Analysis Outline

Do discounts drive lasting engagement, or just a temporary spike? 

Here, I'll describe the dataset used, and broadly describe the plan for analysis before analyzing any outcomes. 

## The Data

Source of data: https://data.mendeley.com/datasets/ycy3sy3vj2/1

We have a time-series dataset of the player counts, pricing history, and other metadata of 2000 apps (mostly games) from Steam. The 2000 apps were chosen from those with the highest player count within last 24 hours of 2017-12-11. Player count history is available for each app from (2017-12-14, 2020-08-12). For non free-to-play games, pricing history is included within (2019-04-07, 2020-08-12). Full attribute/metadata info available at the [source](https://data.mendeley.com/datasets/ycy3sy3vj2/1).


## Estimand, Treatment, Control Units

Question to answer: Do discounts raise engagement lastingly, or only transient (briefly)? To define "lasting" I'll consider a couple of variants of event-time windows.

Event-time windows: short-run, maybe one week following (days 0-7), and then persistence being a window after the discount ends. Discount durations vary, so I'll measure persistence relative to the end date. I'll also track a cumulative effect over 1-2 months (likely 2 months).

Method to employ: I'll utilize a staggered/stacked difference in difference (DiD) analysis, with event-study estimates using the [Callaway-Sant'Anna](https://www.sciencedirect.com/science/article/pii/S0304407620303948) estimator as primary, and two-way fixed effects for contrast.

To do:

Review the following: 

- [Causal Inference: The Mixtape (Cunningham)](https://mixtape.scunning.com/) and [The Effect (Huntington-Klein)](https://theeffectbook.net/index.html)
- [Goodman-Bacon (2021)](https://www.sciencedirect.com/science/article/pii/S0304407621001445): why two-way fixed effects fails with staggered timing.
- [Callaway & Sant'Anna (2021)](https://www.sciencedirect.com/science/article/pii/S0304407620303948) and [Sun & Abraham (2021)](https://www.sciencedirect.com/science/article/pii/S030440762030378X), the modern estimators.
- [Roth et al. (2023)](https://www.sciencedirect.com/science/article/pii/S0304407623001318), a DiD review, and [Rambachan & Roth](https://academic.oup.com/restud/article/90/5/2555/7039335), on sensitivity to parallel trends.

Estimand: The average difference, k days after an off-sale discount begins, between treated games' log mean concurrent players, and what they would've had without it, for popular paid games with no discount in the preceding N days.

Unit: Game i on day t. 
Outcome (Y): Log(mean daily concurrent players). Peak could be used as a robustness check.

For the treatment (D), I'll choose any discount depth (>0%) as a minimum treatment (need to look at the distribution of depths, and likely choose a non-zero minimum). I'll choose a no-discount window beforehand of a month(?), but before committing, first I need to see the distribution of gaps between discounts, and decide on a length that keeps enough events.

I need to decide on an event rule around which discounts qualify:

Should I go with only the first discount of the game? This might not be the first ever discount (since price history starts later through the data), so it might rule out many games, but this is the simplest.

Or, I could go with a stacked events (sequential) approach. More complicated in the design, but uses more of the data.

Prior to checking the data, I'll choose that, if there are fewer than 400 (20% of 2000) clean first-discount events, I'll use the stacked event approach.

What about the control group? This could be composed of not-yet-treated (not yet discounted) games, never-treated (never discounted) games, or matched games? 

I'll go with "clean" controls, that being games not discounted in the event window. Games that are never discounted may be systematically different. 

## Factors to Consider

- Seasonal (steam) sales affect many games at once, so I'll consider only off-sale discounts. Anticipation of broad sales may factor, so I'll need to be aware of this for pre-trends. I need to estimate leads ~-30 to -1 days and pick a reference day before anticipation could start. Maybe I could focus on off-sale discounts and exclude a buffer period around storewide sales.

There's no attribute incdicate when a steam sale occurs, so I'll need to infer it from days with an unusually large of games are discounted at once. Need to set a threshold for this. I could check with known sale dates.

- This dataset is very much affected by the COVID surge. Time-effects can handle the common part, but certain genres (social/multi) likely surged more. Primary analysis will be with time effects, with a robustness run excluding the COIVD period, and need to choose a cutoff date before seeing results. I could also consider restricting the primary window to pre-COVID, depending on the number of surviving events.

- Spillover interference likely: one game being discounted likely affects outcome of another game. Violates no-interference assumption.

- Similarly, competing releases: games release on the same day could impact player numbers. Since the games were chosen at the start of the available history, newer releases aren't tracked in the data, so this is unobserved. This could be a big confounder in the analysis, but accounting for it would require including external dates on big releases during the period; outside the scope of the study (for now).

- Possible heterogeneous effects: outcomes might differ by genre, discount depth, game age, etc.
 
- Selection bias: We consider only the top-played games. 

- Free-to-play games: Can I utilize these in the analysis? They have no price history, and likely different engagement dynamics. Maybe use them as a diagnostic group for platform-wide shocks, but that's secondary.

- Discount duration: price changes lasting under 24 hours aren't listed in the data.

## Note 

This study is a first foray into causal inference, to familiarize myself with the concepts/tools in an applied capacity.