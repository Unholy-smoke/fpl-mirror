# Fixture model v0.2 — GW17–24

**Generated** 2026-12-19 23:57 UTC from mirror `2026-12-19T23:56:35Z`.
**Observed** 16 gameweek(s) — [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16]. With k=6 pseudo-matches, ratings are **27% prior / 73% data** for the 10 clubs on 16 matches, and **29% / 71%** for the 10 on 15. That weight shifts toward data every week.

League mean xG per team-match **1.53**; home 1.70 / away 1.36 at an assumed home advantage of ×1.25.

> **Read this as a first iteration, not an oracle.** The prior mapping and home advantage are assumptions to be
> refit around GW10. Ratings are mostly prior right now *by design* — that is what stops one bad afternoon
> becoming a permanent verdict. Fewest matches: ARS, AVL, BHA, CHE, CRY, EVE, IPS, MUN, NFO, SUN on 15.

## Next 8 gameweeks

**xG / CS** = expected goals created and expected clean sheets over GW17–20, **summed** not averaged. **Att** is opponent-adjusted, with the *(raw)* unadjusted per-game figure beside it — the gap between them is how flattering the fixtures have been. **Def** is the xG a club concedes relative to average, so *lower is better*. Both are centred on 1.00. **G−xG** is finishing over/underperformance so far — not in the model, shown to see whether it is worth adding. ★ = Ben owns a player, per picks-latest.json = GW16 squad, the last FINISHED gameweek; it may not be the current squad. Pass --squad for the live one.

| Club | Att *(raw)* | Def | xG17–20 | CS17–20 | xG17–24 | CS17–24 | G−xG | Owned |
|---|---|---|---|---|---|---|---|---|
| ★ ARS | 1.25 *(1.19)* | 0.66 | **8.95** | 1.61 | 16.16 | 3.08 | -2.2 | Raya, Calafiori |
| ★ BHA | 1.22 *(1.24)* | 0.89 | **7.74** | 1.07 | 15.03 | 2.14 | -0.5 | De Cuyper, Groß |
| BRE | 1.14 *(1.10)* | 1.01 | **7.38** | 0.96 | 14.59 | 1.75 | +2.2 |  |
| ★ NFO | 1.07 *(1.06)* | 0.94 | **7.21** | 1.15 | 13.39 | 1.96 | -9.2 | Gibbs-White |
| ★ LIV | 1.16 *(1.20)* | 0.87 | **7.15** | 1.21 | 14.96 | 2.27 | -6.3 | Wirtz, Jacquet |
| CHE | 1.01 *(0.97)* | 0.99 | **6.98** | 1.10 | 13.10 | 1.94 | +7.8 |  |
| MUN | 1.08 *(1.20)* | 1.26 | **6.80** | 0.64 | 13.17 | 1.17 | -8.5 |  |
| ★ BOU | 1.13 *(1.20)* | 0.93 | **6.70** | 0.93 | 13.80 | 2.02 | -7.3 | Hill, Evanilson |
| ★ MCI | 1.25 *(1.31)* | 0.84 | **6.58** | 1.16 | 13.38 | 2.17 | +0.0 | Haaland |
| ★ LEE | 1.05 *(1.05)* | 0.75 | **6.31** | 1.34 | 12.57 | 2.72 | -3.7 | Muharemović |
| SUN | 0.98 *(0.90)* | 1.03 | **6.20** | 0.90 | 12.23 | 1.90 | -8.7 |  |
| ★ AVL | 0.99 *(1.05)* | 1.03 | **5.36** | 0.77 | 12.40 | 1.74 | +3.0 | N.Jackson |
| EVE | 0.90 *(0.88)* | 1.05 | **5.36** | 0.82 | 11.01 | 1.70 | -3.1 |  |
| ★ NEW | 0.88 *(0.83)* | 1.05 | **5.31** | 0.69 | 10.30 | 1.47 | +4.7 | Barnes |
| CRY | 0.88 *(0.89)* | 1.37 | **5.06** | 0.45 | 10.26 | 1.13 | -0.4 |  |
| ★ TOT | 0.88 *(0.88)* | 0.81 | **5.05** | 1.03 | 10.84 | 2.33 | -4.6 | Kudus |
| IPS | 0.77 *(0.75)* | 1.25 | **4.84** | 0.68 | 9.31 | 1.40 | +0.9 |  |
| COV | 0.74 *(0.72)* | 1.16 | **4.65** | 0.69 | 9.33 | 1.44 | -0.6 |  |
| FUL | 0.85 *(0.89)* | 1.10 | **4.47** | 0.72 | 9.43 | 1.42 | -6.8 |  |
| ★ HUL | 0.76 *(0.70)* | 1.02 | **4.14** | 0.77 | 8.99 | 1.63 | +4.9 | Tzolakis |

## The same fixtures, priced

Expected goals **for** the club, and its clean-sheet probability, fixture by fixture. FDR in brackets for comparison — note where they disagree.

| Club | GW17 | GW18 | GW19 | GW20 | GW21 | GW22 | GW23 | GW24 |
|---|---|---|---|---|---|---|---|---|
| ★ ARS | CRY(A) 2.3/37% (2) | FUL(A) 1.9/39% (2) | IPS(H) 2.6/50% (2) | BRE(H) 2.1/36% (3) | HUL(A) 1.7/42% (3) | NEW(H) 2.2/45% (3) | MCI(A) 1.4/24% (5) | LIV(H) 1.8/35% (4) |
| ★ BHA | FUL(A) 1.8/28% (2) | TOT(A) 1.4/26% (3) | MUN(H) 2.6/27% (2) | BOU(H) 1.9/26% (3) | BRE(A) 1.7/18% (4) | MCI(H) 1.7/22% (4) | NEW(A) 1.8/27% (3) | HUL(H) 2.1/40% (3) |
| BRE | IPS(A) 1.9/27% (2) | COV(A) 1.8/28% (2) | CRY(H) 2.6/30% (2) | ARS(A) 1.0/12% (5) | BHA(H) 1.7/19% (4) | EVE(A) 1.6/21% (3) | MUN(H) 2.4/23% (2) | NFO(A) 1.4/16% (3) |
| ★ NFO | MUN(A) 1.8/18% (3) | NEW(A) 1.5/25% (3) | FUL(H) 2.0/34% (2) | HUL(H) 1.9/38% (3) | MCI(A) 1.2/14% (5) | BOU(H) 1.7/24% (3) | CHE(A) 1.4/20% (4) | BRE(H) 1.8/24% (3) |
| ★ LIV | HUL(A) 1.6/32% (3) | AVL(A) 1.6/23% (3) | COV(H) 2.3/42% (2) | SUN(A) 1.6/24% (3) | CRY(H) 2.7/35% (2) | MUN(A) 2.0/20% (3) | EVE(H) 2.1/34% (3) | ARS(A) 1.0/16% (5) |
| CHE | COV(A) 1.6/29% (2) | IPS(A) 1.7/27% (2) | NEW(H) 1.8/31% (3) | CRY(A) 1.9/23% (2) | SUN(H) 1.8/27% (2) | LEE(A) 1.0/17% (4) | NFO(H) 1.6/24% (2) | MUN(A) 1.7/16% (3) |
| MUN | NFO(H) 1.7/16% (2) | SUN(H) 1.9/19% (2) | BHA(A) 1.3/7% (4) | NEW(H) 1.9/22% (3) | AVL(A) 1.5/12% (3) | LIV(H) 1.6/14% (4) | BRE(A) 1.5/9% (4) | CHE(H) 1.8/18% (3) |
| ★ BOU | TOT(A) 1.2/25% (3) | CRY(A) 2.1/25% (2) | AVL(H) 2.0/29% (3) | BHA(A) 1.4/14% (4) | IPS(H) 2.4/38% (2) | NFO(A) 1.4/18% (3) | FUL(H) 2.1/34% (2) | LEE(A) 1.2/19% (4) |
| ★ MCI | NEW(A) 1.8/29% (3) | EVE(A) 1.8/28% (3) | TOT(H) 1.7/37% (3) | LEE(A) 1.3/22% (4) | NFO(H) 2.0/30% (2) | BHA(A) 1.5/18% (4) | ARS(H) 1.4/24% (4) | FUL(A) 1.9/30% (2) |
| ★ LEE | AVL(A) 1.5/28% (3) | HUL(A) 1.5/38% (3) | EVE(H) 1.9/40% (3) | MCI(H) 1.5/28% (4) | TOT(A) 1.2/32% (3) | CHE(H) 1.8/36% (3) | COV(A) 1.7/39% (2) | BOU(H) 1.7/32% (3) |
| SUN | EVE(A) 1.4/21% (3) | MUN(A) 1.7/15% (3) | HUL(H) 1.7/34% (3) | LIV(H) 1.4/20% (4) | CHE(A) 1.3/17% (4) | COV(H) 1.9/36% (2) | TOT(A) 1.1/22% (3) | AVL(H) 1.7/25% (3) |
| ★ AVL | LEE(H) 1.3/23% (3) | LIV(H) 1.5/20% (4) | BOU(A) 1.2/14% (3) | EVE(A) 1.4/21% (3) | MUN(H) 2.1/22% (2) | FUL(A) 1.5/23% (2) | IPS(H) 2.1/34% (2) | SUN(A) 1.4/18% (3) |
| EVE | SUN(H) 1.6/25% (2) | MCI(H) 1.3/17% (4) | LEE(A) 0.9/15% (4) | AVL(H) 1.6/25% (3) | COV(A) 1.4/27% (2) | BRE(H) 1.5/20% (3) | LIV(A) 1.1/13% (4) | NEW(H) 1.6/29% (3) |
| ★ NEW | MCI(H) 1.2/17% (4) | NFO(H) 1.4/22% (2) | CHE(A) 1.2/16% (4) | MUN(A) 1.5/15% (3) | FUL(H) 1.6/30% (2) | ARS(A) 0.8/11% (5) | BHA(H) 1.3/17% (4) | EVE(A) 1.2/20% (3) |
| CRY | ARS(H) 1.0/10% (4) | BOU(H) 1.4/12% (3) | BRE(A) 1.2/7% (4) | CHE(H) 1.5/15% (3) | LIV(A) 1.0/7% (4) | TOT(H) 1.2/19% (3) | HUL(A) 1.2/17% (3) | COV(H) 1.7/25% (2) |
| ★ TOT | BOU(H) 1.4/29% (3) | BHA(H) 1.3/26% (4) | MCI(A) 1.0/18% (5) | FUL(A) 1.3/31% (2) | LEE(H) 1.1/31% (3) | CRY(A) 1.6/30% (2) | SUN(H) 1.5/34% (2) | IPS(A) 1.5/34% (2) |
| IPS | BRE(H) 1.3/15% (3) | CHE(H) 1.3/18% (3) | ARS(A) 0.7/7% (5) | COV(H) 1.5/28% (2) | BOU(A) 1.0/9% (3) | HUL(H) 1.3/27% (3) | AVL(A) 1.1/12% (3) | TOT(H) 1.1/22% (3) |
| COV | CHE(H) 1.2/20% (3) | BRE(H) 1.3/17% (3) | LIV(A) 0.9/10% (4) | IPS(A) 1.3/22% (2) | EVE(H) 1.3/24% (3) | SUN(A) 1.0/15% (3) | LEE(H) 0.9/19% (3) | CRY(A) 1.4/18% (2) |
| FUL | BHA(H) 1.3/16% (4) | ARS(H) 1.0/15% (4) | NFO(A) 1.1/14% (3) | TOT(H) 1.2/27% (3) | NEW(A) 1.2/19% (3) | AVL(H) 1.5/23% (3) | BOU(A) 1.1/12% (3) | MCI(H) 1.2/15% (4) |
| ★ HUL | LIV(H) 1.1/20% (4) | LEE(H) 1.0/23% (3) | SUN(A) 1.1/18% (3) | NFO(A) 1.0/16% (3) | ARS(H) 0.9/18% (4) | IPS(A) 1.3/26% (2) | CRY(H) 1.8/30% (2) | BHA(A) 0.9/12% (4) |
