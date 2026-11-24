# New Mexico 2022 vs 2026 Governor Race: ΔG Method

> **\*2026 figures are UNOFFICIAL.** They come from the New Mexico Secretary of State (SOS) results site ([electionresults.sos.nm.gov](https://electionresults.sos.nm.gov/)), which labels the November 3, 2026 general election "Unofficial Results" (last updated 11/12/2026 11:07 AM MT; downloaded Nov 19, 2026). The State Canvassing Board approves the canvass on the third Tuesday after the election, Nov 24, 2026 (NMSA 1978, § 1-13-15); these pages will be re-run after certification. 2022 figures are SOS official results. Governor and Lieutenant Governor race. Denominator: total ballots cast (SOS turnout), in both years. Registration: all registered voters, SOS "Statewide by County" reports as of Oct 31, 2022 and Oct 30, 2026. These pages measure a pattern; they make no claim about intent, fraud or cause.

Method developed by Morissa Benson (CD3 Vice Chair, Nebraska GOP). It began with her [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) on the [Nebraska Election Analysis wiki](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki), the origin of the ΔG method. This wiki applies the same county-by-county arithmetic to all 33 New Mexico counties, using New Mexico SOS numbers only. New Mexico has party registration, so D is real Democratic registration, and New Mexico publishes ballots cast by county for both years, so the denominator is total ballots cast (the Nebraska basis; Kansas had to use governor votes). Rebuilt in the Kansas wiki's structure Nov 24, 2026.

**New here? Start with the [README](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/README).** &nbsp;|&nbsp; **[Resources](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/Resources): ten shareable county graphics, the Guarantee Clause graphic, the Attorney General letter and the 33 county clerk letters.**

## Contents

Start with the Cedar County audit in Nebraska. That is where the method began. The New Mexico pages then build up from one county (Luna, the ceiling county) to the six largest counties, to all 33 counties, and to the formula.

1. [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) (Nebraska wiki): where the method started
2. [Bottom-Up Reverse Math](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/Reverse-Math): Luna → the six largest counties → all 33 counties, the New Mexico-only constants fitted from New Mexico data, and the expected-loss residual layer
3. [Locked New Mexico Formula](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/Locked-New-Mexico-Formula): the Surplus Equation, a blank fill-in template and a worked example (Lea)
4. [Floor and Ceiling Counties](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/Floor-and-Ceiling): the counties at the top and bottom, the floor and ceiling constants, and the ballots-cast (over-ballot) check
5. [Graphs](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/Graphs): county slope chart, forward-fit scatter, ΔG by population, stacked share bars with registration loss
6. [New Mexico County PDF Information](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/New-Mexico-County-PDF-Information): downloadable 33-county PDF of Democratic registration, Democratic governor votes and total ballots, 2022 vs 2026\*

## Statewide at a glance

| Measure | 2022 (official) | 2026\* (unofficial) | Change |
|---|---|---|---|
| Democratic registration (SOS reports Oct 31, 2022 / Oct 30, 2026) | 602,433 | 578,628 | -23,805 |
| Total registration (same reports) | 1,362,028 | 1,462,993 | +100,965 |
| Democratic governor votes | 370,168 (Lujan Grisham) | 416,372\* (Haaland) | +46,204\* |
| Total ballots cast (SOS turnout) | 714,754 | 731,491\* | +16,737\* |
| Democratic share of ballots cast | 51.79% | 56.92%\* | +5.13 pts\* |
| Democratic registration share | 44.23% | 39.55% | -4.68 pts |
| G = vote share − registration share | +7.56 | +17.37\* | ΔG +9.81\* |

## County results in brief

- **ΔG rose in 33 counties and fell in 0.** County median ΔG is +11.52\* (mean +10.73\*), ranging from +1.53\* (Mora) to +16.71\* (Luna). Democratic vote share rose in 30 counties; registered Democrats fell in 29 of 33, and the Democratic share of registration fell in all 33.
- **Ceiling counties** (five largest ΔG): Luna +16.71\*, Lea +16.41\*, Hidalgo +14.62\*, De Baca +13.60\*, Curry +13.50\*.
- **Floor counties** (most Republican baseline): Lea has the lowest 2022 Democratic share of ballots cast in the state (14.99%). The floor cluster is Lea, Eddy, De Baca, Union; its median ΔG, the **floor constant**, is +13.18\*. In New Mexico the floor counties moved more than the state as a whole, the opposite of Kansas.
- **Size slope:** ΔG changes -0.25 points for every tenfold increase in population (r = -0.05, p = 0.80): county size explains almost none of the spread. The **ceiling constant** (median ΔG of the three largest counties, Bernalillo, Dona Ana, Sandoval) is +8.05\*; with Santa Fe, San Juan and Valencia added it is +9.06\*.
- **New Mexico-only constants** (least squares, S = m·(D/100) + b, New Mexico data only): 2022 m = -6.67, b = 2.92 (R² 0.017, residual SD 8.54 pts); 2026\* m = -12.20, b = 15.27 (R² 0.056, residual SD 7.81 pts). Registration share barely predicts the surplus in either year. See [Bottom-Up Reverse Math](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/Reverse-Math#new-mexico-only-constants-forward-surplus-fit).

## Read this before using the numbers

- **New Mexico moved a lot, and everywhere.** Statewide ΔG is +9.81\*, and ΔG is positive in every county. About half of it is the drop in the Democratic share of registration (44.23% → 39.55%); the rest is the rise in the Democratic share of ballots (51.79% → 56.92%\*).
- **The field changed.** In 2022, 17,387 governor votes went to candidates other than the Democratic and Republican tickets; in 2026\*, 0 did. Because the denominator is ballots cast, that shift is part of the change in Democratic share.
- **A large ΔG is not evidence of altered votes.** Candidate choice, crossover voting by Republicans and voters who decline to state a party, turnout differences, and registration-list maintenance all move these numbers. The arithmetic cannot separate them.
- **2026 is unofficial.** Every 2026 figure is marked \* and will be re-run after the State Canvassing Board approves the canvass.

## Verification

Every county figure on these pages was computed twice, by two independently written programs reading the raw SOS files: the original pass 1 / pass 2 pipeline (33 counties x 13 count fields, the second pass re-reading the 66 SOS county results pages and 66 county turnout exports), and then, for this rebuild, Kansas-parity pass A (pandas/statsmodels) and pass B (standard library with exact fractions). The two Kansas-parity passes compared 1,531 values key by key with **0 mismatches**. County sums equal the SOS statewide totals in both years. Every number written into these pages, the graphics, the letters and the PDF was then checked against pass B by script. Reports are in the repo's `verification/` folder.

## Sources

All election and registration numbers come from the New Mexico Secretary of State. Population (used only for sort order and the size slope) is from the U.S. Census Bureau. Retrieved Nov 19, 2026 (America/Chicago); clerk and equipment sources Nov 24, 2026.

| Data | Status | URL |
|---|---|---|
| 2022 general, Governor and Lieutenant Governor, "County Level" export and county results pages | OFFICIAL (last updated 11/29/2022 4:39 PM MT) | https://electionresults.sos.nm.gov/resultsSW.aspx?type=SW&map=CTY&eid=2838 |
| 2026 general, Governor and Lieutenant Governor (Haaland D, Hull R), same export and pages | **UNOFFICIAL\*** (last updated 11/12/2026 11:07 AM MT) | https://electionresults.sos.nm.gov/resultsSW.aspx?type=SW&map=CTY |
| Ballots cast by county (Voter Turnout page and county turnout exports; the two agree in all 66 county-years) | 2022 official, 2026 unofficial\* | https://electionresults.sos.nm.gov/VoterTurnoutDetails.aspx |
| Voter registration by county and party, as of Oct 31, 2022 ("Statewide by County") | SOS report | https://www.sos.nm.gov/sos-archive/voter-statistics-data-archive/2022-voter-statistics-data/ |
| Voter registration by county and party, as of Oct 30, 2026 ("Statewide by County") | SOS report | https://www.sos.nm.gov/voting-and-elections/data-and-maps/voter-registration-statistics/2026-voter-registration-data/ |
| County population, July 1, 2025 | U.S. Census Bureau Vintage 2025 | https://www2.census.gov/programs-surveys/popest/datasets/2020-2025/counties/totals/co-est2025-alldata.csv |

The SOS 2022 General Recount (Dec 5, 2022) covered legislative contests only; the governor race was not recounted. Data files, charts and scripts: [mbenson8989/New-Mexico-Election-Analysis](https://github.com/mbenson8989/New-Mexico-Election-Analysis).

**Other state wikis:** [Nebraska](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki) · [Iowa](https://github.com/mbenson8989/Iowa-Election-Analysis/wiki) · [South Dakota](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki) · [Texas](https://github.com/mbenson8989/Texas-Election-Analysis/wiki) · [Michigan](https://github.com/mbenson8989/Michigan-Election-Analysis/wiki) · [Kansas](https://github.com/mbenson8989/Kansas-Election-Analysis/wiki)

## Added Nov 24, 2026: expected-loss residual layer

As on the Kansas wiki, [Bottom-Up Reverse Math](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/Reverse-Math#expected-loss-residual-and-backward-solved-offset-votes-neiasd-method) has a separate, labelled section that applies the Nebraska / Iowa / South Dakota reverse step: residual = ΔG − expected loss from the registration-share decline, then solved backward for offset votes, on the ballots-cast denominator. The [Locked New Mexico Formula](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/Locked-New-Mexico-Formula) page is unchanged. Statewide, the residual is +5.13\* points (+37,536\* votes pooled); the county median is +5.37\*, and the residual is positive in 30 of 33 counties. 2026 figures are unofficial.

---
**Related:** [Bottom-Up Reverse Math](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/Reverse-Math) · [Locked New Mexico Formula](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/Locked-New-Mexico-Formula) · [Floor and Ceiling Counties](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/Floor-and-Ceiling) · [Graphs](https://github.com/mbenson8989/New-Mexico-Election-Analysis/wiki/Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
