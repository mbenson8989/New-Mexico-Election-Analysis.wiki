# Locked New Mexico Formula

> **\*2026 figures are UNOFFICIAL.** They come from the New Mexico Secretary of State (SOS) results site, which labels the November 3, 2026 general election "Unofficial Results" (last updated 11/12/2026 11:07 AM MT; downloaded Nov 19, 2026, about 5:39 PM CST). The State Canvassing Board has not certified them. 2022 figures are the SOS **Official Results** for the November 8, 2022 general election. Governor and Lieutenant Governor race. Votes are votes for the Democratic ticket, not a count of registered Democrats who voted. Every 2026 figure and everything computed from it is marked \*. These pages measure a pattern; they make no claim about intent, fraud or cause.

## The equation

The locked equation is the surplus form, the same form Morissa set for every state:

- **Democratic vote share** = Democratic governor votes ÷ ballots cast (SOS turnout) × 100 (column "S" in the county tables on the other pages)
- **D** (Democratic registration share) = Democratic registered voters ÷ total registered voters (SOS pre-election "Statewide by County" report) × 100 (column "R" on the other pages)
- **S** (surplus) = Democratic vote share − D, in percentage points (column "G" on the other pages)
- **Fitted surplus** = multiplier × (D/100) + offset, fitted across New Mexico's 33 counties; **residual** = S − fitted surplus

Each year is fitted on its own, with every county weighted equally. New Mexico divides by total ballots cast in both years.

## New Mexico's equation in final form

### Surplus Equation (New Mexico statewide constant)

**Surplus Equation: S = −12.20 × (D/100) + 15.27**\*

$$\boxed{S = -12.20 \times \frac{D}{100} + 15.27}$$

Where:
- S = Surplus, expressed in percentage points (the county's Democratic share of ballots cast minus its Democratic registration share)
- D = Democratic registration share, as a percent of total registration (0–100 scale), not a headcount of registered Democrats
- −12.20 = Multiplier coefficient
- 15.27 = Constant offset, in percentage points

Fitted by least squares across all 33 New Mexico counties on the 2026\* unofficial results and the Oct 30, 2026 registration report. The 2022 reference fit uses the same surplus form, the 2022 official results and the Oct 31, 2022 report.

| Fit (surplus form) | 2026\* (unofficial, locked) | 2022 (official, reference) |
|---|---|---|
| Equation | S = −12.20 × (D/100) + 15.27\* | S = −6.67 × (D/100) + 2.92 |
| Multiplier coefficient | **-12.20**\* | -6.67 |
| Constant offset (points) | **+15.27**\* | +2.92 |
| R² | **0.056**\* | 0.017 |
| Mean absolute residual (points) | **6.01**\* | 6.47 |
| Largest absolute residual | De Baca -14.85\* | Los Alamos +19.05 |

Each state fits its own multiplier and offset, fitted by graphing that state's counties ([Graphs](Graphs)). D is defined the same way as on the Nebraska, Kansas, South Dakota, Texas and South Carolina pages: the Democratic share of registration in percent.

**How well it fits:** poorly. D explains 5.6% (2026\*) and 1.7% (2022) of the county-to-county variation in the surplus, and a typical county sits 6.01 points\* (6.47 in 2022) off the line. The multiplier is negative in both years: counties with a higher Democratic registration share carry a slightly smaller surplus.

### Surplus Equation plugged in: Lea County

**2026\*: S = 27.76\* − 17.22 = +10.54\*; fitted S = −12.20 × (17.22/100) + 15.27 = +13.16\*; residual = -2.62\*** (the rounded coefficients give +13.17; the table uses full precision)

**2022: S = 14.99 − 20.86 = -5.87; fitted S = −6.67 × (20.86/100) + 2.92 = +1.53; residual = -7.40**

### Surplus Equation residuals by county

Largest to smallest population. Residual = S − (multiplier × D/100 + offset), each year with its own fit. 2026 columns are unofficial\*.

| County | Population | D 2022 | S 2022 | Fitted 2022 | Residual 2022 | D 2026 | S 2026\* | Fitted 2026\* | Residual 2026\* |
|---|---|---|---|---|---|---|---|---|---|
| Bernalillo | 667,601 | 46.80 | +10.56 | -0.20 | +10.76 | 43.46 | +18.61\* | +9.96\* | +8.65\* |
| Dona Ana | 229,091 | 44.60 | +10.84 | -0.06 | +10.89 | 39.65 | +23.81\* | +10.43\* | +13.38\* |
| Sandoval | 159,565 | 41.94 | +8.23 | +0.12 | +8.10 | 38.19 | +13.06\* | +10.60\* | +2.46\* |
| Santa Fe | 156,907 | 63.11 | +12.02 | -1.29 | +13.31 | 58.05 | +18.62\* | +8.18\* | +10.44\* |
| San Juan | 120,340 | 27.59 | +4.40 | +1.08 | +3.33 | 24.24 | +14.48\* | +12.31\* | +2.17\* |
| Valencia | 82,013 | 39.09 | +0.49 | +0.31 | +0.18 | 32.91 | +13.53\* | +11.25\* | +2.28\* |
| Lea | 74,749 | 20.86 | -5.87 | +1.53 | -7.40 | 17.22 | +10.54\* | +13.16\* | -2.62\* |
| Otero | 70,368 | 26.61 | +6.47 | +1.14 | +5.33 | 23.51 | +19.06\* | +12.40\* | +6.67\* |
| McKinley | 68,119 | 58.74 | +7.27 | -1.00 | +8.27 | 52.81 | +18.79\* | +8.82\* | +9.97\* |
| Chaves | 63,364 | 26.11 | -1.30 | +1.18 | -2.48 | 21.96 | +11.76\* | +12.59\* | -0.82\* |
| Eddy | 62,509 | 25.63 | -5.49 | +1.21 | -6.70 | 20.23 | +7.26\* | +12.80\* | -5.53\* |
| Curry | 46,655 | 25.06 | -0.57 | +1.25 | -1.81 | 21.43 | +12.93\* | +12.65\* | +0.28\* |
| Rio Arriba | 39,832 | 69.96 | -8.24 | -1.75 | -6.49 | 60.29 | +0.60\* | +7.91\* | -7.30\* |
| Taos | 34,564 | 68.11 | +7.97 | -1.62 | +9.59 | 61.12 | +16.30\* | +7.81\* | +8.50\* |
| Grant | 27,252 | 51.35 | +1.28 | -0.50 | +1.79 | 44.41 | +13.47\* | +9.85\* | +3.63\* |
| Cibola | 26,807 | 53.66 | -4.04 | -0.66 | -3.38 | 46.43 | +4.71\* | +9.60\* | -4.89\* |
| San Miguel | 26,260 | 67.40 | +1.33 | -1.58 | +2.91 | 59.41 | +6.94\* | +8.02\* | -1.07\* |
| Luna | 25,407 | 40.09 | +1.22 | +0.25 | +0.97 | 33.31 | +17.93\* | +11.20\* | +6.73\* |
| Lincoln | 19,844 | 21.86 | +5.97 | +1.46 | +4.51 | 18.86 | +14.34\* | +12.96\* | +1.38\* |
| Los Alamos | 19,407 | 41.61 | +19.19 | +0.14 | +19.05 | 39.75 | +24.40\* | +10.41\* | +13.99\* |
| Roosevelt | 18,615 | 22.83 | +0.45 | +1.40 | -0.95 | 19.74 | +13.31\* | +12.86\* | +0.45\* |
| Torrance | 16,100 | 28.91 | -0.40 | +0.99 | -1.39 | 23.71 | +10.85\* | +12.37\* | -1.52\* |
| Socorro | 15,838 | 47.51 | +0.16 | -0.25 | +0.40 | 41.26 | +12.73\* | +10.23\* | +2.50\* |
| Colfax | 12,184 | 43.22 | -1.56 | +0.04 | -1.59 | 35.59 | +9.64\* | +10.92\* | -1.29\* |
| Sierra | 11,395 | 30.23 | +5.72 | +0.90 | +4.81 | 26.03 | +17.83\* | +12.09\* | +5.74\* |
| Quay | 8,454 | 32.80 | -6.44 | +0.73 | -7.17 | 25.86 | +6.55\* | +12.11\* | -5.56\* |
| Guadalupe | 4,343 | 72.25 | -20.23 | -1.90 | -18.33 | 63.17 | -6.85\* | +7.56\* | -14.40\* |
| Mora | 4,051 | 72.24 | -8.75 | -1.90 | -6.85 | 65.18 | -7.22\* | +7.31\* | -14.53\* |
| Hidalgo | 3,929 | 53.10 | -14.46 | -0.62 | -13.83 | 43.97 | +0.17\* | +9.90\* | -9.73\* |
| Union | 3,844 | 29.01 | -7.37 | +0.98 | -8.36 | 24.26 | +2.39\* | +12.31\* | -9.91\* |
| Catron | 3,827 | 18.98 | +4.26 | +1.65 | +2.61 | 15.60 | +12.22\* | +13.36\* | -1.14\* |
| De Baca | 1,647 | 38.01 | -16.49 | +0.38 | -16.87 | 27.06 | -2.88\* | +11.96\* | -14.85\* |
| Harding | 617 | 32.96 | -2.47 | +0.72 | -3.19 | 23.48 | +8.39\* | +12.40\* | -4.01\* |

## Blank template

Fill one column per year. Use that year's fitted multiplier and offset (2026\*: -12.20 and +15.27; 2022: -6.67 and +2.92).

| Line | Item | 2022 | 2026* |
|---|---|---|---|
| 1 | Democratic governor votes | ______ | ______ |
| 2 | Total ballots cast (SOS turnout) | ______ | ______ |
| 3 | Democratic vote share = line 1 ÷ line 2 × 100 | ______ | ______ |
| 4 | Democratic registered voters (SOS pre-election report) | ______ | ______ |
| 5 | Total registered voters (same report) | ______ | ______ |
| 6 | D = line 4 ÷ line 5 × 100 | ______ | ______ |
| 7 | S (surplus) = line 3 − line 6 | ______ | ______ |
| 8 | Fitted S = multiplier × (line 6 ÷ 100) + offset | ______ | ______ |
| 9 | Residual = line 7 − line 8 | ______ | ______ |

The template applies to every county, including the four that gained registered Democrats (Dona Ana, Sandoval, Otero, Los Alamos). The surplus form needs no registration-loss step.

## Rules for using this formula

1. **Use the surplus form: S = multiplier × (D/100) + offset.** Fit the multiplier and offset from the state's own county data, one fit per year, every county weighted equally.
2. **The starting point is different in every state. Don't assume Nebraska's numbers carry over.** New Mexico's multiplier (-12.20\*) and offset (+15.27\*) come from New Mexico's own 33 counties. New Mexico starts with far higher Democratic registration (statewide 44.23% in 2022) than Nebraska, so compare its counties against New Mexico's own range.
3. **Always pull out the ceiling and floor counties.** Floor Lea (14.99% Democratic share in 2022), ceiling Taos (76.08%). See [How to read floor and ceiling counties](Floor-and-Ceiling#how-to-read-floor-and-ceiling-counties).

**Terms used in this wiki** (full definitions on [Floor and Ceiling Counties](Floor-and-Ceiling#terminology)):
- **Surplus (S)**: Democratic share of ballots cast minus Democratic registration share, in percentage points.
- **Ceiling counties**: the five highest 2022 Democratic shares (Taos, Santa Fe, San Miguel, McKinley, Mora).
- **Floor**: the five lowest 2022 Democratic shares (Lea, Eddy, De Baca, Union, Catron).
- **Residual**: a county's surplus minus the fitted surplus. It describes distance from New Mexico's line; it does not test a cause.

## Worked example: Lea

| Line | Item | 2022 | 2026* |
|---|---|---|---|
| 1 | Democratic governor votes | 2,104 | 3,735* |
| 2 | Total ballots cast | 14,037 | 13,454* |
| 3 | Democratic vote share | 14.99 | 27.76* |
| 4 | Democratic registered | 7,706 | 7,039 |
| 5 | Total registered | 36,937 | 40,873 |
| 6 | D | 20.86 | 17.22 |
| 7 | S (surplus) | -5.87 | +10.54* |
| 8 | Fitted S | +1.53 | +13.16* |
| 9 | Residual | -7.40 | -2.62* |

---
**Related:** [Home](Home) · [Bottom-Up Reverse Math](Reverse-Math) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
