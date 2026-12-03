# Fixture model v0.2 — GW14–21

**Generated** 2026-12-03 08:58 UTC from mirror `2026-12-03T08:57:51Z`.
**Observed** 13 gameweek(s) — [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13]. With k=6 pseudo-matches, ratings are **32% prior / 68% data** for the 18 clubs on 13 matches, and **33% / 67%** for the 2 on 12. That weight shifts toward data every week.

League mean xG per team-match **1.50**; home 1.67 / away 1.34 at an assumed home advantage of ×1.25.

> **Read this as a first iteration, not an oracle.** The prior mapping and home advantage are assumptions to be
> refit around GW10. Ratings are mostly prior right now *by design* — that is what stops one bad afternoon
> becoming a permanent verdict. Fewest matches: FUL, TOT on 12.

## Next 8 gameweeks

**xG / CS** = expected goals created and expected clean sheets over GW14–17, **summed** not averaged. **Att** is opponent-adjusted, with the *(raw)* unadjusted per-game figure beside it — the gap between them is how flattering the fixtures have been. **Def** is the xG a club concedes relative to average, so *lower is better*. Both are centred on 1.00. **G−xG** is finishing over/underperformance so far — not in the model, shown to see whether it is worth adding. ★ = Ben owns a player, per picks-latest.json = GW13 squad, the last FINISHED gameweek; it may not be the current squad. Pass --squad for the live one.

| Club | Att *(raw)* | Def | xG14–17 | CS14–17 | xG14–21 | CS14–21 | G−xG | Owned |
|---|---|---|---|---|---|---|---|---|
| ★ BHA | 1.25 *(1.27)* | 0.92 | **8.18** | 1.15 | 15.59 | 2.11 | +1.1 | De Cuyper, Groß |
| ★ ARS | 1.22 *(1.16)* | 0.63 | **7.91** | 1.58 | 15.94 | 3.31 | -2.6 | Calafiori, Raya |
| ★ MCI | 1.23 *(1.24)* | 0.83 | **7.65** | 1.27 | 14.36 | 2.50 | +1.7 | Haaland |
| BRE | 1.14 *(1.09)* | 0.97 | **7.22** | 1.02 | 14.17 | 1.96 | +3.7 |  |
| SUN | 1.00 *(0.89)* | 1.02 | **6.75** | 0.97 | 12.91 | 1.89 | -8.4 |  |
| ★ BOU | 1.17 *(1.24)* | 0.84 | **6.54** | 1.34 | 14.82 | 2.52 | -4.3 | Evanilson |
| ★ LIV | 1.18 *(1.26)* | 0.81 | **6.50** | 1.37 | 14.68 | 2.72 | -3.5 | Jacquet, Wirtz |
| ★ NFO | 1.03 *(1.05)* | 0.96 | **6.50** | 0.89 | 12.73 | 1.96 | -7.4 | Gibbs-White |
| MUN | 1.06 *(1.15)* | 1.28 | **6.47** | 0.67 | 13.09 | 1.27 | -7.5 |  |
| ★ LEE | 1.00 *(1.00)* | 0.82 | **6.42** | 1.25 | 12.09 | 2.56 | -2.5 | Muharemović |
| ★ AVL | 0.95 *(0.97)* | 1.09 | **6.12** | 0.92 | 11.81 | 1.63 | -0.9 | N.Jackson |
| ★ CHE | 0.96 *(0.91)* | 1.00 | **5.54** | 0.90 | 12.40 | 1.93 | +6.2 | Rogers |
| NEW | 0.90 *(0.83)* | 1.12 | **5.51** | 0.72 | 11.21 | 1.50 | +1.8 |  |
| CRY | 0.92 *(0.92)* | 1.36 | **5.51** | 0.47 | 10.52 | 0.91 | -2.9 |  |
| EVE | 0.91 *(0.86)* | 1.04 | **5.35** | 0.82 | 10.60 | 1.72 | -2.9 |  |
| FUL | 0.90 *(0.94)* | 1.01 | **5.05** | 0.81 | 9.74 | 1.71 | -5.0 |  |
| IPS | 0.83 *(0.81)* | 1.31 | **4.81** | 0.52 | 9.36 | 1.12 | +1.1 |  |
| COV | 0.75 *(0.73)* | 1.10 | **4.73** | 0.75 | 9.35 | 1.53 | +0.6 |  |
| ★ TOT | 0.86 *(0.91)* | 0.83 | **4.25** | 1.08 | 8.83 | 2.14 | -2.5 | Kudus |
| ★ HUL | 0.75 *(0.75)* | 1.07 | **3.74** | 0.72 | 7.53 | 1.46 | +2.4 | Tzolakis, Egan |

## The same fixtures, priced

Expected goals **for** the club, and its clean-sheet probability, fixture by fixture. FDR in brackets for comparison — note where they disagree.

| Club | GW14 | GW15 | GW16 | GW17 | GW18 | GW19 | GW20 | GW21 |
|---|---|---|---|---|---|---|---|---|
| ★ BHA | NFO(A) 1.6/21% (2) | EVE(H) 2.2/33% (3) | IPS(H) 2.7/36% (2) | FUL(A) 1.7/25% (3) | TOT(A) 1.4/27% (3) | MUN(H) 2.7/27% (3) | BOU(H) 1.8/24% (3) | BRE(A) 1.6/18% (4) |
| ★ ARS | TOT(A) 1.4/41% (3) | BOU(H) 1.7/37% (3) | MUN(H) 2.6/41% (3) | CRY(A) 2.2/38% (2) | FUL(A) 1.6/39% (3) | IPS(H) 2.7/50% (2) | BRE(H) 2.0/39% (3) | HUL(A) 1.7/46% (2) |
| ★ MCI | BRE(A) 1.6/21% (4) | CHE(H) 2.1/34% (4) | HUL(H) 2.2/43% (2) | NEW(A) 1.8/29% (3) | EVE(A) 1.7/28% (3) | TOT(H) 1.7/39% (3) | LEE(A) 1.3/25% (3) | NFO(H) 2.0/32% (3) |
| BRE | MCI(H) 1.6/21% (4) | FUL(A) 1.5/23% (3) | NEW(H) 2.1/31% (3) | IPS(A) 2.0/26% (2) | COV(A) 1.7/30% (2) | CRY(H) 2.6/31% (2) | ARS(A) 1.0/14% (5) | BHA(H) 1.7/20% (4) |
| SUN | NEW(A) 1.5/22% (3) | NFO(H) 1.6/25% (3) | CRY(H) 2.3/29% (2) | EVE(A) 1.4/21% (3) | MUN(A) 1.7/17% (3) | HUL(H) 1.8/36% (2) | LIV(H) 1.3/20% (4) | CHE(A) 1.3/20% (4) |
| ★ BOU | HUL(H) 2.1/43% (2) | ARS(A) 1.0/18% (5) | COV(H) 2.2/43% (2) | TOT(A) 1.3/30% (3) | CRY(A) 2.1/27% (2) | AVL(H) 2.1/34% (3) | BHA(A) 1.4/17% (4) | IPS(H) 2.6/39% (2) |
| ★ LIV | CHE(A) 1.6/27% (4) | LEE(H) 1.6/34% (3) | TOT(H) 1.6/40% (3) | HUL(A) 1.7/36% (2) | AVL(A) 1.7/28% (3) | COV(H) 2.2/45% (2) | SUN(A) 1.6/26% (3) | CRY(H) 2.7/37% (2) |
| ★ NFO | BHA(H) 1.6/20% (4) | SUN(A) 1.4/20% (3) | EVE(H) 1.8/31% (3) | MUN(A) 1.8/18% (3) | NEW(A) 1.5/24% (3) | FUL(H) 1.7/31% (2) | HUL(H) 1.8/38% (2) | MCI(A) 1.1/14% (5) |
| MUN | COV(H) 2.0/28% (2) | CRY(A) 1.9/14% (2) | ARS(A) 0.9/7% (5) | NFO(H) 1.7/17% (3) | SUN(H) 1.8/18% (2) | BHA(A) 1.3/7% (4) | NEW(H) 2.0/22% (3) | AVL(A) 1.5/13% (3) |
| ★ LEE | IPS(H) 2.2/40% (2) | LIV(A) 1.1/20% (4) | FUL(H) 1.7/38% (2) | AVL(A) 1.5/27% (3) | HUL(A) 1.4/36% (2) | EVE(H) 1.7/37% (3) | MCI(H) 1.4/26% (4) | TOT(A) 1.1/31% (3) |
| ★ AVL | CRY(H) 2.2/26% (2) | COV(A) 1.4/26% (2) | CHE(A) 1.3/17% (4) | LEE(H) 1.3/23% (3) | LIV(H) 1.3/18% (4) | BOU(A) 1.1/12% (4) | EVE(A) 1.3/19% (3) | MUN(H) 2.0/21% (3) |
| ★ CHE | LIV(H) 1.3/21% (4) | MCI(A) 1.1/13% (5) | AVL(H) 1.8/28% (3) | COV(A) 1.4/29% (2) | IPS(A) 1.7/25% (2) | NEW(H) 1.8/30% (3) | CRY(A) 1.8/21% (2) | SUN(H) 1.6/26% (2) |
| NEW | SUN(H) 1.5/23% (2) | IPS(A) 1.6/21% (2) | BRE(A) 1.2/12% (4) | MCI(H) 1.3/16% (4) | NFO(H) 1.4/22% (3) | CHE(A) 1.2/17% (4) | MUN(A) 1.5/14% (3) | FUL(H) 1.5/26% (2) |
| CRY | AVL(A) 1.3/12% (3) | MUN(H) 2.0/15% (3) | SUN(A) 1.2/10% (3) | ARS(H) 1.0/11% (4) | BOU(H) 1.3/12% (3) | BRE(A) 1.2/8% (4) | CHE(H) 1.5/17% (4) | LIV(A) 1.0/7% (4) |
| EVE | FUL(H) 1.5/29% (2) | BHA(A) 1.1/12% (4) | NFO(A) 1.2/17% (2) | SUN(H) 1.5/25% (2) | MCI(H) 1.3/18% (4) | LEE(A) 1.0/18% (3) | AVL(H) 1.7/27% (3) | COV(A) 1.3/27% (2) |
| FUL | EVE(A) 1.2/22% (3) | BRE(H) 1.5/22% (3) | LEE(A) 1.0/19% (3) | BHA(H) 1.4/19% (4) | ARS(H) 0.9/19% (4) | NFO(A) 1.2/18% (2) | TOT(H) 1.2/32% (3) | NEW(A) 1.3/22% (3) |
| IPS | LEE(A) 0.9/11% (3) | NEW(H) 1.6/21% (3) | BHA(A) 1.0/7% (4) | BRE(H) 1.3/14% (3) | CHE(H) 1.4/19% (4) | ARS(A) 0.7/7% (5) | COV(H) 1.5/27% (2) | BOU(A) 0.9/8% (4) |
| COV | MUN(A) 1.3/14% (3) | AVL(H) 1.4/25% (3) | BOU(A) 0.8/11% (4) | CHE(H) 1.3/24% (4) | BRE(H) 1.2/19% (3) | LIV(A) 0.8/11% (4) | IPS(A) 1.3/22% (2) | EVE(H) 1.3/26% (3) |
| ★ TOT | ARS(H) 0.9/26% (4) | HUL(A) 1.2/35% (2) | LIV(A) 0.9/20% (4) | BOU(H) 1.2/27% (3) | BHA(H) 1.3/25% (4) | MCI(A) 1.0/18% (5) | FUL(A) 1.2/29% (3) | LEE(H) 1.2/33% (3) |
| ★ HUL | BOU(A) 0.8/12% (4) | TOT(H) 1.0/30% (3) | MCI(A) 0.8/11% (5) | LIV(H) 1.0/19% (4) | LEE(H) 1.0/24% (3) | SUN(A) 1.0/17% (3) | NFO(A) 1.0/16% (2) | ARS(H) 0.8/18% (4) |
