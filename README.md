# Why GDP Misses the Real Cost of the EV Crash Paradox

Analysis and structured source datasets examining why headline EV safety claims ("42% fewer crashes"), collision repair costs, and US GDP estimates appear to contradict each other—and why measured GDP systematically underestimates the real economic and human cost of motor vehicle crashes.

## Headline Numbers

| Metric | Value | Source |
| --- | --- | --- |
| Annual US societal crash harm (incl. quality of life) | **$1.37T** (~$1.4T) | NHTSA 2019 (Revised) |
| Annual US economic crash cost | **$340B** (1.6% of 2019 GDP) | NHTSA 2019 (Revised) |
| Implied non-market quality-of-life harm invisible to GDP | **~$1.03T** | Derived ($1.37T − $340B) |
| Discounted lifetime cost per fatality (economic vs. societal) | **$1.6M vs. $11.3M** (7×) | NHTSA 2019 (Revised) |
| Paired same-driver Tesla crash rate vs. gas | **4.84 vs. 5.99** per M mi (−19%) | CMT.AI (Dec 2026) |
| US repairable collision claim severity gap (Q3 2026) | **$5,810 BEV vs. $4,771 ICE** (+$1,039) | Mitchell (Dec 2026) |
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
3. **Mitchell total-loss truncation:** Repairable claim averages exclude totaled vehicles. When pricier EV wrecks cross the total-loss threshold, they leave the repairable average and shift into replacement-vehicle spending.
4. **Macro timing & smoothing:** Q3 GDP covers July–September 2026, while CPI/PCE/payrolls reflect November 2026. BEA measures P&C insurance output using historically smoothed "normal" losses rather than live claim payouts.
