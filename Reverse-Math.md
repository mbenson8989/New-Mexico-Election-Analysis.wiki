# Bottom-Up Reverse Math

> **\*2026 figures are UNOFFICIAL.** They come from the New Mexico Secretary of State (SOS) results site ([electionresults.sos.nm.gov](https://electionresults.sos.nm.gov/)), which labels the November 3, 2026 general election "Unofficial Results" (last updated 11/12/2026 11:07 AM MT; downloaded Nov 19, 2026). The State Canvassing Board approves the canvass on the third Tuesday after the election, Nov 24, 2026 (NMSA 1978, § 1-13-15); these pages will be re-run after certification. 2022 figures are SOS official results. Governor and Lieutenant Governor race. Denominator: total ballots cast (SOS turnout), in both years. Registration: all registered voters, SOS "Statewide by County" reports as of Oct 31, 2022 and Oct 30, 2026. These pages measure a pattern; they make no claim about intent, fraud or cause.

The same arithmetic at three levels, from one county up to the whole state, then the New Mexico-only constants fitted across all 33 counties. Denominator: total ballots cast, both years. The method comes from the [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) in Nebraska.

## Step 1: Luna County (the ceiling county)

| Step | Value |
|---|---|
| Democratic share of ballots cast | 41.31% (2022: 2,445 of 5,919) → 51.24%\* (2026: 3,081 of 6,013\*): **+9.93 points\*** |
| Democratic registration share | 40.09% (5,246 of 13,085) → 33.31% (4,957 of 14,882): **-6.78 points** |
| G 2022 = vote share − registration share | 41.31 − 40.09 = **+1.22** |
| G 2026\* | 51.24 − 33.31 = **+17.93\*** |
| ΔG = G 2026 − G 2022 | **+16.71 points\***, the largest in New Mexico |
| Registered Democrats | 5,246 → 4,957 (-289): Luna lost registered Democrats while its Democratic governor vote rose 2,445 → 3,081\* |

## Step 2: the six largest counties

Largest to smallest population.

| County | Population | Dem reg 2022 → 2026 | Dem gov votes 2022 → 2026\* | Total ballots 2022 → 2026\* | G 2022 | G 2026\* | ΔG\* |
|---|---|---|---|---|---|---|---|
| Bernalillo | 667,601 | 210,177 → 199,589 | 141,177 → 156,332 | 246,135 → 251,869 | +10.56 | +18.61 | +8.05 |
| Dona Ana | 229,091 | 59,453 → 60,129 | 32,147 → 42,648 | 57,982 → 67,206 | +10.84 | +23.81 | +12.97 |
| Sandoval | 159,565 | 45,285 → 45,900 | 30,789 → 33,558 | 61,368 → 65,469 | +8.23 | +13.06 | +4.84 |
| Santa Fe | 156,907 | 69,745 → 68,947 | 52,447 → 54,478 | 69,813 → 71,050 | +12.02 | +18.62 | +6.60 |
| San Juan | 120,340 | 21,540 → 21,099 | 12,849 → 15,071 | 40,158 → 38,928 | +4.40 | +14.48 | +10.07 |
| Valencia | 82,013 | 18,290 → 17,387 | 10,108 → 12,220 | 25,538 → 26,311 | +0.49 | +13.53 | +13.04 |

None of the six is among the five ceiling counties. None of the six had ΔG fall. The six largest counties' median ΔG (+9.06\*) is below the state median (+11.52\*): in New Mexico the larger counties moved less, not more, which is the opposite of Kansas (see the size slope below).

## Step 3: all 33 counties

| Group | Counties | Dem vote share | Dem registration share | Vote-share change\* | Reg-share change | Pooled ΔG\* | County median ΔG\* (range) |
|---|---|---|---|---|---|---|---|
| Six largest counties | 6 | 55.79% → 60.35%\* | 45.85% → 41.73% | +4.55 | -4.12 | +8.67 | +9.06 (+4.84 to +13.04) |
| Other counties | 27 | 42.41% → 48.45%\* | 40.79% → 34.99% | +6.04 | -5.80 | +11.85 | +12.11 (+1.53 to +16.71) |
| All New Mexico counties | 33 | 51.79% → 56.92%\* | 44.23% → 39.55% | +5.13 | -4.68 | +9.81 | +11.52 (+1.53 to +16.71) |

- ΔG rose in 33 of 33 counties and fell in 0. County-level SD of ΔG: 3.43 points.
- **Size slope:** ΔG = 11.81 − 0.25 × log10(population). That is -0.25 points per tenfold population (r = -0.05, R² = 0.002, p = 0.80). County size explains essentially none of the spread in New Mexico.

## New Mexico-only constants (forward surplus fit)

New Mexico's own constants are fitted from New Mexico data only; no other state's constant is reused. For each county, S = G (Democratic share of ballots cast − Democratic registration share, in points) and D = Democratic registration share (%). Ordinary least squares across the 33 counties fits **S = m × (D/100) + b**. These are the same 2022 and 2026\* values shown on the [Locked New Mexico Formula](Locked-New-Mexico-Formula) page.

| Fit | n | m (multiplier) | b (offset, pts) | R² | Residual SD (pts) | Counties within ±2 / ±5 pts of the line |
|---|---|---|---|---|---|---|
| 2022 (official) | 33 | -6.67 (95% CI -25.29 to 11.96) | 2.92 (-5.45 to 11.29) | 0.017 | 8.54 | 8 / 16 |
| 2026\* (unofficial) | 33 | -12.20 (95% CI -30.59 to 6.18) | 15.27 (8.07 to 22.46) | 0.056 | 7.81 | 8 / 16 |
| Pooled, both years | 66 | -14.99 (95% CI -29.70 to -0.29) | 11.34 (5.14 to 17.54) | 0.061 | 9.54 | 9 / 26 |

**How to read it.** A county with D = 40% registered Democrats is expected to have S = m × 0.40 + b: in 2022 about 0.25 points, in 2026\* about 10.38 points. In both years the slope is slightly negative and not distinguishable from zero: the Democratic candidate's lead over registration did not grow with the share of registered Democrats.

**Tightness.** The residual SD (the typical distance of a county from the fitted line) went from 8.54 points in 2022 to 7.81 in 2026\*, and R² from 0.017 to 0.056. Testing both years in one model, the 2026 slope differs by -5.54 (p = 0.67, not significant), and the 2026 offset is higher by 12.35 points (p = 0.03). In New Mexico the whole line moved up in 2026\*; it did not get steeper.

### Compared with other states

Same fit, as published on the Kansas wiki for Nebraska, Iowa and South Dakota (each from its own county files), on the ballots-cast basis that New Mexico uses. Shown as m / b. Kansas is not in this table: it divides by governor votes, not ballots. None of New Mexico's neighbors has a comparable fit on these wikis: Texas, the only one with a wiki, has no party registration.

| State | 2022, ballots | 2026\*, ballots |
|---|---|---|
| Nebraska (93) | -13.08 / 3.02 | 27.25 / 3.19 |
| Iowa (99) | 21.26 / -0.95 | 33.49 / 16.14 |
| South Dakota (66) | -6.75 / 4.61 | 3.70 / 6.88 |
| **New Mexico (33)** | **-6.67 / 2.92** | **-12.20 / 15.27** |

**New Mexico's 2022 line sits inside the band of the other three states; its 2026\* multiplier does not.** On the ballots-cast basis the 2026\* band for m is 3.70 to 33.49, and New Mexico's m (-12.20) is 15.91 below it (1.76 New Mexico standard errors). New Mexico's 95% confidence interval for m does overlap the band, because the New Mexico slope is so loosely determined (R² 0.056). The offset b is inside the band in both years (2022: 2.92 vs -0.95 to 4.61; 2026\*: 15.27 vs 3.19 to 16.14). Registration definitions differ by state and several states' 2026 figures are also unofficial, so the comparison is descriptive.

## Not computed here

The [Locked New Mexico Formula](Locked-New-Mexico-Formula) is the surplus form only; it has no expected-loss step and no backward-solved votes. That page is left exactly as it was. The expected-loss step is added below as a separate, labelled layer.

## What the arithmetic cannot tell you

- **The field changed.** In 2022, 17,387 governor votes went to candidates other than the two major tickets; in 2026\*, 0. With ballots cast as the denominator, a county where those voters went Democratic in 2026 shows a larger ΔG for that reason alone.
- **Registered Democrats are not the only people who vote for Democrats.** Registration fell for Democrats (-23,805) while total registration rose (+100,965), so the registration share drops even where the same people vote the same way.
- **2026 is unofficial.** These totals come from the SOS "Unofficial Results" site. They will be re-run after the state canvass.

## All 33 counties

Largest to smallest population. G = 100 × Dem governor votes ÷ total ballots cast − 100 × Dem registered ÷ total registered.

**Part A: 2022 (official).** Votes, ballots, registration and G.

| County | Population | Dem gov votes 2022 | Total ballots 2022 | Dem reg 2022 | Total reg 2022 | G 2022 |
|---|---|---|---|---|---|---|
| Bernalillo | 667,601 | 141,177 | 246,135 | 210,177 | 449,144 | +10.56 |
| Dona Ana | 229,091 | 32,147 | 57,982 | 59,453 | 133,292 | +10.84 |
| Sandoval | 159,565 | 30,789 | 61,368 | 45,285 | 107,965 | +8.23 |
| Santa Fe | 156,907 | 52,447 | 69,813 | 69,745 | 110,521 | +12.02 |
| San Juan | 120,340 | 12,849 | 40,158 | 21,540 | 78,068 | +4.40 |
| Valencia | 82,013 | 10,108 | 25,538 | 18,290 | 46,794 | +0.49 |
| Lea | 74,749 | 2,104 | 14,037 | 7,706 | 36,937 | -5.87 |
| Otero | 70,368 | 5,852 | 17,689 | 10,007 | 37,606 | +6.47 |
| McKinley | 68,119 | 12,910 | 19,556 | 26,807 | 45,636 | +7.27 |
| Chaves | 63,364 | 4,063 | 16,379 | 9,209 | 35,273 | -1.30 |
| Eddy | 62,509 | 3,376 | 16,761 | 8,752 | 34,142 | -5.49 |
| Curry | 46,655 | 2,516 | 10,274 | 6,284 | 25,080 | -0.57 |
| Rio Arriba | 39,832 | 8,037 | 13,022 | 17,896 | 25,581 | -8.24 |
| Taos | 34,564 | 10,188 | 13,391 | 17,319 | 25,427 | +7.97 |
| Grant | 27,252 | 6,185 | 11,752 | 10,649 | 20,740 | +1.28 |
| Cibola | 26,807 | 3,418 | 6,889 | 8,015 | 14,937 | -4.04 |
| San Miguel | 26,260 | 6,531 | 9,502 | 12,880 | 19,109 | +1.33 |
| Luna | 25,407 | 2,445 | 5,919 | 5,246 | 13,085 | +1.22 |
| Lincoln | 19,844 | 2,334 | 8,385 | 3,201 | 14,640 | +5.97 |
| Los Alamos | 19,407 | 6,192 | 10,184 | 6,422 | 15,435 | +19.19 |
| Roosevelt | 18,615 | 1,087 | 4,670 | 2,477 | 10,850 | +0.45 |
| Torrance | 16,100 | 1,588 | 5,570 | 2,979 | 10,303 | -0.40 |
| Socorro | 15,838 | 2,950 | 6,189 | 5,370 | 11,303 | +0.16 |
| Colfax | 12,184 | 2,053 | 4,928 | 3,772 | 8,728 | -1.56 |
| Sierra | 11,395 | 1,780 | 4,952 | 2,497 | 8,260 | +5.72 |
| Quay | 8,454 | 803 | 3,046 | 1,927 | 5,875 | -6.44 |
| Guadalupe | 4,343 | 915 | 1,759 | 2,359 | 3,265 | -20.23 |
| Mora | 4,051 | 1,584 | 2,495 | 2,724 | 3,771 | -8.75 |
| Hidalgo | 3,929 | 645 | 1,669 | 1,404 | 2,644 | -14.46 |
| Union | 3,844 | 328 | 1,516 | 733 | 2,527 | -7.37 |
| Catron | 3,827 | 471 | 2,027 | 593 | 3,125 | +4.26 |
| De Baca | 1,647 | 167 | 776 | 507 | 1,334 | -16.49 |
| Harding | 617 | 129 | 423 | 208 | 631 | -2.47 |

**Part B: 2026\* (unofficial) and the change.** Votes, ballots, registration, G and ΔG = G 2026 − G 2022 (Part A). Same 33 counties, same order.

| County | Population | Dem gov votes 2026\* | Total ballots 2026\* | Dem reg 2026 | Total reg 2026 | G 2026\* | ΔG\* |
|---|---|---|---|---|---|---|---|
| Bernalillo | 667,601 | 156,332 | 251,869 | 199,589 | 459,244 | +18.61 | +8.05 |
| Dona Ana | 229,091 | 42,648 | 67,206 | 60,129 | 151,644 | +23.81 | +12.97 |
| Sandoval | 159,565 | 33,558 | 65,469 | 45,900 | 120,179 | +13.06 | +4.84 |
| Santa Fe | 156,907 | 54,478 | 71,050 | 68,947 | 118,765 | +18.62 | +6.60 |
| San Juan | 120,340 | 15,071 | 38,928 | 21,099 | 87,059 | +14.48 | +10.07 |
| Valencia | 82,013 | 12,220 | 26,311 | 17,387 | 52,824 | +13.53 | +13.04 |
| Lea | 74,749 | 3,735 | 13,454 | 7,039 | 40,873 | +10.54 | +16.41 |
| Otero | 70,368 | 7,731 | 18,158 | 10,241 | 43,555 | +19.06 | +12.59 |
| McKinley | 68,119 | 14,505 | 20,258 | 25,364 | 48,031 | +18.79 | +11.52 |
| Chaves | 63,364 | 5,249 | 15,564 | 8,538 | 38,874 | +11.76 | +13.06 |
| Eddy | 62,509 | 4,466 | 16,246 | 7,839 | 38,758 | +7.26 | +12.76 |
| Curry | 46,655 | 3,598 | 10,470 | 5,885 | 27,456 | +12.93 | +13.50 |
| Rio Arriba | 39,832 | 7,795 | 12,801 | 16,547 | 27,446 | +0.60 | +8.84 |
| Taos | 34,564 | 10,495 | 13,556 | 16,596 | 27,155 | +16.30 | +8.34 |
| Grant | 27,252 | 6,739 | 11,643 | 9,816 | 22,105 | +13.47 | +12.19 |
| Cibola | 26,807 | 3,750 | 7,333 | 7,921 | 17,059 | +4.71 | +8.75 |
| San Miguel | 26,260 | 6,046 | 9,112 | 10,961 | 18,450 | +6.94 | +5.61 |
| Luna | 25,407 | 3,081 | 6,013 | 4,957 | 14,882 | +17.93 | +16.71 |
| Lincoln | 19,844 | 2,555 | 7,695 | 2,846 | 15,088 | +14.34 | +8.37 |
| Los Alamos | 19,407 | 6,391 | 9,962 | 6,615 | 16,642 | +24.40 | +5.21 |
| Roosevelt | 18,615 | 1,591 | 4,815 | 2,367 | 11,993 | +13.31 | +12.86 |
| Torrance | 16,100 | 1,906 | 5,516 | 2,765 | 11,664 | +10.85 | +11.25 |
| Socorro | 15,838 | 3,206 | 5,938 | 4,746 | 11,503 | +12.73 | +12.58 |
| Colfax | 12,184 | 2,175 | 4,809 | 3,115 | 8,752 | +9.64 | +11.19 |
| Sierra | 11,395 | 2,105 | 4,799 | 2,309 | 8,869 | +17.83 | +12.11 |
| Quay | 8,454 | 914 | 2,820 | 1,591 | 6,152 | +6.55 | +12.99 |
| Guadalupe | 4,343 | 864 | 1,534 | 1,957 | 3,098 | -6.85 | +13.39 |
| Mora | 4,051 | 1,307 | 2,255 | 2,563 | 3,932 | -7.22 | +1.53 |
| Hidalgo | 3,929 | 662 | 1,500 | 1,348 | 3,066 | +0.17 | +14.62 |
| Union | 3,844 | 343 | 1,287 | 620 | 2,556 | +2.39 | +9.77 |
| Catron | 3,827 | 550 | 1,977 | 528 | 3,384 | +12.22 | +7.96 |
| De Baca | 1,647 | 183 | 757 | 368 | 1,360 | -2.88 | +13.60 |
| Harding | 617 | 123 | 386 | 135 | 575 | +8.39 | +10.85 |

## Expected-Loss Residual and Backward-Solved Offset Votes (NE/IA/SD method)

> **Separate layer, added Nov 24, 2026, in the same form as the Kansas wiki.** This section applies the reverse-factoring step used on the Nebraska, Iowa and South Dakota wikis. It is a separate layer. **Everything above this section is unchanged**, including G, ΔG, the New Mexico-only forward fit and the 33-county table, and the Locked New Mexico Formula page is untouched. \*2026 figures are UNOFFICIAL (SOS "Unofficial Results", last updated 11/12/2026 11:07 AM MT; state canvass Nov 24, 2026).

### The formulas, exactly as the other states define them

- **Nebraska** (`nebraska-elections/statewide/scripts/analyze.py`): `regdrop = RD_2022 − RD_2026`; `resid = dG − regdrop` ("= change in D share of ballots"); `unexpl_votes = resid / 100 × ballots_2026`.
- **Iowa** (`iowa-wiki/repo/scripts/resolve.py`): `reg_share_loss = R22 − R26`; `residual = dG − reg_share_loss`; `residual_votes = D26 − S22 / 100 × ballots26`. The statewide offset need is "switched votes = s × N; added votes = s × N ÷ (1 − p + s)", where s is the registration-share decline (plus any cushion), N is 2026 ballots and p is the 2026 Democratic share.
- **South Dakota** (`south-dakota-elections/github_wiki_build_sd.py`): "Residual = ΔG − registration-share drop, where registration-share drop = Dem reg share 2022 − Dem reg share 2026"; "Implied extra (offset) votes = residual × 2026 ballots cast ÷ 100".

All three are the same arithmetic. Applied to New Mexico:

- **Expected loss** (points) = Dem registration share 2022 − Dem registration share 2026
- **Residual** (points) = ΔG − expected loss = Dem share of ballots cast 2026 − Dem share of ballots cast 2022
- **Backward-solved offset votes** = residual ÷ 100 × 2026 ballots cast = 2026 Dem votes − (2022 Dem share × 2026 ballots cast)

### Where New Mexico differs

1. **Denominator.** New Mexico uses ballots cast, exactly as the Nebraska script, Iowa and South Dakota do (Kansas had to use governor votes). N in every formula here is the 2026 ballots cast, 731,491\* statewide.
2. **Candidate field.** 17,387 governor votes in 2022 went to candidates other than the two major tickets; 0 in 2026\*. The residual includes wherever those voters went.
3. **Registration snapshot.** Registration is the SOS "Statewide by County" report as of Oct 30, 2026, four days before the election, and Oct 31, 2022, eight days before.
4. **Non-loss counties.** South Dakota and Iowa run the residual step only for counties that lost registered Democrats. New Mexico has 4 non-loss counties (Dona Ana, Sandoval, Otero, Los Alamos). They are marked † below and shown for completeness, and statewide totals are given with and without them.
5. **Sign.** In New Mexico the residual is positive in 30 of 33 counties and negative in 3 (Rio Arriba, San Miguel, Mora). Negative values are reported as computed, not set to zero.

### New Mexico-only constants for this layer

Computed from New Mexico data only; no other state's constant is used.

- **Statewide pooled:** expected loss +4.68 points (registration share 44.23% → 39.55%), ΔG +9.81\*, residual +5.13\*.
- **County residual:** median +5.37\*, mean +4.97\*, SD 3.86. Positive in 30 counties, negative in 3.
- **Registration constant** (South Dakota's check, fitted on New Mexico): ΔG = 9.55 + 0.21 × expected loss across 33 counties (slope SE 0.26, R² 0.019). In New Mexico the registration-share decline explains almost none of the county-to-county spread in ΔG; South Dakota's own fit had a slope near 1.

### Statewide backward solve

| Measure | Votes\* |
|---|---|
| Statewide, pooled: residual +5.13 pts × 731,491 2026 ballots ÷ 100 | +37,536 |
| Sum of the 33 county figures (net) | +35,709 |
| … the 29 counties that lost registered Democrats | +27,553 |
| … the 4 non-loss counties † | +8,156 |
| Raw rise in Democratic governor votes | +46,204 = 37,536 share gain + 8,668 from more ballots at the 2022 share |
| Offset need for the 4.68-point registration-share decline: switched / added votes | 34,231 / 71,675 |
| Same, with a 1-point cushion | 41,546 / 85,207 |
| Same, with a 2-point cushion | 48,861 / 98,196 |
| Comparison, Nebraska wiki "gap in votes" (2026 Dem votes − 2022 Dem votes × registration ratio), county sum | +59,784 |
| Comparison, Nebraska wiki "residual votes" (ballots × ΔG ÷ 100), county sum | +67,900 |

The pooled figure and the county sum differ because pooling also counts where the ballots were cast: the 11 counties above the 2022 statewide Democratic share cast 63.74% of ballots in 2022 and 64.42%\* in 2026. The offset need uses Iowa's formula with s = the statewide registration-share decline and p = the 2026 Democratic share (56.92%\*).

### Worked example: Bernalillo

Registration share 46.80% → 43.46%: expected loss 3.33 points. ΔG +8.05\*. Residual 8.05 − 3.33 = **+4.71\*** (Democratic share of ballots cast 57.36% → 62.07%\*; computed from unrounded shares). Backward-solved offset votes +4.71 × 251,869 ÷ 100 = **+11,866\***, the same as 156,332 − 57.36% × 251,869.

### Top and bottom counties

Five highest residuals (population order):

| County | Population | Dem reg share 2022 → 2026 | Expected loss (pts) | ΔG\* | Residual\* (pts) | Total ballots 2026\* | Backward-solved offset votes\* |
|---|---|---|---|---|---|---|---|
| Lea | 74,749 | 20.86% → 17.22% | +3.64 | +16.41 | +12.77 | 13,454 | +1,718 |
| Otero † | 70,368 | 26.61% → 23.51% | +3.10 | +12.59 | +9.49 | 18,158 | +1,724 |
| Curry | 46,655 | 25.06% → 21.43% | +3.62 | +13.50 | +9.88 | 10,470 | +1,034 |
| Luna | 25,407 | 40.09% → 33.31% | +6.78 | +16.71 | +9.93 | 6,013 | +597 |
| Roosevelt | 18,615 | 22.83% → 19.74% | +3.09 | +12.86 | +9.77 | 4,815 | +470 |

Five lowest residuals (population order):

| County | Population | Dem reg share 2022 → 2026 | Expected loss (pts) | ΔG\* | Residual\* (pts) | Total ballots 2026\* | Backward-solved offset votes\* |
|---|---|---|---|---|---|---|---|
| Sandoval † | 159,565 | 41.94% → 38.19% | +3.75 | +4.84 | +1.09 | 65,469 | +711 |
| Rio Arriba | 39,832 | 69.96% → 60.29% | +9.67 | +8.84 | -0.82 | 12,801 | -106 |
| Taos | 34,564 | 68.11% → 61.12% | +7.00 | +8.34 | +1.34 | 13,556 | +181 |
| San Miguel | 26,260 | 67.40% → 59.41% | +7.99 | +5.61 | -2.38 | 9,112 | -217 |
| Mora | 4,051 | 72.24% → 65.18% | +7.05 | +1.53 | -5.53 | 2,255 | -125 |

By backward-solved votes, the largest positive figures are Bernalillo +11,866\*, Dona Ana † +5,387\*, San Juan +2,616\*, Valencia +1,806\*, Otero † +1,724\*. The lowest are San Miguel -217\*, Mora -125\*, Rio Arriba -106\* (the only 3 negative figures), followed by Harding +5\*, De Baca +20\*. Large counties dominate the vote figures because the residual is multiplied by each county's ballots.

![Residual after the expected loss, by population](https://raw.githubusercontent.com/mbenson8989/New-Mexico-Election-Analysis/main/NM_Expected_Loss_Residual_Bars_by_Population.png)

*Residual (ΔG minus expected loss) for all 33 counties, largest to smallest population. Orange: ceiling counties. Blue: floor counties. Hatched: non-loss counties.*

> **Hypothesis label.** Turning the residual into "backward-solved offset votes" and calling them injected, switched or offset votes is Morissa Benson's hypothesis, which the arithmetic cannot test. The same number reflects candidate choice, the change in the candidate field, crossover voting, turnout changes and any other cause. Candidate votes are not turnout, and registered Democrats are not the only people who vote for Democrats.

### All 33 counties, expected-loss layer

Largest to smallest population. † = non-loss county (registered Democrats did not fall). "Gap in votes" is the Nebraska wiki's comparison line: 2026 Dem votes − 2022 Dem votes × (Dem reg 2026 ÷ Dem reg 2022).

**Part A: registration and the expected loss.** Same 33 counties, same order.

| County | Population | Dem reg 2022 → 2026 | Dem reg share 2022 → 2026 | Expected loss (pts) |
|---|---|---|---|---|
| Bernalillo | 667,601 | 210,177 → 199,589 | 46.80% → 43.46% | +3.33 |
| Dona Ana † | 229,091 | 59,453 → 60,129 | 44.60% → 39.65% | +4.95 |
| Sandoval † | 159,565 | 45,285 → 45,900 | 41.94% → 38.19% | +3.75 |
| Santa Fe | 156,907 | 69,745 → 68,947 | 63.11% → 58.05% | +5.05 |
| San Juan | 120,340 | 21,540 → 21,099 | 27.59% → 24.24% | +3.36 |
| Valencia | 82,013 | 18,290 → 17,387 | 39.09% → 32.91% | +6.17 |
| Lea | 74,749 | 7,706 → 7,039 | 20.86% → 17.22% | +3.64 |
| Otero † | 70,368 | 10,007 → 10,241 | 26.61% → 23.51% | +3.10 |
| McKinley | 68,119 | 26,807 → 25,364 | 58.74% → 52.81% | +5.93 |
| Chaves | 63,364 | 9,209 → 8,538 | 26.11% → 21.96% | +4.14 |
| Eddy | 62,509 | 8,752 → 7,839 | 25.63% → 20.23% | +5.41 |
| Curry | 46,655 | 6,284 → 5,885 | 25.06% → 21.43% | +3.62 |
| Rio Arriba | 39,832 | 17,896 → 16,547 | 69.96% → 60.29% | +9.67 |
| Taos | 34,564 | 17,319 → 16,596 | 68.11% → 61.12% | +7.00 |
| Grant | 27,252 | 10,649 → 9,816 | 51.35% → 44.41% | +6.94 |
| Cibola | 26,807 | 8,015 → 7,921 | 53.66% → 46.43% | +7.23 |
| San Miguel | 26,260 | 12,880 → 10,961 | 67.40% → 59.41% | +7.99 |
| Luna | 25,407 | 5,246 → 4,957 | 40.09% → 33.31% | +6.78 |
| Lincoln | 19,844 | 3,201 → 2,846 | 21.86% → 18.86% | +3.00 |
| Los Alamos † | 19,407 | 6,422 → 6,615 | 41.61% → 39.75% | +1.86 |
| Roosevelt | 18,615 | 2,477 → 2,367 | 22.83% → 19.74% | +3.09 |
| Torrance | 16,100 | 2,979 → 2,765 | 28.91% → 23.71% | +5.21 |
| Socorro | 15,838 | 5,370 → 4,746 | 47.51% → 41.26% | +6.25 |
| Colfax | 12,184 | 3,772 → 3,115 | 43.22% → 35.59% | +7.63 |
| Sierra | 11,395 | 2,497 → 2,309 | 30.23% → 26.03% | +4.20 |
| Quay | 8,454 | 1,927 → 1,591 | 32.80% → 25.86% | +6.94 |
| Guadalupe | 4,343 | 2,359 → 1,957 | 72.25% → 63.17% | +9.08 |
| Mora | 4,051 | 2,724 → 2,563 | 72.24% → 65.18% | +7.05 |
| Hidalgo | 3,929 | 1,404 → 1,348 | 53.10% → 43.97% | +9.14 |
| Union | 3,844 | 733 → 620 | 29.01% → 24.26% | +4.75 |
| Catron | 3,827 | 593 → 528 | 18.98% → 15.60% | +3.37 |
| De Baca | 1,647 | 507 → 368 | 38.01% → 27.06% | +10.95 |
| Harding | 617 | 208 → 135 | 32.96% → 23.48% | +9.49 |

**Part B: residual and backward-solved votes.** Residual = ΔG − expected loss (Part A). Same 33 counties, same order.

| County | Population | ΔG\* | Residual\* (pts) | Total ballots 2026\* | Backward-solved offset votes\* | Gap in votes\* (NE comparison) |
|---|---|---|---|---|---|---|
| Bernalillo | 667,601 | +8.05 | +4.71 | 251,869 | +11,866 | +22,267 |
| Dona Ana † | 229,091 | +12.97 | +8.02 | 67,206 | +5,387 | +10,135 |
| Sandoval † | 159,565 | +4.84 | +1.09 | 65,469 | +711 | +2,351 |
| Santa Fe | 156,907 | +6.60 | +1.55 | 71,050 | +1,102 | +2,631 |
| San Juan | 120,340 | +10.07 | +6.72 | 38,928 | +2,616 | +2,485 |
| Valencia | 82,013 | +13.04 | +6.86 | 26,311 | +1,806 | +2,611 |
| Lea | 74,749 | +16.41 | +12.77 | 13,454 | +1,718 | +1,813 |
| Otero † | 70,368 | +12.59 | +9.49 | 18,158 | +1,724 | +1,742 |
| McKinley | 68,119 | +11.52 | +5.59 | 20,258 | +1,132 | +2,290 |
| Chaves | 63,364 | +13.06 | +8.92 | 15,564 | +1,388 | +1,482 |
| Eddy | 62,509 | +12.76 | +7.35 | 16,246 | +1,194 | +1,442 |
| Curry | 46,655 | +13.50 | +9.88 | 10,470 | +1,034 | +1,242 |
| Rio Arriba | 39,832 | +8.84 | -0.82 | 12,801 | -106 | +364 |
| Taos | 34,564 | +8.34 | +1.34 | 13,556 | +181 | +732 |
| Grant | 27,252 | +12.19 | +5.25 | 11,643 | +611 | +1,038 |
| Cibola | 26,807 | +8.75 | +1.52 | 7,333 | +112 | +372 |
| San Miguel | 26,260 | +5.61 | -2.38 | 9,112 | -217 | +488 |
| Luna | 25,407 | +16.71 | +9.93 | 6,013 | +597 | +771 |
| Lincoln | 19,844 | +8.37 | +5.37 | 7,695 | +413 | +480 |
| Los Alamos † | 19,407 | +5.21 | +3.35 | 9,962 | +334 | +13 |
| Roosevelt | 18,615 | +12.86 | +9.77 | 4,815 | +470 | +552 |
| Torrance | 16,100 | +11.25 | +6.04 | 5,516 | +333 | +432 |
| Socorro | 15,838 | +12.58 | +6.33 | 5,938 | +376 | +599 |
| Colfax | 12,184 | +11.19 | +3.57 | 4,809 | +172 | +480 |
| Sierra | 11,395 | +12.11 | +7.92 | 4,799 | +380 | +459 |
| Quay | 8,454 | +12.99 | +6.05 | 2,820 | +171 | +251 |
| Guadalupe | 4,343 | +13.39 | +4.31 | 1,534 | +66 | +105 |
| Mora | 4,051 | +1.53 | -5.53 | 2,255 | -125 | -183 |
| Hidalgo | 3,929 | +14.62 | +5.49 | 1,500 | +82 | +43 |
| Union | 3,844 | +9.77 | +5.02 | 1,287 | +65 | +66 |
| Catron | 3,827 | +7.96 | +4.58 | 1,977 | +91 | +131 |
| De Baca | 1,647 | +13.60 | +2.65 | 757 | +20 | +62 |
| Harding | 617 | +10.85 | +1.37 | 386 | +5 | +39 |

---
**Related:** [Home](Home) · [Locked New Mexico Formula](Locked-New-Mexico-Formula) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
