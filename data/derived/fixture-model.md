# Fixture model v0.2 — GW17–24

**Generated** 2026-12-19 15:13 UTC from mirror `2026-12-19T15:13:11Z`.
**Observed** 16 gameweek(s) — [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16]. With k=6 pseudo-matches, ratings are **27% prior / 73% data** for the 2 clubs on 16 matches, and **29% / 71%** for the 18 on 15. That weight shifts toward data every week.

League mean xG per team-match **1.52**; home 1.69 / away 1.36 at an assumed home advantage of ×1.25.

> **Read this as a first iteration, not an oracle.** The prior mapping and home advantage are assumptions to be
> refit around GW10. Ratings are mostly prior right now *by design* — that is what stops one bad afternoon
> becoming a permanent verdict. Fewest matches: ARS, AVL, BOU, BHA, CHE, COV, CRY, EVE, FUL, HUL, IPS, LEE, LIV, MCI, MUN, NFO, TOT, SUN on 15.

## Next 8 gameweeks

**xG / CS** = expected goals created and expected clean sheets over GW17–20, **summed** not averaged. **Att** is opponent-adjusted, with the *(raw)* unadjusted per-game figure beside it — the gap between them is how flattering the fixtures have been. **Def** is the xG a club concedes relative to average, so *lower is better*. Both are centred on 1.00. **G−xG** is finishing over/underperformance so far — not in the model, shown to see whether it is worth adding. ★ = Ben owns a player, per picks-latest.json = GW16 squad, the last FINISHED gameweek; it may not be the current squad. Pass --squad for the live one.

| Club | Att *(raw)* | Def | xG17–20 | CS17–20 | xG17–24 | CS17–24 | G−xG | Owned |
|---|---|---|---|---|---|---|---|---|
| ★ ARS | 1.25 *(1.19)* | 0.67 | **8.83** | 1.60 | 16.05 | 3.05 | -2.2 | Raya, Calafiori |
| ★ BHA | 1.22 *(1.25)* | 0.89 | **7.61** | 1.06 | 14.93 | 2.11 | -0.5 | De Cuyper, Groß |
| BRE | 1.14 *(1.10)* | 1.00 | **7.39** | 0.99 | 14.60 | 1.79 | +2.2 |  |
| ★ LIV | 1.16 *(1.21)* | 0.85 | **7.17** | 1.23 | 14.96 | 2.32 | -6.7 | Wirtz, Jacquet |
| ★ NFO | 1.07 *(1.06)* | 0.94 | **7.13** | 1.13 | 13.30 | 1.93 | -9.2 | Gibbs-White |
| CHE | 1.01 *(0.97)* | 0.99 | **7.02** | 1.11 | 13.20 | 1.96 | +7.8 |  |
| MUN | 1.08 *(1.20)* | 1.26 | **6.82** | 0.65 | 13.15 | 1.17 | -8.5 |  |
| ★ BOU | 1.14 *(1.20)* | 0.92 | **6.76** | 0.96 | 13.87 | 2.07 | -6.5 | Hill, Evanilson |
| ★ MCI | 1.26 *(1.31)* | 0.87 | **6.66** | 1.14 | 13.41 | 2.10 | +0.1 | Haaland |
| SUN | 0.98 *(0.90)* | 1.03 | **6.17** | 0.89 | 12.20 | 1.90 | -8.7 |  |
| ★ LEE | 1.01 *(0.95)* | 0.78 | **6.06** | 1.28 | 12.02 | 2.62 | -2.8 | Muharemović |
| EVE | 0.91 *(0.88)* | 1.04 | **5.45** | 0.83 | 11.11 | 1.73 | -3.1 |  |
| ★ AVL | 0.99 *(1.05)* | 1.03 | **5.35** | 0.78 | 12.34 | 1.74 | +3.0 | N.Jackson |
| ★ NEW | 0.87 *(0.82)* | 1.06 | **5.30** | 0.69 | 10.17 | 1.45 | +5.0 | Barnes |
| CRY | 0.88 *(0.89)* | 1.37 | **5.04** | 0.44 | 10.25 | 1.13 | -0.4 |  |
| ★ TOT | 0.87 *(0.88)* | 0.81 | **4.90** | 1.02 | 10.61 | 2.33 | -4.1 | Kudus |
| IPS | 0.77 *(0.75)* | 1.25 | **4.84** | 0.69 | 9.29 | 1.40 | +0.9 |  |
| FUL | 0.87 *(0.94)* | 1.05 | **4.62** | 0.79 | 9.75 | 1.54 | -6.4 |  |
| COV | 0.73 *(0.72)* | 1.17 | **4.54** | 0.68 | 9.17 | 1.43 | -0.4 |  |
| ★ HUL | 0.79 *(0.73)* | 1.03 | **4.29** | 0.78 | 9.30 | 1.64 | +4.2 | Tzolakis |

## The same fixtures, priced

Expected goals **for** the club, and its clean-sheet probability, fixture by fixture. FDR in brackets for comparison — note where they disagree.

| Club | GW17 | GW18 | GW19 | GW20 | GW21 | GW22 | GW23 | GW24 |
|---|---|---|---|---|---|---|---|---|
| ★ ARS | CRY(A) 2.3/37% (2) | FUL(A) 1.8/37% (2) | IPS(H) 2.6/50% (2) | BRE(H) 2.1/36% (3) | HUL(A) 1.7/41% (3) | NEW(H) 2.2/46% (3) | MCI(A) 1.5/24% (5) | LIV(H) 1.8/35% (4) |
| ★ BHA | FUL(A) 1.7/27% (2) | TOT(A) 1.3/27% (3) | MUN(H) 2.6/27% (2) | BOU(H) 1.9/25% (3) | BRE(A) 1.7/18% (4) | MCI(H) 1.8/22% (4) | NEW(A) 1.7/27% (3) | HUL(H) 2.1/38% (3) |
| BRE | IPS(A) 1.9/27% (2) | COV(A) 1.8/29% (2) | CRY(H) 2.6/30% (2) | ARS(A) 1.0/12% (5) | BHA(H) 1.7/19% (4) | EVE(A) 1.6/22% (3) | MUN(H) 2.4/23% (2) | NFO(A) 1.4/16% (3) |
| ★ LIV | HUL(A) 1.6/32% (3) | AVL(A) 1.6/24% (3) | COV(H) 2.3/43% (2) | SUN(A) 1.6/24% (3) | CRY(H) 2.7/36% (2) | MUN(A) 2.0/21% (3) | EVE(H) 2.1/35% (3) | ARS(A) 1.1/17% (5) |
| ★ NFO | MUN(A) 1.8/18% (3) | NEW(A) 1.5/25% (3) | FUL(H) 1.9/33% (2) | HUL(H) 1.9/37% (3) | MCI(A) 1.3/13% (5) | BOU(H) 1.7/23% (3) | CHE(A) 1.4/20% (4) | BRE(H) 1.8/24% (3) |
| CHE | COV(A) 1.6/29% (2) | IPS(A) 1.7/27% (2) | NEW(H) 1.8/31% (3) | CRY(A) 1.9/23% (2) | SUN(H) 1.8/27% (2) | LEE(A) 1.1/18% (4) | NFO(H) 1.6/24% (2) | MUN(A) 1.7/16% (3) |
| MUN | NFO(H) 1.7/16% (2) | SUN(H) 1.9/19% (2) | BHA(A) 1.3/7% (4) | NEW(H) 1.9/23% (3) | AVL(A) 1.5/12% (3) | LIV(H) 1.6/14% (4) | BRE(A) 1.5/9% (4) | CHE(H) 1.8/18% (3) |
| ★ BOU | TOT(A) 1.3/26% (3) | CRY(A) 2.1/25% (2) | AVL(H) 2.0/29% (3) | BHA(A) 1.4/15% (4) | IPS(H) 2.4/38% (2) | NFO(A) 1.5/19% (3) | FUL(H) 2.0/34% (2) | LEE(A) 1.2/21% (4) |
| ★ MCI | NEW(A) 1.8/28% (3) | EVE(A) 1.8/26% (3) | TOT(H) 1.7/36% (3) | LEE(A) 1.3/23% (4) | NFO(H) 2.0/28% (2) | BHA(A) 1.5/17% (4) | ARS(H) 1.4/23% (4) | FUL(A) 1.8/28% (2) |
| SUN | EVE(A) 1.4/21% (3) | MUN(A) 1.7/15% (3) | HUL(H) 1.7/33% (3) | LIV(H) 1.4/20% (4) | CHE(A) 1.3/17% (4) | COV(H) 1.9/36% (2) | TOT(A) 1.1/22% (3) | AVL(H) 1.7/25% (3) |
| ★ LEE | AVL(A) 1.4/27% (3) | HUL(A) 1.4/35% (3) | EVE(H) 1.8/38% (3) | MCI(H) 1.5/27% (4) | TOT(A) 1.1/32% (3) | CHE(H) 1.7/34% (3) | COV(A) 1.6/38% (2) | BOU(H) 1.6/30% (3) |
| EVE | SUN(H) 1.6/25% (2) | MCI(H) 1.3/17% (4) | LEE(A) 1.0/17% (4) | AVL(H) 1.6/25% (3) | COV(A) 1.4/27% (2) | BRE(H) 1.5/20% (3) | LIV(A) 1.1/13% (4) | NEW(H) 1.6/29% (3) |
| ★ AVL | LEE(H) 1.3/25% (3) | LIV(H) 1.4/20% (4) | BOU(A) 1.2/14% (3) | EVE(A) 1.4/20% (3) | MUN(H) 2.1/22% (2) | FUL(A) 1.4/22% (2) | IPS(H) 2.1/34% (2) | SUN(A) 1.4/18% (3) |
| ★ NEW | MCI(H) 1.3/16% (4) | NFO(H) 1.4/22% (2) | CHE(A) 1.2/16% (4) | MUN(A) 1.5/15% (3) | FUL(H) 1.5/29% (2) | ARS(A) 0.8/11% (5) | BHA(H) 1.3/17% (4) | EVE(A) 1.2/20% (3) |
| CRY | ARS(H) 1.0/10% (4) | BOU(H) 1.4/12% (3) | BRE(A) 1.2/7% (4) | CHE(H) 1.5/15% (3) | LIV(A) 1.0/7% (4) | TOT(H) 1.2/20% (3) | HUL(A) 1.2/16% (3) | COV(H) 1.8/26% (2) |
| ★ TOT | BOU(H) 1.3/28% (3) | BHA(H) 1.3/26% (4) | MCI(A) 1.0/18% (5) | FUL(A) 1.2/30% (2) | LEE(H) 1.1/33% (3) | CRY(A) 1.6/30% (2) | SUN(H) 1.5/34% (2) | IPS(A) 1.5/34% (2) |
| IPS | BRE(H) 1.3/15% (3) | CHE(H) 1.3/18% (3) | ARS(A) 0.7/7% (5) | COV(H) 1.5/29% (2) | BOU(A) 1.0/9% (3) | HUL(H) 1.3/26% (3) | AVL(A) 1.1/12% (3) | TOT(H) 1.1/23% (3) |
| FUL | BHA(H) 1.3/18% (4) | ARS(H) 1.0/17% (4) | NFO(A) 1.1/15% (3) | TOT(H) 1.2/29% (3) | NEW(A) 1.2/21% (3) | AVL(H) 1.5/25% (3) | BOU(A) 1.1/13% (3) | MCI(H) 1.3/17% (4) |
| COV | CHE(H) 1.2/20% (3) | BRE(H) 1.2/16% (3) | LIV(A) 0.8/10% (4) | IPS(A) 1.2/21% (2) | EVE(H) 1.3/24% (3) | SUN(A) 1.0/14% (3) | LEE(H) 1.0/20% (3) | CRY(A) 1.4/17% (2) |
| ★ HUL | LIV(H) 1.1/20% (4) | LEE(H) 1.0/25% (3) | SUN(A) 1.1/18% (3) | NFO(A) 1.0/16% (3) | ARS(H) 0.9/18% (4) | IPS(A) 1.3/26% (2) | CRY(H) 1.8/29% (2) | BHA(A) 1.0/12% (4) |
