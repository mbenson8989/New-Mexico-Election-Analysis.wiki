# Bottom-Up Reverse Math

> **\*2026 figures are UNOFFICIAL.** They come from the New Mexico Secretary of State (SOS) results site, which labels the November 3, 2026 general election "Unofficial Results" (last updated 11/12/2026 11:07 AM MT; downloaded Nov 19, 2026, about 5:39 PM CST). The State Canvassing Board has not certified them. 2022 figures are the SOS **Official Results** for the November 8, 2022 general election. Governor and Lieutenant Governor race. Votes are votes for the Democratic ticket, not a count of registered Democrats who voted. Every 2026 figure and everything computed from it is marked \*. These pages measure a pattern; they make no claim about intent, fraud or cause.

The same arithmetic at three levels, from one county up to the whole state. Ballots-cast denominator (SOS turnout). Lea is used as the starting county: it is New Mexico's floor county (lowest 2022 Democratic share) and has the largest positive residual.

## Step 1: Lea County

| Step | Value |
|---|---|
| Democratic vote share | 14.99% (2022) → 27.76%\* (2026): **+12.77 points\*** |
| Democratic registration share | 20.86% → 17.22%: **-3.64 points** |
| ΔG = vote-share growth − registration-share change | +12.77 − (-3.64) = **+16.41 points\*** |
| Reverse step: ΔG − registration-share loss | 16.41 − 3.64 = 12.77 (the vote-share surplus\*) |
| Gap in votes | 3,735\* − 2,104 × (7,039 ÷ 7,706) = **about +1,813\*** |
| Surplus Equation check (2026\*) | S = +10.54\* vs fitted +13.16\*: residual **-2.62\*** |
| Change-vs-drop fit (separate model) | expected +6.66, residual +6.12\*, implied extra votes **+823\*** |

## Step 2: all 33 counties

Largest to smallest population. Vote-share growth, registration-share change and ΔG in points; gap in votes = D2026 − D2022 × (Dem reg 2026 ÷ Dem reg 2022).

| County | Population | Dem reg 2022 → 2026 | Dem gov votes 2022 → 2026\* | Vote-share growth\* (pts) | Registration-share change (pts) | ΔG\* (pts) | Gap\* |
|---|---|---|---|---|---|---|---|
| Bernalillo | 667,601 | 210,177 → 199,589 | 141,177 → 156,332 | +4.71 | -3.33 | +8.05 | +22,267 |
| Dona Ana | 229,091 | 59,453 → 60,129 | 32,147 → 42,648 | +8.02 | -4.95 | +12.97 | +10,135 |
| Sandoval | 159,565 | 45,285 → 45,900 | 30,789 → 33,558 | +1.09 | -3.75 | +4.84 | +2,351 |
| Santa Fe | 156,907 | 69,745 → 68,947 | 52,447 → 54,478 | +1.55 | -5.05 | +6.60 | +2,631 |
| San Juan | 120,340 | 21,540 → 21,099 | 12,849 → 15,071 | +6.72 | -3.36 | +10.07 | +2,485 |
| Valencia | 82,013 | 18,290 → 17,387 | 10,108 → 12,220 | +6.86 | -6.17 | +13.04 | +2,611 |
| Lea | 74,749 | 7,706 → 7,039 | 2,104 → 3,735 | +12.77 | -3.64 | +16.41 | +1,813 |
| Otero | 70,368 | 10,007 → 10,241 | 5,852 → 7,731 | +9.49 | -3.10 | +12.59 | +1,742 |
| McKinley | 68,119 | 26,807 → 25,364 | 12,910 → 14,505 | +5.59 | -5.93 | +11.52 | +2,290 |
| Chaves | 63,364 | 9,209 → 8,538 | 4,063 → 5,249 | +8.92 | -4.14 | +13.06 | +1,482 |
| Eddy | 62,509 | 8,752 → 7,839 | 3,376 → 4,466 | +7.35 | -5.41 | +12.76 | +1,442 |
| Curry | 46,655 | 6,284 → 5,885 | 2,516 → 3,598 | +9.88 | -3.62 | +13.50 | +1,242 |
| Rio Arriba | 39,832 | 17,896 → 16,547 | 8,037 → 7,795 | -0.82 | -9.67 | +8.84 | +364 |
| Taos | 34,564 | 17,319 → 16,596 | 10,188 → 10,495 | +1.34 | -7.00 | +8.34 | +732 |
| Grant | 27,252 | 10,649 → 9,816 | 6,185 → 6,739 | +5.25 | -6.94 | +12.19 | +1,038 |
| Cibola | 26,807 | 8,015 → 7,921 | 3,418 → 3,750 | +1.52 | -7.23 | +8.75 | +372 |
| San Miguel | 26,260 | 12,880 → 10,961 | 6,531 → 6,046 | -2.38 | -7.99 | +5.61 | +488 |
| Luna | 25,407 | 5,246 → 4,957 | 2,445 → 3,081 | +9.93 | -6.78 | +16.71 | +771 |
| Lincoln | 19,844 | 3,201 → 2,846 | 2,334 → 2,555 | +5.37 | -3.00 | +8.37 | +480 |
| Los Alamos | 19,407 | 6,422 → 6,615 | 6,192 → 6,391 | +3.35 | -1.86 | +5.21 | +13 |
| Roosevelt | 18,615 | 2,477 → 2,367 | 1,087 → 1,591 | +9.77 | -3.09 | +12.86 | +552 |
| Torrance | 16,100 | 2,979 → 2,765 | 1,588 → 1,906 | +6.04 | -5.21 | +11.25 | +432 |
| Socorro | 15,838 | 5,370 → 4,746 | 2,950 → 3,206 | +6.33 | -6.25 | +12.58 | +599 |
| Colfax | 12,184 | 3,772 → 3,115 | 2,053 → 2,175 | +3.57 | -7.63 | +11.19 | +480 |
| Sierra | 11,395 | 2,497 → 2,309 | 1,780 → 2,105 | +7.92 | -4.20 | +12.11 | +459 |
| Quay | 8,454 | 1,927 → 1,591 | 803 → 914 | +6.05 | -6.94 | +12.99 | +251 |
| Guadalupe | 4,343 | 2,359 → 1,957 | 915 → 864 | +4.31 | -9.08 | +13.39 | +105 |
| Mora | 4,051 | 2,724 → 2,563 | 1,584 → 1,307 | -5.53 | -7.05 | +1.53 | -183 |
| Hidalgo | 3,929 | 1,404 → 1,348 | 645 → 662 | +5.49 | -9.14 | +14.62 | +43 |
| Union | 3,844 | 733 → 620 | 328 → 343 | +5.02 | -4.75 | +9.77 | +66 |
| Catron | 3,827 | 593 → 528 | 471 → 550 | +4.58 | -3.37 | +7.96 | +131 |
| De Baca | 1,647 | 507 → 368 | 167 → 183 | +2.65 | -10.95 | +13.60 | +62 |
| Harding | 617 | 208 → 135 | 129 → 123 | +1.37 | -9.49 | +10.85 | +39 |

ΔG is positive in **33 of 33**\* (+1.53 to +16.71). Democratic registration share fell in every county; Democratic vote share fell in 3 (Rio Arriba, San Miguel, Mora).

## Step 3: all of New Mexico

| Group | Counties | Dem vote share | Dem registration share | Vote-share growth\* | Reg-share change | Pooled ΔG\* | County mean ΔG\* (range) | Gap\* | Implied extra votes\* (change-vs-drop fit) |
|---|---|---|---|---|---|---|---|---|---|
| Counties that lost registered Democrats | 29 | 52.01% → 57.13%\* | 45.07% → 40.30% | +5.12 | -4.78 | +9.90 | +10.98 (+1.53 to +16.71) | +45,544 | -6,550 |
| Non-loss counties (Dona Ana, Sandoval, Otero, Los Alamos) | 4 | 50.93% → 56.18%\* | 41.17% → 37.01% | +5.25 | -4.16 | +9.41 | +8.90 (+4.84 to +12.97) | +14,241 | -2,007 |
| All 33 counties | 33 | 51.79% → 56.92%\* | 44.23% → 39.55% | +5.13 | -4.68 | +9.81 | +10.73 (+1.53 to +16.71) | +59,785 | -8,557 |

> **Hypothesis label.** Turning ΔG or a residual into "residual votes" or "implied extra votes" and calling them injected or offset votes is a hypothesis the arithmetic cannot test. The same number reflects turnout changes, crossover voting and any other cause. Candidate votes are not turnout.

## County detail: inputs and fitted residuals

How the detail columns are computed:

1. **S** (Democratic vote share) = Democratic governor votes ÷ ballots cast × 100, for 2022 and 2026\*.
2. **R** (Democratic registration share) = Democratic registered ÷ total registered × 100, from the SOS pre-election registration report for each year.
3. **G** = S − R; **ΔG** = (S2026 − S2022) − (R2026 − R2022).
4. **Expected change** = +9.55 + (-0.795) × registration-share drop (the separate change-vs-drop fit, [Locked New Mexico Formula](Locked-New-Mexico-Formula#separate-model-change-vs-drop-fit-new-mexico-constant)).
5. **Residual** = actual S change − expected change; **implied extra votes (solved backward)** = residual ÷ 100 × 2026 ballots cast, signed.

### County inputs (largest to smallest population)

Population: Census Vintage 2025. Votes: Democratic governor ticket. Registration: SOS reports of Oct 31, 2022 and Oct 30, 2026.

| County | Population | Dem votes 2022 | Ballots 2022 | Dem votes 2026\* | Ballots 2026\* | Dem reg 2022 | Total reg 2022 | Dem reg 2026 | Total reg 2026 |
|---|---|---|---|---|---|---|---|---|---|
| Bernalillo | 667,601 | 141,177 | 246,135 | 156,332\* | 251,869\* | 210,177 | 449,144 | 199,589 | 459,244 |
| Dona Ana | 229,091 | 32,147 | 57,982 | 42,648\* | 67,206\* | 59,453 | 133,292 | 60,129 | 151,644 |
| Sandoval | 159,565 | 30,789 | 61,368 | 33,558\* | 65,469\* | 45,285 | 107,965 | 45,900 | 120,179 |
| Santa Fe | 156,907 | 52,447 | 69,813 | 54,478\* | 71,050\* | 69,745 | 110,521 | 68,947 | 118,765 |
| San Juan | 120,340 | 12,849 | 40,158 | 15,071\* | 38,928\* | 21,540 | 78,068 | 21,099 | 87,059 |
| Valencia | 82,013 | 10,108 | 25,538 | 12,220\* | 26,311\* | 18,290 | 46,794 | 17,387 | 52,824 |
| Lea | 74,749 | 2,104 | 14,037 | 3,735\* | 13,454\* | 7,706 | 36,937 | 7,039 | 40,873 |
| Otero | 70,368 | 5,852 | 17,689 | 7,731\* | 18,158\* | 10,007 | 37,606 | 10,241 | 43,555 |
| McKinley | 68,119 | 12,910 | 19,556 | 14,505\* | 20,258\* | 26,807 | 45,636 | 25,364 | 48,031 |
| Chaves | 63,364 | 4,063 | 16,379 | 5,249\* | 15,564\* | 9,209 | 35,273 | 8,538 | 38,874 |
| Eddy | 62,509 | 3,376 | 16,761 | 4,466\* | 16,246\* | 8,752 | 34,142 | 7,839 | 38,758 |
| Curry | 46,655 | 2,516 | 10,274 | 3,598\* | 10,470\* | 6,284 | 25,080 | 5,885 | 27,456 |
| Rio Arriba | 39,832 | 8,037 | 13,022 | 7,795\* | 12,801\* | 17,896 | 25,581 | 16,547 | 27,446 |
| Taos | 34,564 | 10,188 | 13,391 | 10,495\* | 13,556\* | 17,319 | 25,427 | 16,596 | 27,155 |
| Grant | 27,252 | 6,185 | 11,752 | 6,739\* | 11,643\* | 10,649 | 20,740 | 9,816 | 22,105 |
| Cibola | 26,807 | 3,418 | 6,889 | 3,750\* | 7,333\* | 8,015 | 14,937 | 7,921 | 17,059 |
| San Miguel | 26,260 | 6,531 | 9,502 | 6,046\* | 9,112\* | 12,880 | 19,109 | 10,961 | 18,450 |
| Luna | 25,407 | 2,445 | 5,919 | 3,081\* | 6,013\* | 5,246 | 13,085 | 4,957 | 14,882 |
| Lincoln | 19,844 | 2,334 | 8,385 | 2,555\* | 7,695\* | 3,201 | 14,640 | 2,846 | 15,088 |
| Los Alamos | 19,407 | 6,192 | 10,184 | 6,391\* | 9,962\* | 6,422 | 15,435 | 6,615 | 16,642 |
| Roosevelt | 18,615 | 1,087 | 4,670 | 1,591\* | 4,815\* | 2,477 | 10,850 | 2,367 | 11,993 |
| Torrance | 16,100 | 1,588 | 5,570 | 1,906\* | 5,516\* | 2,979 | 10,303 | 2,765 | 11,664 |
| Socorro | 15,838 | 2,950 | 6,189 | 3,206\* | 5,938\* | 5,370 | 11,303 | 4,746 | 11,503 |
| Colfax | 12,184 | 2,053 | 4,928 | 2,175\* | 4,809\* | 3,772 | 8,728 | 3,115 | 8,752 |
| Sierra | 11,395 | 1,780 | 4,952 | 2,105\* | 4,799\* | 2,497 | 8,260 | 2,309 | 8,869 |
| Quay | 8,454 | 803 | 3,046 | 914\* | 2,820\* | 1,927 | 5,875 | 1,591 | 6,152 |
| Guadalupe | 4,343 | 915 | 1,759 | 864\* | 1,534\* | 2,359 | 3,265 | 1,957 | 3,098 |
| Mora | 4,051 | 1,584 | 2,495 | 1,307\* | 2,255\* | 2,724 | 3,771 | 2,563 | 3,932 |
| Hidalgo | 3,929 | 645 | 1,669 | 662\* | 1,500\* | 1,404 | 2,644 | 1,348 | 3,066 |
| Union | 3,844 | 328 | 1,516 | 343\* | 1,287\* | 733 | 2,527 | 620 | 2,556 |
| Catron | 3,827 | 471 | 2,027 | 550\* | 1,977\* | 593 | 3,125 | 528 | 3,384 |
| De Baca | 1,647 | 167 | 776 | 183\* | 757\* | 507 | 1,334 | 368 | 1,360 |
| Harding | 617 | 129 | 423 | 123\* | 386\* | 208 | 631 | 135 | 575 |
| **Statewide** | | **370,168** | **714,754** | **416,372\*** | **731,491\*** | **602,433** | **1,362,028** | **578,628** | **1,462,993** |

### County reverse math (largest to smallest population)

All values in percentage points except implied votes.

| County | S 2022 | S 2026\* | R 2022 | R 2026 | G 2022 | G 2026\* | S change\* | R drop | ΔG\* | Expected | Residual\* | Implied extra votes\* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Bernalillo | 57.36 | 62.07\* | 46.80 | 43.46 | +10.56 | +18.61\* | +4.71\* | 3.33 | +8.05\* | +6.90 | -2.19\* | -5,509\* |
| Dona Ana | 55.44 | 63.46\* | 44.60 | 39.65 | +10.84 | +23.81\* | +8.02\* | 4.95 | +12.97\* | +5.61 | +2.40\* | +1,615\* |
| Sandoval | 50.17 | 51.26\* | 41.94 | 38.19 | +8.23 | +13.06\* | +1.09\* | 3.75 | +4.84\* | +6.57 | -5.48\* | -3,588\* |
| Santa Fe | 75.12 | 76.68\* | 63.11 | 58.05 | +12.02 | +18.62\* | +1.55\* | 5.05 | +6.60\* | +5.53 | -3.98\* | -2,830\* |
| San Juan | 32.00 | 38.72\* | 27.59 | 24.24 | +4.40 | +14.48\* | +6.72\* | 3.36 | +10.07\* | +6.88 | -0.16\* | -63\* |
| Valencia | 39.58 | 46.44\* | 39.09 | 32.91 | +0.49 | +13.53\* | +6.86\* | 6.17 | +13.04\* | +4.64 | +2.22\* | +584\* |
| Lea | 14.99 | 27.76\* | 20.86 | 17.22 | -5.87 | +10.54\* | +12.77\* | 3.64 | +16.41\* | +6.66 | +6.12\* | +823\* |
| Otero | 33.08 | 42.58\* | 26.61 | 23.51 | +6.47 | +19.06\* | +9.49\* | 3.10 | +12.59\* | +7.09 | +2.41\* | +437\* |
| McKinley | 66.02 | 71.60\* | 58.74 | 52.81 | +7.27 | +18.79\* | +5.59\* | 5.93 | +11.52\* | +4.83 | +0.75\* | +152\* |
| Chaves | 24.81 | 33.73\* | 26.11 | 21.96 | -1.30 | +11.76\* | +8.92\* | 4.14 | +13.06\* | +6.25 | +2.66\* | +415\* |
| Eddy | 20.14 | 27.49\* | 25.63 | 20.23 | -5.49 | +7.26\* | +7.35\* | 5.41 | +12.76\* | +5.25 | +2.10\* | +341\* |
| Curry | 24.49 | 34.36\* | 25.06 | 21.43 | -0.57 | +12.93\* | +9.88\* | 3.62 | +13.50\* | +6.67 | +3.21\* | +336\* |
| Rio Arriba | 61.72 | 60.89\* | 69.96 | 60.29 | -8.24 | +0.60\* | -0.82\* | 9.67 | +8.84\* | +1.86 | -2.69\* | -344\* |
| Taos | 76.08 | 77.42\* | 68.11 | 61.12 | +7.97 | +16.30\* | +1.34\* | 7.00 | +8.34\* | +3.99 | -2.65\* | -359\* |
| Grant | 52.63 | 57.88\* | 51.35 | 44.41 | +1.28 | +13.47\* | +5.25\* | 6.94 | +12.19\* | +4.03 | +1.22\* | +142\* |
| Cibola | 49.62 | 51.14\* | 53.66 | 46.43 | -4.04 | +4.71\* | +1.52\* | 7.23 | +8.75\* | +3.81 | -2.28\* | -167\* |
| San Miguel | 68.73 | 66.35\* | 67.40 | 59.41 | +1.33 | +6.94\* | -2.38\* | 7.99 | +5.61\* | +3.20 | -5.58\* | -508\* |
| Luna | 41.31 | 51.24\* | 40.09 | 33.31 | +1.22 | +17.93\* | +9.93\* | 6.78 | +16.71\* | +4.16 | +5.77\* | +347\* |
| Lincoln | 27.84 | 33.20\* | 21.86 | 18.86 | +5.97 | +14.34\* | +5.37\* | 3.00 | +8.37\* | +7.16 | -1.79\* | -138\* |
| Los Alamos | 60.80 | 64.15\* | 41.61 | 39.75 | +19.19 | +24.40\* | +3.35\* | 1.86 | +5.21\* | +8.07 | -4.72\* | -470\* |
| Roosevelt | 23.28 | 33.04\* | 22.83 | 19.74 | +0.45 | +13.31\* | +9.77\* | 3.09 | +12.86\* | +7.09 | +2.68\* | +129\* |
| Torrance | 28.51 | 34.55\* | 28.91 | 23.71 | -0.40 | +10.85\* | +6.04\* | 5.21 | +11.25\* | +5.41 | +0.63\* | +35\* |
| Socorro | 47.67 | 53.99\* | 47.51 | 41.26 | +0.16 | +12.73\* | +6.33\* | 6.25 | +12.58\* | +4.58 | +1.74\* | +104\* |
| Colfax | 41.66 | 45.23\* | 43.22 | 35.59 | -1.56 | +9.64\* | +3.57\* | 7.63 | +11.19\* | +3.49 | +0.08\* | +4\* |
| Sierra | 35.95 | 43.86\* | 30.23 | 26.03 | +5.72 | +17.83\* | +7.92\* | 4.20 | +12.11\* | +6.21 | +1.70\* | +82\* |
| Quay | 26.36 | 32.41\* | 32.80 | 25.86 | -6.44 | +6.55\* | +6.05\* | 6.94 | +12.99\* | +4.03 | +2.01\* | +57\* |
| Guadalupe | 52.02 | 56.32\* | 72.25 | 63.17 | -20.23 | -6.85\* | +4.31\* | 9.08 | +13.39\* | +2.33 | +1.97\* | +30\* |
| Mora | 63.49 | 57.96\* | 72.24 | 65.18 | -8.75 | -7.22\* | -5.53\* | 7.05 | +1.53\* | +3.94 | -9.47\* | -214\* |
| Hidalgo | 38.65 | 44.13\* | 53.10 | 43.97 | -14.46 | +0.17\* | +5.49\* | 9.14 | +14.62\* | +2.29 | +3.20\* | +48\* |
| Union | 21.64 | 26.65\* | 29.01 | 24.26 | -7.37 | +2.39\* | +5.02\* | 4.75 | +9.77\* | +5.77 | -0.76\* | -10\* |
| Catron | 23.24 | 27.82\* | 18.98 | 15.60 | +4.26 | +12.22\* | +4.58\* | 3.37 | +7.96\* | +6.87 | -2.28\* | -45\* |
| De Baca | 21.52 | 24.17\* | 38.01 | 27.06 | -16.49 | -2.88\* | +2.65\* | 10.95 | +13.60\* | +0.85 | +1.80\* | +14\* |
| Harding | 30.50 | 31.87\* | 32.96 | 23.48 | -2.47 | +8.39\* | +1.37\* | 9.49 | +10.85\* | +2.01 | -0.64\* | -2\* |

All county tables were matched cell by cell in two independent verification passes (1170/1170 and 1170/1170; cross-check 1170/1170).

---
**Related:** [Home](Home) · [Locked New Mexico Formula](Locked-New-Mexico-Formula) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
