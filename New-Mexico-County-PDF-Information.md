# New Mexico County PDF Information

> **\*2026 figures are UNOFFICIAL.** They come from the New Mexico Secretary of State (SOS) results site ([electionresults.sos.nm.gov](https://electionresults.sos.nm.gov/)), which labels the November 3, 2026 general election "Unofficial Results" (last updated 11/12/2026 11:07 AM MT; downloaded Nov 19, 2026). The State Canvassing Board approves the canvass on the third Tuesday after the election, Nov 24, 2026 (NMSA 1978, § 1-13-15); these pages will be re-run after certification. 2022 figures are SOS official results. Governor and Lieutenant Governor race. Denominator: total ballots cast (SOS turnout), in both years. Registration: all registered voters, SOS "Statewide by County" reports as of Oct 31, 2022 and Oct 30, 2026. These pages measure a pattern; they make no claim about intent, fraud or cause.

This 2-page PDF covers all 33 New Mexico counties, 2022 vs 2026\*, in the same layout as the Nebraska 93-county and Kansas 105-county PDFs. For each county it lists Democratic registration, Democratic governor votes and total ballots cast, each with the change as a number and a percent. Counties are sorted by 2026 Democratic share of registration, highest first (Mora first; Bernalillo has the most registered Democrats). The statewide total is the last row.

**[Download the New Mexico 33-County PDF](https://raw.githubusercontent.com/mbenson8989/New-Mexico-Election-Analysis/main/New_Mexico_33_County_Democratic_Registration_and_Vote_Change.pdf)** · [view it on GitHub](https://github.com/mbenson8989/New-Mexico-Election-Analysis/blob/main/New_Mexico_33_County_Democratic_Registration_and_Vote_Change.pdf)

## Columns

| Column | What it shows |
|---|---|
| County | New Mexico county |
| Population (Jul 1, 2025) | U.S. Census Bureau Vintage 2025 estimate, shown for size only |
| Dem Reg Share 2026 % | Democratic registered voters ÷ all registered voters, SOS "Statewide by County" report of Oct 30, 2026. This is the sort order |
| Dem Reg 2022 (Oct 31) / Dem Reg 2026 (Oct 30) | Democratic registered voters from the SOS "Statewide by County" registration reports |
| Reg Change # / % | Dem Reg 2026 − Dem Reg 2022, and that change ÷ Dem Reg 2022 × 100 |
| Dem Gov Votes 2022 / 2026\* | Votes for the Democratic governor and lieutenant governor ticket (Lujan Grisham 2022, Haaland 2026\*) |
| Vote Change # / % | Dem Gov Votes 2026\* − 2022, and that change ÷ 2022 votes × 100 |
| Total Ballots† 2022 / 2026\* | Total ballots cast in the county, SOS turnout figures |
| Total Ballot Change # / % | Total Ballots 2026\* − 2022, and that change ÷ 2022 ballots × 100 |

Shading: rows shaded blue are counties where Democratic registration rose (Los Alamos, Dona Ana, Sandoval, Otero). Red vote-change figures mark counties where Democratic governor votes fell (Mora, Guadalupe, Rio Arriba, San Miguel, Harding).

**†Why "total ballots".** New Mexico uses total ballots cast, the same basis as the Nebraska PDF. The SOS publishes ballots cast by county for both years, so New Mexico does not need the Kansas governor-votes workaround.

## Statewide totals row

| Measure | 2022 | 2026\* | Change # | Change % |
|---|---|---|---|---|
| Dem Reg Share 2026 % | | 39.6% | | |
| Democratic registration | 602,433 | 578,628 | -23,805 | -4.0% |
| Democratic governor votes | 370,168 | 416,372\* | +46,204\* | +12.5% |
| Total ballots cast | 714,754 | 731,491\* | +16,737\* | +2.3% |

## Verification

Every cell was computed twice by independent programs (pass A and pass B, which must produce identical strings before the PDF is written), and then checked cell by cell against the raw SOS files: the 2022 and 2026 SOS county-level result exports, the SOS turnout figures, the Oct 31, 2022 and Oct 30, 2026 "Statewide by County" registration reports and the Census population file. The check extracts the text from the PDF and compares each displayed figure with the value recomputed at its displayed rounding: 510 cells, 0 mismatches. Scripts and reports are in the [repo](https://github.com/mbenson8989/New-Mexico-Election-Analysis) (`scripts/kp/kp_pdf_check.py`, `verification/kp_pdf_cell_check.json`).

The earlier New Mexico county table, from the first build, is still available: [New-Mexico-County-Data.pdf](https://raw.githubusercontent.com/mbenson8989/New-Mexico-Election-Analysis/main/New-Mexico-County-Data.pdf).

---
**Related:** [Home](Home) · [Bottom-Up Reverse Math](Reverse-Math) · [Locked New Mexico Formula](Locked-New-Mexico-Formula) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
