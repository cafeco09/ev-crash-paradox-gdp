# Why GDP Can't See the EV Crash Paradox

Analysis and structured source datasets examining the EV crash paradox: fewer crashes and costlier repairs pull in opposite directions, while the welfare at stake sits outside GDP's scope. Headline EV safety claims ("42% fewer crashes"), collision repair costs, and US GDP estimates appear to contradict each other because GDP is an output measure, not a welfare measure. The 4× gap between $340B direct economic cost and $1.37T societal cost is a welfare-accounting gap, not a GDP accounting error.

![Summary: same-driver Tesla crashes fell 19% while repairable EV claims rose (non-Tesla BEVs +31%), Q3 2026 GDP was revised up to 4.3%, and $1.03T of NHTSA's $1.37T crash cost sits outside GDP.](charts/05_excerpt_summary_card.png)

*Summary: same-driver Tesla crashes fell 19% while repairable EV claims rose (non-Tesla BEVs +31%), Q3 2026 GDP was revised up to 4.3%, and $1.03T of NHTSA's $1.37T crash cost sits outside GDP.*

## Headline Numbers

| Metric | Value | Source |
| --- | --- | --- |
| Annual US societal crash harm (incl. quality of life) | **$1.37T** (~$1.4T) | NHTSA 2019 (Revised) |
| Annual US economic crash cost | **$340B** (1.6% of 2019 GDP) | NHTSA 2019 (Revised) |
| Implied non-market quality-of-life harm outside GDP's scope | **~$1.03T** | Derived ($1.37T − $340B) |
| Discounted lifetime cost per fatality (economic vs. societal) | **$1.6M vs. $11.3M** (7×) | NHTSA 2019 (Revised) |
| Paired same-driver Tesla crash rate vs. gas | **4.84 vs. 5.99** per M mi (−19%) | CMT.AI (Dec 2026) |
| US repairable collision claim severity gap (Q3 2026) | **$5,810 BEV vs. $4,771 ICE** (+$1,039) | Mitchell (Dec 2026) |
| US Q3 2026 repairable severity by BEV brand group | **$5,483 Tesla-only**, **$5,810 all BEVs**, **$6,255 non-Tesla BEVs** vs. **$4,771 ICE** | Mitchell (Dec 2026) |
| Auto insurance CPI monthly jump (Nov 2026, SA) | **+0.8% MoM** | BLS (Dec 2026) |

## Repository Structure

- [`article.md`](article.md) — Publication-ready long-form article draft (formatted for X Articles).
- [`sources.md`](sources.md) — Complete list of primary reports, press releases, and methodology references with exact URLs and dates.
- [`data/nhtsa_crash_costs_2019.csv`](data/nhtsa_crash_costs_2019.csv) — NHTSA 2019 revised economic cost breakdown vs. societal harm and GDP visibility notes.
- [`data/cmt_ev_behavior_and_quartiles_2026.csv`](data/cmt_ev_behavior_and_quartiles_2026.csv) — CMT.AI Dec 2026 EV vs. gas risk ratios (all-driver vs. same-driver), unpaired acceleration quartile crash rates, and paired crash-rate results.
- [`data/mitchell_repair_severity_2026.csv`](data/mitchell_repair_severity_2026.csv) — Mitchell Plugged-In Q1–Q3 2026 US repairable BEV vs. ICE claim severity and fleet shares.
- [`data/us_macro_nov_2026.csv`](data/us_macro_nov_2026.csv) — BEA Q3 2026 GDP/GDI revisions, Nov 2026 PCE vs. CPI, BLS auto repair/insurance CPI, saving rate, and timing notes.

## Key Methodological Caveats

1. **NHTSA base year:** Official comprehensive crash-cost figures are from the 2019 Revised report (published Feb 2023), reflecting 36,500 fatalities, 4.5M nonfatal injuries, and 23M damaged vehicles.
2. **CMT.AI telematics limits:** Excludes the riskiest 5% of drivers; crashes are inferred by CMT's detection model rather than police or insurer claims; no peer review; driver-assist usage on trips is unobserved; EV+gas pair count inside the 78,108 multi-vehicle driver pool is undisclosed.
3. **Mitchell total-loss truncation:** Repairable claim averages exclude totaled vehicles, which leave that average and shift into replacement-vehicle spending. In Q3 2026, Mitchell reports BEVs were totaled in 11.41% of claims versus 22.52% for ICE vehicles ([Autobody News, Dec 3, 2026](https://www.autobodynews.com/news/mild-hybrid-total-loss-values-and-claim-share-hit-records)), so ICE vehicles exit the repairable average as total losses at nearly double the BEV rate.
4. **Tesla-only paired result:** The same-driver crash reduction (4.84 vs. 5.99 per M mi, −19%, 95% CI −25% to −13%) is Tesla-specific, not all-EV; the premium gas control (−23%, 95% CI −43% to +4%) is not statistically significant.
5. **Frequency × severity is illustrative:** 0.81 × 1.218 ≈ 0.99 (−1% per mile; exact 0.9864), with Tesla's 95% CI spanning 0.91–1.06 (−9% to +6%). It pairs Tesla-only paired frequency (CMT.AI) with all-BEV repairable-claim severity (Mitchell), so it is not a matched-cohort estimate. Matched to Tesla-only severity, 0.808 × 1.149 ≈ 0.93 (−7% per mile; exact 0.9286), with Tesla's 95% CI spanning 0.86–1.00 (−14% to 0%).
6. **BEV share and insurance CPI:** BEVs were 3.29% of Q3 2026 repairable claims, part of why national aggregates can't isolate the paradox. The +0.8% MoM auto-insurance CPI jump is consistent with, not proof of, EV-driven repair pressure.
7. **Macro timing & smoothing:** Q3 GDP covers July–September 2026, while CPI/PCE/payrolls reflect November 2026. BEA measures P&C insurance output using historically smoothed "normal" losses rather than live claim payouts.
