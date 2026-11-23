# Graphs

> **\*2026 figures are UNOFFICIAL.** They come from the New Mexico Secretary of State (SOS) results site, which labels the November 3, 2026 general election "Unofficial Results" (last updated 11/12/2026 11:07 AM MT; downloaded Nov 19, 2026, about 5:39 PM CST). The State Canvassing Board has not certified them. 2022 figures are the SOS **Official Results** for the November 8, 2022 general election. Governor and Lieutenant Governor race. Votes are votes for the Democratic ticket, not a count of registered Democrats who voted. Every 2026 figure and everything computed from it is marked \*. These pages measure a pattern; they make no claim about intent, fraud or cause.

All charts use the verified 33-county table. County bar charts run largest to smallest population (Census Vintage 2025).

## 1. County slope chart

![County slope chart, G 2022 to G 2026](https://raw.githubusercontent.com/mbenson8989/New-Mexico-Election-Analysis/main/nm_slope_G2022_to_G2026.png)

*Each line is one county, G 2022 to G 2026\*. G rose in all 33 counties; red lines are the five highest ΔG, blue the five lowest.*

## 2. ΔG by county (population order)

![ΔG by county](https://raw.githubusercontent.com/mbenson8989/New-Mexico-Election-Analysis/main/nm_delta_g_bars.png)

*ΔG = vote-share change − registration-share change. Range +1.53 (Mora) to +16.71 (Luna)\*.*

## 3. Gap G, 2022 vs 2026\*

![Gap G by county 2022 vs 2026](https://raw.githubusercontent.com/mbenson8989/New-Mexico-Election-Analysis/main/nm_gap_2022_vs_2026.png)

*G = Democratic share of ballots − Democratic registration share, each county in both years.*

## 4. Registration-share drop vs vote-share change (change-vs-drop fit)

![Registration-share drop vs vote-share change scatter with fit line](https://raw.githubusercontent.com/mbenson8989/New-Mexico-Election-Analysis/main/nm_scatter_regdrop_vs_sharechange.png)

*Separate model: S change = +9.55 + (-0.795) × drop, R² = 0.227\*. Dot size scales with population.*

## 5. Residual by county (change-vs-drop fit)

![Residual bar chart by county](https://raw.githubusercontent.com/mbenson8989/New-Mexico-Election-Analysis/main/nm_residual_bars.png)

*Actual vote-share change minus the change-vs-drop expectation. Red = above New Mexico's county trend, blue = below.*

## 6. Implied extra votes by county (change-vs-drop fit)

![Implied extra votes by county](https://raw.githubusercontent.com/mbenson8989/New-Mexico-Election-Analysis/main/nm_implied_extra_votes.png)

*Residual × 2026 ballots cast, signed\*.*

## 7. Surplus Equation: surplus S vs D/100, with fit lines

![Surplus S vs D/100 scatter with Surplus Equation fit lines](https://raw.githubusercontent.com/mbenson8989/New-Mexico-Election-Analysis/main/nm_share_scatter_S_vs_D.png)

*Locked Surplus Equation: S = −12.20 × (D/100) + 15.27 (orange, 2026\*, R² = 0.056). Grey dashed: 2022 reference S = −6.67 × (D/100) + 2.92 (R² = 0.017). See [Locked New Mexico Formula](Locked-New-Mexico-Formula#surplus-equation-new-mexico-statewide-constant).*

## 8. Surplus Equation residuals by county, 2026\*

![Surplus Equation residual bars 2026](https://raw.githubusercontent.com/mbenson8989/New-Mexico-Election-Analysis/main/nm_share_residual_bars_2026.png)

*Residual = S − (multiplier × D/100 + offset) with the 2026\* fit; mean absolute residual 6.01 points\*; largest De Baca -14.85\*.*

---
**Related:** [Home](Home) · [Bottom-Up Reverse Math](Reverse-Math) · [Locked New Mexico Formula](Locked-New-Mexico-Formula) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
