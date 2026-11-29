# Fixture model v0.2 — GW13–20

**Generated** 2026-11-29 18:21 UTC from mirror `2026-11-29T18:20:27Z`.
**Observed** 12 gameweek(s) — [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]. With k=6 pseudo-matches, ratings are **33% prior / 67% data** for the 18 clubs on 12 matches, and **35% / 65%** for the 2 on 11. That weight shifts toward data every week.

League mean xG per team-match **1.49**; home 1.66 / away 1.33 at an assumed home advantage of ×1.25.

> **Read this as a first iteration, not an oracle.** The prior mapping and home advantage are assumptions to be
> refit around GW10. Ratings are mostly prior right now *by design* — that is what stops one bad afternoon
> becoming a permanent verdict. Fewest matches: ARS, MCI on 11.

## Next 8 gameweeks

**xG / CS** = expected goals created and expected clean sheets over GW13–16, **summed** not averaged. **Att** is opponent-adjusted, with the *(raw)* unadjusted per-game figure beside it — the gap between them is how flattering the fixtures have been. **Def** is the xG a club concedes relative to average, so *lower is better*. Both are centred on 1.00. **G−xG** is finishing over/underperformance so far — not in the model, shown to see whether it is worth adding. ★ = Ben owns a player, per picks-latest.json = GW12 squad, the last FINISHED gameweek; it may not be the current squad. Pass --squad for the live one.

| Club | Att *(raw)* | Def | xG13–16 | CS13–16 | xG13–20 | CS13–20 | G−xG | Owned |
|---|---|---|---|---|---|---|---|---|
| ★ BHA | 1.26 *(1.32)* | 0.93 | **7.89** | 1.05 | 15.43 | 2.05 | +2.3 | De Cuyper, Groß |
| ★ MCI | 1.26 *(1.35)* | 0.85 | **7.66** | 1.29 | 14.44 | 2.47 | -0.2 | Haaland |
| ★ BOU | 1.19 *(1.27)* | 0.85 | **7.17** | 1.31 | 14.20 | 2.39 | -2.7 | Evanilson |
| ★ ARS | 1.15 *(1.07)* | 0.62 | **6.73** | 1.51 | 14.56 | 3.19 | -0.7 | Raya, Calafiori |
| ★ LIV | 1.16 *(1.22)* | 0.83 | **6.71** | 1.30 | 13.70 | 2.63 | -2.8 | Jacquet, Wirtz |
| SUN | 1.02 *(0.92)* | 1.01 | **6.54** | 0.91 | 12.89 | 1.90 | -8.6 |  |
| ★ AVL | 0.95 *(0.95)* | 1.05 | **6.50** | 1.04 | 11.53 | 1.81 | -1.1 | N.Jackson |
| MUN | 1.08 *(1.18)* | 1.28 | **6.47** | 0.67 | 13.31 | 1.30 | -7.1 |  |
| BRE | 1.13 *(1.11)* | 0.92 | **6.38** | 1.05 | 13.46 | 2.15 | +4.1 |  |
| ★ CHE | 0.97 *(0.89)* | 1.01 | **6.35** | 0.91 | 13.08 | 1.97 | +6.1 | Rogers |
| ★ NFO | 1.05 *(1.08)* | 0.94 | **6.33** | 1.08 | 13.32 | 2.24 | -7.3 | Gibbs-White |
| ★ LEE | 1.04 *(1.06)* | 0.84 | **6.25** | 1.13 | 12.44 | 2.38 | -2.0 | Muharemović |
| NEW | 0.90 *(0.80)* | 1.14 | **6.05** | 0.74 | 11.44 | 1.38 | +1.7 |  |
| CRY | 0.91 *(0.91)* | 1.37 | **5.63** | 0.46 | 10.48 | 0.94 | -2.4 |  |
| COV | 0.73 *(0.68)* | 1.12 | **4.93** | 0.78 | 9.35 | 1.54 | +0.8 |  |
| EVE | 0.88 *(0.82)* | 1.04 | **4.85** | 0.75 | 10.05 | 1.61 | -1.7 |  |
| IPS | 0.84 *(0.83)* | 1.29 | **4.79** | 0.60 | 9.71 | 1.30 | +2.2 |  |
| FUL | 0.90 *(0.94)* | 1.00 | **4.62** | 0.87 | 9.31 | 1.76 | -4.9 |  |
| ★ TOT | 0.87 *(0.93)* | 0.83 | **4.54** | 1.23 | 9.25 | 2.21 | -2.6 | Kudus |
| ★ HUL | 0.73 *(0.70)* | 1.08 | **3.77** | 0.73 | 7.65 | 1.46 | +3.4 | Tzolakis, Egan |

## The same fixtures, priced

Expected goals **for** the club, and its clean-sheet probability, fixture by fixture. FDR in brackets for comparison — note where they disagree.

| Club | GW13 | GW14 | GW15 | GW16 | GW17 | GW18 | GW19 | GW20 |
|---|---|---|---|---|---|---|---|---|
| ★ BHA | BOU(A) 1.4/16% (4) | NFO(A) 1.6/20% (2) | EVE(H) 2.2/34% (3) | IPS(H) 2.7/35% (2) | FUL(A) 1.7/25% (3) | TOT(A) 1.4/26% (3) | MUN(H) 2.7/26% (3) | BOU(H) 1.8/23% (3) |
| ★ MCI | LEE(H) 1.8/31% (3) | BRE(A) 1.5/20% (4) | CHE(H) 2.1/33% (4) | HUL(H) 2.3/44% (2) | NEW(A) 1.9/28% (3) | EVE(A) 1.7/29% (3) | TOT(H) 1.7/38% (3) | LEE(A) 1.4/23% (3) |
| ★ BOU | BHA(H) 1.8/24% (4) | HUL(H) 2.1/44% (2) | ARS(A) 1.0/20% (5) | COV(H) 2.2/44% (2) | TOT(A) 1.3/29% (3) | CRY(A) 2.2/28% (2) | AVL(H) 2.1/34% (3) | BHA(A) 1.5/17% (4) |
| ★ ARS | BRE(A) 1.4/31% (4) | TOT(A) 1.3/41% (3) | BOU(H) 1.6/37% (3) | MUN(H) 2.4/41% (3) | CRY(A) 2.1/39% (2) | FUL(A) 1.5/40% (3) | IPS(H) 2.5/50% (2) | BRE(H) 1.8/40% (3) |
| ★ LIV | SUN(H) 1.9/33% (2) | CHE(A) 1.6/26% (4) | LEE(H) 1.6/32% (3) | TOT(H) 1.6/39% (3) | HUL(A) 1.7/37% (2) | AVL(A) 1.6/27% (3) | COV(H) 2.2/45% (2) | SUN(A) 1.6/25% (3) |
| SUN | LIV(A) 1.1/14% (4) | NEW(A) 1.5/22% (3) | NFO(H) 1.6/25% (3) | CRY(H) 2.3/30% (2) | EVE(A) 1.4/23% (3) | MUN(A) 1.7/17% (3) | HUL(H) 1.8/38% (2) | LIV(H) 1.4/21% (4) |
| ★ AVL | EVE(H) 1.6/30% (3) | CRY(H) 2.2/28% (2) | COV(A) 1.4/28% (2) | CHE(A) 1.3/18% (4) | LEE(H) 1.3/24% (3) | LIV(H) 1.3/20% (4) | BOU(A) 1.1/13% (4) | EVE(A) 1.3/22% (3) |
| MUN | NEW(A) 1.6/15% (3) | COV(H) 2.0/29% (2) | CRY(A) 2.0/14% (2) | ARS(A) 0.9/9% (5) | NFO(H) 1.7/17% (3) | SUN(H) 1.8/18% (2) | BHA(A) 1.3/7% (4) | NEW(H) 2.0/22% (3) |
| BRE | ARS(H) 1.2/25% (4) | MCI(H) 1.6/21% (4) | FUL(A) 1.5/25% (3) | NEW(H) 2.1/33% (3) | IPS(A) 1.9/28% (2) | COV(A) 1.7/33% (2) | CRY(H) 2.6/33% (2) | ARS(A) 0.9/17% (5) |
| ★ CHE | CRY(H) 2.2/30% (2) | LIV(H) 1.3/21% (4) | MCI(A) 1.1/12% (5) | AVL(H) 1.7/28% (3) | COV(A) 1.4/29% (2) | IPS(A) 1.7/25% (2) | NEW(H) 1.8/30% (3) | CRY(A) 1.8/22% (2) |
| ★ NFO | HUL(A) 1.5/32% (2) | BHA(H) 1.6/21% (4) | SUN(A) 1.4/21% (3) | EVE(H) 1.8/34% (3) | MUN(A) 1.8/19% (3) | NEW(A) 1.6/25% (3) | FUL(H) 1.7/33% (2) | HUL(H) 1.9/41% (2) |
| ★ LEE | MCI(A) 1.2/17% (5) | IPS(H) 2.2/39% (2) | LIV(A) 1.1/20% (4) | FUL(H) 1.7/37% (2) | AVL(A) 1.4/27% (3) | HUL(A) 1.5/36% (2) | EVE(H) 1.8/38% (3) | MCI(H) 1.5/25% (4) |
| NEW | MUN(H) 1.9/20% (3) | SUN(H) 1.5/21% (2) | IPS(A) 1.5/21% (2) | BRE(A) 1.1/12% (4) | MCI(H) 1.3/15% (4) | NFO(H) 1.4/20% (3) | CHE(A) 1.2/16% (4) | MUN(A) 1.5/13% (3) |
| CRY | CHE(A) 1.2/11% (4) | AVL(A) 1.3/11% (3) | MUN(H) 1.9/14% (3) | SUN(A) 1.2/10% (3) | ARS(H) 0.9/12% (4) | BOU(H) 1.3/11% (3) | BRE(A) 1.1/8% (4) | CHE(H) 1.5/17% (4) |
| COV | IPS(H) 1.6/29% (2) | MUN(A) 1.2/14% (3) | AVL(H) 1.3/24% (3) | BOU(A) 0.8/11% (4) | CHE(H) 1.2/24% (4) | BRE(H) 1.1/19% (3) | LIV(A) 0.8/12% (4) | IPS(A) 1.3/21% (2) |
| EVE | AVL(A) 1.2/19% (3) | FUL(H) 1.5/29% (2) | BHA(A) 1.1/11% (4) | NFO(A) 1.1/16% (2) | SUN(H) 1.5/25% (2) | MCI(H) 1.2/17% (4) | LEE(A) 1.0/17% (3) | AVL(H) 1.5/27% (3) |
| IPS | COV(A) 1.2/21% (2) | LEE(A) 0.9/11% (3) | NEW(H) 1.6/21% (3) | BHA(A) 1.0/7% (4) | BRE(H) 1.3/15% (3) | CHE(H) 1.4/19% (4) | ARS(A) 0.7/9% (5) | COV(H) 1.5/28% (2) |
| FUL | TOT(A) 1.0/24% (3) | EVE(A) 1.2/23% (3) | BRE(H) 1.4/22% (3) | LEE(A) 1.0/18% (3) | BHA(H) 1.4/19% (4) | ARS(H) 0.9/22% (4) | NFO(A) 1.1/17% (2) | TOT(H) 1.2/31% (3) |
| ★ TOT | FUL(H) 1.4/37% (2) | ARS(H) 0.9/28% (4) | HUL(A) 1.2/37% (2) | LIV(A) 1.0/20% (4) | BOU(H) 1.2/27% (3) | BHA(H) 1.3/25% (4) | MCI(A) 1.0/18% (5) | FUL(A) 1.2/29% (3) |
| ★ HUL | NFO(H) 1.1/22% (3) | BOU(A) 0.8/12% (4) | TOT(H) 1.0/29% (3) | MCI(A) 0.8/10% (5) | LIV(H) 1.0/19% (4) | LEE(H) 1.0/23% (3) | SUN(A) 1.0/16% (3) | NFO(A) 0.9/15% (2) |
