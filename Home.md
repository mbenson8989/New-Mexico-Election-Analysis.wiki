# New Mexico 2022 vs 2026 Governor Race: ΔG Method

**Version 2, built Nov 23 2026 11:19 AM CST.**

> ### [Resources](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/Resources): download the graphics
> **[Vote-flip county graphics](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/Resources#vote-flip-county-graphics)** (only the counties where Democratic governor votes really fell while Republican votes rose, 2026\*) and the **[Guarantee Clause graphic](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/Resources#guarantee-clause-graphic)** (EO 14399 checked against the Federal Register).

> **\*2026 figures are UNOFFICIAL.** They come from the New Mexico Secretary of State (SOS) results site, which labels the November 3, 2026 general election "Unofficial Results" (last updated 11/12/2026 11:07 AM MT; downloaded Nov 19, 2026, about 5:39 PM CST). The State Canvassing Board has not certified them. 2022 figures are the SOS **Official Results** for the November 8, 2022 general election. Governor and Lieutenant Governor race. Votes are votes for the Democratic ticket, not a count of registered Democrats who voted. Every 2026 figure and everything computed from it is marked \*. These pages measure a pattern; they make no claim about intent, fraud or cause.

Method developed by Morissa Benson (CD3 Vice Chair, Nebraska GOP). Data: New Mexico Secretary of State (SOS) results site (county exports, county results pages, voter-turnout pages) and SOS Voter Registration Statistics reports, compiled 19–20 Nov 2026. It began with her [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) on the Nebraska Election Analysis wiki; this wiki applies the same county-by-county arithmetic to all 33 New Mexico counties. New Mexico's multiplier, offset and constant are fitted from New Mexico data only.

## Contents

Start with Cedar County, Nebraska. That is where this began: a small all-mail county where registered Democrats fell from 976 to 826 while Democratic governor votes rose from 466 to 681. The New Mexico pages then build up from one county (Lea) to all 33 counties and to the statewide formula.

1. [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit): what Cedar's routine manual audit covered and found (Nebraska wiki)
2. [Bottom-Up Reverse Math](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/Reverse-Math): Lea County → all 33 counties → New Mexico statewide, plus the full county tables (largest to smallest population)
3. [Locked New Mexico Formula](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/Locked-New-Mexico-Formula): the Surplus Equation S = −12.20 × (D/100) + 15.27\*, with a blank fill-in template and a worked example
4. [Floor and Ceiling Counties](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/Floor-and-Ceiling): the counties at the bottom and top, ΔG extremes and the over-ballot check
5. [Graphs](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/Graphs): county slope chart, fit scatters, residual bars, implied-vote bars, gap and ΔG charts
6. [Resources](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/Resources): vote-flip county graphics, the Guarantee Clause graphic, downloads

## Statewide at a glance

| Measure | 2022 (official) | 2026\* (unofficial) | Change |
|---|---|---|---|
| Democratic registered voters (SOS report Oct 31, 2022 / Oct 30, 2026) | 602,433 | 578,628 | -23,805 (-4.0%) |
| Total registered voters (same reports) | 1,362,028 | 1,462,993 | +100,965 |
| Democratic governor votes (Lujan Grisham 2022, Haaland 2026) | 370,168 | 416,372\* | +46,204\* (+12.5%) |
| Republican governor votes (Ronchetti 2022, Hull 2026) | 324,701 | 309,524\* | -15,177\* |
| Total ballots (SOS turnout) | 714,754 | 731,491\* | +16,737\* (+2.3%) |
| **S** = Dem votes / ballots cast | 51.79% | 56.92%\* | +5.13\* |
| **R** = Dem registered / total registered | 44.23% | 39.55% | -4.68 |
| **G** = S − R | +7.56 | +17.37\* | **ΔG = +9.81\*** |

## Key findings

- **Surplus Equation (locked form):** **S = −12.20 × (D/100) + 15.27**\* (2026, unofficial; R² = 0.056, mean absolute residual 6.01 points, largest De Baca -14.85\*). 2022 reference: S = −6.67 × (D/100) + 2.92 (R² = 0.017). Registration share alone barely predicts the surplus in New Mexico.
- **Democratic registration share fell in all 33 counties** (statewide 44.23% to 39.55%). The Democratic registered **count** fell in 29; it rose in Dona Ana, Sandoval, Otero, Los Alamos (non-loss counties).
- **ΔG is positive in all 33 counties\*** (lowest Mora +1.53\*, highest Luna +16.71\*; median +11.52\*).
- **Change-vs-drop fit (separate model):** Dem share change = +9.55 + (-0.795) × registration-share drop, R² = 0.227\*. The **NM constant is +9.55 points**\*. Residuals against it, solved backward: largest positive implied extra votes Dona Ana +1,615, Lea +823, Valencia +584\*; 19 counties positive (sum +5,692\*), 14 negative (sum -14,249\*), net -8,557\*.
- **Floor (most Republican baseline, lowest 2022 Democratic share of ballots):** Lea 14.99%. **Ceiling (highest 2022 share):** Taos 76.08%. See [Floor and Ceiling Counties](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/Floor-and-Ceiling).
- **Over-ballot check** (Democratic + Republican governor votes greater than ballots cast): **no county in 2022 or 2026\***. The closest is Harding 2026, 6 ballots to spare.

## Verification

Every figure for all 33 counties was checked in **two independent passes** against the raw SOS files before anything was published:

| Pass | Method (written separately, no shared code) | Cells checked | Matched | Mismatched |
|---|---|---|---|---|
| Pass 1 | pandas on the SOS governor county export, BeautifulSoup over every precinct row of the SOS turnout page, pypdf token stream of the SOS registration reports, closed-form least squares | 1170 | 1170 | 0 |
| Pass 2 | second-source SOS files: the 66 per-county SOS results pages (stdlib HTML parser), the 66 per-county SOS turnout exports (raw OOXML, no spreadsheet library), pdfplumber word positions on the registration reports, Decimal arithmetic | 1170 | 1170 | 0 |
| Cross-check | Pass 1 vs Pass 2, cell by cell | 1170 | 1170 | 0 |

Each comparison covers all 33 counties x 26 displayed cells (population, votes, ballots, registration, S, R, G, changes, Delta-G, expected, residual, implied votes, over-ballot flags), the 3 change-vs-drop fit values, and the share-version cells (33 counties x 9 share cells, including the Nebraska-style gap in votes, plus 12 share-fit values: multiplier, offset, R², mean absolute residual, largest county and largest residual for 2026 and 2022), compared at the displayed precision. Result: **every cell matched; nothing shipped unmatched.**

Reports: `verification/VERIFICATION.md` and `verification/verification_report.json` in the [data repository](https://github.com/mbenson8989/New-Mexico-Election-Analysis).

## Sources

| Data | Source | Status |
|---|---|---|
| 2022 governor votes by county | SOS results site, 2022 General (eid 2838), Governor and Lieutenant Governor, "County Level" export; cross-checked against the 33 SOS county results pages | Official (last updated 11/29/2022 4:39 PM MT) |
| 2026 governor votes by county | SOS results site, November 3, 2026 General, same export and county pages | **Unofficial\*** (last updated 11/12/2026 11:07 AM MT) |
| Ballots cast by county | SOS "Voter Turnout" page (sum of every precinct's Ballots Cast) and the SOS per-county turnout export ("Votes Cast"); the two agree in all 66 county-years | 2022 official, 2026 unofficial\* |
| Party registration by county | SOS "New Mexico Voter Registration Statistics, Statewide by County": **As of October 31, 2022** (8 days before the Nov 8, 2022 election) and **As of October 30, 2026** (4 days before the Nov 3, 2026 election); the closest pre-election reports | Official SOS reports |
| Population (sort order) | U.S. Census Bureau Vintage 2025 county estimates (co-est2025-alldata.csv, POPESTIMATE2025) | Official estimate |

The SOS 2022 General Recount (Dec 5, 2022, eid 2839) covered Legislative contests only; the governor race was not recounted, so the 2022 official governor figures stand as used.

---
**Related:** [Bottom-Up Reverse Math](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/Reverse-Math) · [Locked New Mexico Formula](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/Locked-New-Mexico-Formula) · [Floor and Ceiling Counties](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/Floor-and-Ceiling) · [Graphs](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/Graphs) · [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
