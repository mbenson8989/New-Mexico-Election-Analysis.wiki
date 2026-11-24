# Graphs

> **\*2026 figures are UNOFFICIAL.** They come from the New Mexico Secretary of State (SOS) results site ([electionresults.sos.nm.gov](https://electionresults.sos.nm.gov/)), which labels the November 3, 2026 general election "Unofficial Results" (last updated 11/12/2026 11:07 AM MT; downloaded Nov 19, 2026). The State Canvassing Board approves the canvass on the third Tuesday after the election, Nov 24, 2026 (NMSA 1978, § 1-13-15); these pages will be re-run after certification. 2022 figures are SOS official results. Governor and Lieutenant Governor race. Denominator: total ballots cast (SOS turnout), in both years. Registration: all registered voters, SOS "Statewide by County" reports as of Oct 31, 2022 and Oct 30, 2026. These pages measure a pattern; they make no claim about intent, fraud or cause.

All charts use the ballots-cast denominator in both years and list counties largest to smallest population (Census, July 1, 2025) unless the title says otherwise. Images are stored in the [New-Mexico-Election-Analysis repo](https://github.com/mbenson8989/New-Mexico-Election-Analysis).

## 1. County slope chart

![County slope chart, G 2022 to G 2026](https://raw.githubusercontent.com/mbenson8989/New-Mexico-Election-Analysis/main/NM_Slope_G2022_to_G2026_County_Slope_Chart.png)

*Each gray line is one county, from its 2022 surplus G to its 2026\* surplus G. G rose in all 33 counties; it fell in none. Orange: the five ceiling counties, the largest upward shifts (Luna +16.71\*, Lea +16.41\*, Hidalgo +14.62\*, De Baca +13.60\*, Curry +13.50\*). Blue: the 4 floor counties (most Republican baseline); Lea and De Baca are both and are drawn dashed. Each highlighted line is labeled with its ΔG.*

## 2. Forward surplus fit: S against D

![Forward surplus fit, S = m(D/100) + b, 2022 and 2026](https://raw.githubusercontent.com/mbenson8989/New-Mexico-Election-Analysis/main/NM_Forward_Surplus_Fit_S_vs_D.png)

*New Mexico-only least-squares lines. 2022: S = -6.67·(D/100) + 2.92, R² 0.017, residual SD 8.54. 2026\*: S = -12.20·(D/100) + 15.27, R² 0.056, residual SD 7.81. Shaded band: ±1 residual SD. These are the same fits as the [Locked New Mexico Formula](Locked-New-Mexico-Formula) page.*

## 3. ΔG by population

![Delta-G for all 33 counties in population order, floor and ceiling marked](https://raw.githubusercontent.com/mbenson8989/New-Mexico-Election-Analysis/main/NM_DeltaG_Bars_by_Population.png)

*All 33 counties in population order. Ceiling: Luna is the highest ΔG\*. Hatched: Lea and De Baca, both ceiling and floor. Lines: county median +11.52, floor constant +13.18 and ceiling constant +8.05 (three largest counties).*

![Delta-G by county with names, trend against log population](https://raw.githubusercontent.com/mbenson8989/New-Mexico-Election-Analysis/main/NM_DeltaG_by_Population_Scatter_Names.png)

*ΔG\* by county with the trend against log population (-0.25 points per tenfold population, r = -0.05). Red: Luna, the ceiling. Orange: the five lowest ΔG (Mora, Sandoval, Los Alamos, San Miguel, Santa Fe).*

## 4. Stacked share bars with registration loss

![Democratic vote share with gain stacked, registered-Democrat loss below, by population](https://raw.githubusercontent.com/mbenson8989/New-Mexico-Election-Analysis/main/NM_Stacked_Share_Reg_Loss_by_Population.png)

*Blue: 2022 Democratic share of ballots cast. Amber stacked on top: the 2022 to 2026\* gain. Dotted outline: where the share fell. Navy below zero (right axis, head count): the drop in registered Democrats. Democratic share rose in 30 counties; registered Democrats fell in 29.*

![The same bars sorted by 2022 Democratic share](https://raw.githubusercontent.com/mbenson8989/New-Mexico-Election-Analysis/main/NM_Stacked_Share_Reg_Loss_by_2022_Dem_Share.png)

*The same bars sorted by 2022 Democratic share, highest to lowest. Floor: Lea (lowest 2022 share). Ceiling: Luna (highest ΔG).*

## Earlier New Mexico charts

Charts from the first New Mexico build, kept for reference. They use the same verified 33-county table and the same ballots-cast denominator.

- [G by county, 2022 vs 2026\*](https://raw.githubusercontent.com/mbenson8989/New-Mexico-Election-Analysis/main/nm_gap_2022_vs_2026.png)
- [ΔG by county](https://raw.githubusercontent.com/mbenson8989/New-Mexico-Election-Analysis/main/nm_delta_g_bars.png)
- [Slope chart, first version](https://raw.githubusercontent.com/mbenson8989/New-Mexico-Election-Analysis/main/nm_slope_G2022_to_G2026.png)
- [Registration-share drop against vote-share change](https://raw.githubusercontent.com/mbenson8989/New-Mexico-Election-Analysis/main/nm_scatter_regdrop_vs_sharechange.png), with its [residual bars](https://raw.githubusercontent.com/mbenson8989/New-Mexico-Election-Analysis/main/nm_residual_bars.png) and [implied extra votes](https://raw.githubusercontent.com/mbenson8989/New-Mexico-Election-Analysis/main/nm_implied_extra_votes.png) (a separate change-against-drop model, not the expected-loss layer on [Reverse Math](Reverse-Math))
- [Surplus S against D/100 with the Locked fit lines](https://raw.githubusercontent.com/mbenson8989/New-Mexico-Election-Analysis/main/nm_share_scatter_S_vs_D.png) and [the 2026\* fit residuals by county](https://raw.githubusercontent.com/mbenson8989/New-Mexico-Election-Analysis/main/nm_share_residual_bars_2026.png)

---
**Related:** [Home](Home) · [Bottom-Up Reverse Math](Reverse-Math) · [Locked New Mexico Formula](Locked-New-Mexico-Formula) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
