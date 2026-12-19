# Fixture model v0.2 — GW16–23

**Generated** 2026-12-19 06:09 UTC from mirror `2026-12-19T06:08:54Z`.
**Observed** 15 gameweek(s) — [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15]. With k=6 pseudo-matches, ratings are **29% prior / 71% data** for all 20 clubs on 15 matches. That weight shifts toward data every week.

League mean xG per team-match **1.53**; home 1.69 / away 1.36 at an assumed home advantage of ×1.25.

> **Read this as a first iteration, not an oracle.** The prior mapping and home advantage are assumptions to be
> refit around GW10. Ratings are mostly prior right now *by design* — that is what stops one bad afternoon
> becoming a permanent verdict.

## Next 8 gameweeks

**xG / CS** = expected goals created and expected clean sheets over GW16–19, **summed** not averaged. **Att** is opponent-adjusted, with the *(raw)* unadjusted per-game figure beside it — the gap between them is how flattering the fixtures have been. **Def** is the xG a club concedes relative to average, so *lower is better*. Both are centred on 1.00. **G−xG** is finishing over/underperformance so far — not in the model, shown to see whether it is worth adding. ★ = Ben owns a player, per picks-latest.json = GW15 squad, the last FINISHED gameweek; it may not be the current squad. Pass --squad for the live one.

| Club | Att *(raw)* | Def | xG16–19 | CS16–19 | xG16–23 | CS16–23 | G−xG | Owned |
|---|---|---|---|---|---|---|---|---|
| ★ ARS | 1.25 *(1.19)* | 0.67 | **9.39** | 1.62 | 16.94 | 3.08 | -2.2 | Raya, Calafiori |
| BRE | 1.15 *(1.11)* | 0.99 | **8.53** | 1.19 | 15.40 | 1.96 | +2.7 |  |
| ★ BHA | 1.22 *(1.25)* | 0.89 | **8.29** | 1.20 | 15.39 | 2.12 | -0.5 | De Cuyper, Groß |
| ★ BOU | 1.14 *(1.20)* | 0.92 | **7.65** | 1.21 | 14.94 | 2.27 | -6.5 | Evanilson, Hill |
| ★ MCI | 1.26 *(1.31)* | 0.86 | **7.55** | 1.31 | 13.83 | 2.22 | +0.1 | Haaland |
| ★ NFO | 1.07 *(1.06)* | 0.94 | **7.19** | 1.08 | 13.41 | 2.02 | -9.2 | Gibbs-White |
| ★ LIV | 1.16 *(1.21)* | 0.85 | **7.14** | 1.36 | 15.50 | 2.52 | -6.7 | Jacquet, Wirtz |
| SUN | 0.98 *(0.90)* | 1.03 | **7.02** | 0.99 | 12.76 | 1.94 | -8.7 |  |
| CHE | 1.01 *(0.97)* | 0.99 | **6.94** | 1.15 | 13.26 | 2.07 | +7.8 |  |
| ★ LEE | 1.01 *(0.95)* | 0.78 | **6.37** | 1.41 | 12.24 | 2.73 | -2.8 | Muharemović |
| MUN | 1.08 *(1.20)* | 1.26 | **5.87** | 0.49 | 12.33 | 1.06 | -8.5 |  |
| ★ AVL | 0.99 *(1.05)* | 1.03 | **5.28** | 0.75 | 12.28 | 1.73 | +3.0 | N.Jackson |
| EVE | 0.91 *(0.88)* | 1.04 | **5.02** | 0.74 | 10.62 | 1.58 | -3.1 |  |
| ★ NEW | 0.86 *(0.81)* | 1.07 | **4.95** | 0.66 | 10.04 | 1.36 | +2.4 | Barnes |
| CRY | 0.88 *(0.89)* | 1.37 | **4.78** | 0.39 | 9.71 | 0.97 | -0.4 |  |
| ★ TOT | 0.86 *(0.88)* | 0.81 | **4.67** | 0.92 | 10.14 | 2.19 | -4.1 | Kudus |
| FUL | 0.87 *(0.94)* | 1.05 | **4.33** | 0.66 | 9.41 | 1.55 | -6.4 |  |
| IPS | 0.77 *(0.75)* | 1.25 | **4.23** | 0.47 | 9.15 | 1.24 | +0.9 |  |
| ★ HUL | 0.79 *(0.73)* | 1.03 | **4.21** | 0.74 | 9.27 | 1.63 | +4.2 | Tzolakis |
| COV | 0.73 *(0.72)* | 1.17 | **4.20** | 0.56 | 8.70 | 1.36 | -0.4 |  |

## The same fixtures, priced

Expected goals **for** the club, and its clean-sheet probability, fixture by fixture. FDR in brackets for comparison — note where they disagree.

| Club | GW16 | GW17 | GW18 | GW19 | GW20 | GW21 | GW22 | GW23 |
|---|---|---|---|---|---|---|---|---|
| ★ ARS | MUN(H) 2.7/38% (2) | CRY(A) 2.3/37% (2) | FUL(A) 1.8/37% (2) | IPS(H) 2.6/50% (2) | BRE(H) 2.1/35% (3) | HUL(A) 1.7/41% (3) | NEW(H) 2.3/46% (3) | MCI(A) 1.5/24% (5) |
| BRE | NEW(H) 2.1/31% (3) | IPS(A) 1.9/27% (2) | COV(A) 1.8/29% (2) | CRY(H) 2.7/31% (2) | ARS(A) 1.0/12% (5) | BHA(H) 1.7/19% (4) | EVE(A) 1.6/22% (3) | MUN(H) 2.5/23% (2) |
| ★ BHA | IPS(H) 2.6/39% (2) | FUL(A) 1.7/27% (2) | TOT(A) 1.3/27% (3) | MUN(H) 2.6/27% (2) | BOU(H) 1.9/25% (3) | BRE(A) 1.6/18% (4) | MCI(H) 1.8/22% (4) | NEW(A) 1.8/27% (3) |
| ★ BOU | COV(H) 2.3/40% (2) | TOT(A) 1.3/26% (3) | CRY(A) 2.1/25% (2) | AVL(H) 2.0/29% (3) | BHA(A) 1.4/15% (4) | IPS(H) 2.4/38% (2) | NFO(A) 1.5/19% (3) | FUL(H) 2.0/34% (2) |
| ★ MCI | HUL(H) 2.2/40% (3) | NEW(A) 1.8/28% (3) | EVE(A) 1.8/26% (3) | TOT(H) 1.7/36% (3) | LEE(A) 1.3/23% (4) | NFO(H) 2.0/28% (2) | BHA(A) 1.5/17% (4) | ARS(H) 1.4/23% (4) |
| ★ NFO | EVE(H) 1.9/32% (3) | MUN(A) 1.8/18% (3) | NEW(A) 1.6/25% (3) | FUL(H) 1.9/33% (2) | HUL(H) 1.9/37% (3) | MCI(A) 1.3/13% (5) | BOU(H) 1.7/23% (3) | CHE(A) 1.4/20% (4) |
| ★ LIV | TOT(H) 1.6/37% (3) | HUL(A) 1.6/32% (3) | AVL(A) 1.6/24% (3) | COV(H) 2.3/43% (2) | SUN(A) 1.6/24% (3) | CRY(H) 2.7/36% (2) | MUN(A) 2.0/21% (3) | EVE(H) 2.1/35% (3) |
| SUN | CRY(H) 2.3/29% (2) | EVE(A) 1.4/21% (3) | MUN(A) 1.7/15% (3) | HUL(H) 1.7/33% (3) | LIV(H) 1.4/20% (4) | CHE(A) 1.3/17% (4) | COV(H) 1.9/36% (2) | TOT(A) 1.1/22% (3) |
| CHE | AVL(H) 1.8/27% (3) | COV(A) 1.6/29% (2) | IPS(A) 1.7/27% (2) | NEW(H) 1.8/31% (3) | CRY(A) 1.9/23% (2) | SUN(H) 1.8/27% (2) | LEE(A) 1.1/19% (4) | NFO(H) 1.6/24% (2) |
| ★ LEE | FUL(H) 1.8/40% (2) | AVL(A) 1.4/27% (3) | HUL(A) 1.4/35% (3) | EVE(H) 1.8/39% (3) | MCI(H) 1.5/27% (4) | TOT(A) 1.1/32% (3) | CHE(H) 1.7/34% (3) | COV(A) 1.6/38% (2) |
| MUN | ARS(A) 1.0/7% (5) | NFO(H) 1.7/16% (2) | SUN(H) 1.9/19% (2) | BHA(A) 1.3/7% (4) | NEW(H) 2.0/23% (3) | AVL(A) 1.5/12% (3) | LIV(H) 1.6/14% (4) | BRE(A) 1.4/9% (4) |
| ★ AVL | CHE(A) 1.3/17% (4) | LEE(H) 1.3/25% (3) | LIV(H) 1.4/20% (4) | BOU(A) 1.2/14% (3) | EVE(A) 1.4/21% (3) | MUN(H) 2.1/22% (2) | FUL(A) 1.4/22% (2) | IPS(H) 2.1/34% (2) |
| EVE | NFO(A) 1.2/15% (3) | SUN(H) 1.6/25% (2) | MCI(H) 1.3/17% (4) | LEE(A) 1.0/17% (4) | AVL(H) 1.6/25% (3) | COV(A) 1.4/27% (2) | BRE(H) 1.5/20% (3) | LIV(A) 1.0/13% (4) |
| ★ NEW | BRE(A) 1.2/12% (4) | MCI(H) 1.3/16% (4) | NFO(H) 1.4/21% (2) | CHE(A) 1.2/16% (4) | MUN(A) 1.5/14% (3) | FUL(H) 1.5/28% (2) | ARS(A) 0.8/10% (5) | BHA(H) 1.3/17% (4) |
| CRY | SUN(A) 1.2/10% (3) | ARS(H) 1.0/10% (4) | BOU(H) 1.4/12% (3) | BRE(A) 1.2/7% (4) | CHE(H) 1.5/15% (3) | LIV(A) 1.0/7% (4) | TOT(H) 1.2/20% (3) | HUL(A) 1.2/16% (3) |
| ★ TOT | LIV(A) 1.0/20% (4) | BOU(H) 1.3/28% (3) | BHA(H) 1.3/26% (4) | MCI(A) 1.0/18% (5) | FUL(A) 1.2/30% (2) | LEE(H) 1.1/33% (3) | CRY(A) 1.6/30% (2) | SUN(H) 1.5/34% (2) |
| FUL | LEE(A) 0.9/17% (4) | BHA(H) 1.3/18% (4) | ARS(H) 1.0/17% (4) | NFO(A) 1.1/15% (3) | TOT(H) 1.2/29% (3) | NEW(A) 1.3/22% (3) | AVL(H) 1.5/25% (3) | BOU(A) 1.1/13% (3) |
| IPS | BHA(A) 0.9/8% (4) | BRE(H) 1.3/14% (3) | CHE(H) 1.3/18% (3) | ARS(A) 0.7/7% (5) | COV(H) 1.5/29% (2) | BOU(A) 1.0/9% (3) | HUL(H) 1.3/26% (3) | AVL(A) 1.1/12% (3) |
| ★ HUL | MCI(A) 0.9/11% (5) | LIV(H) 1.1/20% (4) | LEE(H) 1.0/25% (3) | SUN(A) 1.1/18% (3) | NFO(A) 1.0/16% (3) | ARS(H) 0.9/18% (4) | IPS(A) 1.3/26% (2) | CRY(H) 1.8/29% (2) |
| COV | BOU(A) 0.9/10% (3) | CHE(H) 1.2/20% (3) | BRE(H) 1.2/16% (3) | LIV(A) 0.8/10% (4) | IPS(A) 1.2/21% (2) | EVE(H) 1.3/24% (3) | SUN(A) 1.0/14% (3) | LEE(H) 1.0/20% (3) |
