# Fixture model v0.2 — GW17–24

**Generated** 2026-12-21 19:32 UTC from mirror `2026-12-21T19:31:30Z`.
**Observed** 16 gameweek(s) — [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16]. With k=6 pseudo-matches, ratings are **27% prior / 73% data** for the 18 clubs on 16 matches, and **29% / 71%** for the 2 on 15. That weight shifts toward data every week.

League mean xG per team-match **1.53**; home 1.70 / away 1.36 at an assumed home advantage of ×1.25.

> **Read this as a first iteration, not an oracle.** The prior mapping and home advantage are assumptions to be
> refit around GW10. Ratings are mostly prior right now *by design* — that is what stops one bad afternoon
> becoming a permanent verdict. Fewest matches: AVL, CHE on 15.

## Next 8 gameweeks

**xG / CS** = expected goals created and expected clean sheets over GW17–20, **summed** not averaged. **Att** is opponent-adjusted, with the *(raw)* unadjusted per-game figure beside it — the gap between them is how flattering the fixtures have been. **Def** is the xG a club concedes relative to average, so *lower is better*. Both are centred on 1.00. **G−xG** is finishing over/underperformance so far — not in the model, shown to see whether it is worth adding. ★ = Ben owns a player, per picks-latest.json = GW16 squad, the last FINISHED gameweek; it may not be the current squad. Pass --squad for the live one.

| Club | Att *(raw)* | Def | xG17–20 | CS17–20 | xG17–24 | CS17–24 | G−xG | Owned |
|---|---|---|---|---|---|---|---|---|
| ★ ARS | 1.21 *(1.16)* | 0.72 | **8.69** | 1.49 | 15.74 | 2.84 | -0.4 | Raya, Calafiori |
| ★ BHA | 1.23 *(1.29)* | 0.91 | **7.77** | 1.01 | 15.15 | 2.04 | +0.3 | De Cuyper, Groß |
| BRE | 1.13 *(1.09)* | 1.01 | **7.39** | 0.96 | 14.58 | 1.72 | +2.2 |  |
| MUN | 1.16 *(1.24)* | 1.23 | **7.35** | 0.67 | 14.22 | 1.22 | -9.3 |  |
| ★ NFO | 1.09 *(1.10)* | 0.93 | **7.31** | 1.13 | 13.61 | 1.95 | -9.9 | Gibbs-White |
| ★ LIV | 1.16 *(1.19)* | 0.86 | **7.14** | 1.22 | 14.96 | 2.29 | -6.3 | Wirtz, Jacquet |
| CHE | 1.01 *(0.97)* | 0.99 | **6.94** | 1.09 | 13.00 | 1.91 | +7.8 |  |
| ★ BOU | 1.12 *(1.19)* | 0.93 | **6.64** | 0.93 | 13.73 | 2.00 | -7.3 | Hill, Evanilson |
| ★ MCI | 1.25 *(1.31)* | 0.84 | **6.64** | 1.15 | 13.60 | 2.16 | -0.1 | Haaland |
| ★ LEE | 1.05 *(1.05)* | 0.75 | **6.34** | 1.34 | 12.60 | 2.72 | -3.7 | Muharemović |
| SUN | 0.95 *(0.89)* | 1.01 | **6.02** | 0.90 | 11.89 | 1.91 | -7.8 |  |
| ★ AVL | 0.99 *(1.04)* | 1.02 | **5.39** | 0.78 | 12.40 | 1.73 | +3.0 | N.Jackson |
| EVE | 0.89 *(0.85)* | 1.06 | **5.26** | 0.80 | 10.83 | 1.66 | -2.9 |  |
| ★ NEW | 0.87 *(0.83)* | 1.05 | **5.26** | 0.66 | 10.35 | 1.45 | +4.7 | Barnes |
| CRY | 0.87 *(0.87)* | 1.33 | **5.09** | 0.48 | 10.22 | 1.19 | +0.7 |  |
| ★ TOT | 0.87 *(0.87)* | 0.81 | **5.06** | 1.03 | 10.77 | 2.32 | -4.5 | Kudus |
| IPS | 0.79 *(0.75)* | 1.25 | **5.03** | 0.68 | 9.60 | 1.39 | -0.5 |  |
| COV | 0.74 *(0.72)* | 1.16 | **4.66** | 0.68 | 9.32 | 1.45 | -0.6 |  |
| FUL | 0.85 *(0.89)* | 1.10 | **4.59** | 0.72 | 9.58 | 1.41 | -6.8 |  |
| ★ HUL | 0.77 *(0.70)* | 1.02 | **4.14** | 0.77 | 9.07 | 1.63 | +4.8 | Tzolakis |

## The same fixtures, priced

Expected goals **for** the club, and its clean-sheet probability, fixture by fixture. FDR in brackets for comparison — note where they disagree.

| Club | GW17 | GW18 | GW19 | GW20 | GW21 | GW22 | GW23 | GW24 |
|---|---|---|---|---|---|---|---|---|
| ★ ARS | CRY(A) 2.2/35% (2) | FUL(A) 1.8/35% (2) | IPS(H) 2.6/46% (2) | BRE(H) 2.1/33% (3) | HUL(A) 1.7/39% (3) | NEW(H) 2.2/43% (3) | MCI(A) 1.4/22% (5) | LIV(H) 1.8/32% (4) |
| ★ BHA | FUL(A) 1.9/27% (2) | TOT(A) 1.4/26% (3) | MUN(H) 2.6/24% (2) | BOU(H) 2.0/25% (3) | BRE(A) 1.7/17% (4) | MCI(H) 1.8/21% (4) | NEW(A) 1.8/26% (3) | HUL(H) 2.1/39% (3) |
| BRE | IPS(A) 1.9/26% (2) | COV(A) 1.8/28% (2) | CRY(H) 2.6/30% (2) | ARS(A) 1.1/12% (5) | BHA(H) 1.8/18% (4) | EVE(A) 1.6/22% (3) | MUN(H) 2.4/20% (2) | NFO(A) 1.4/15% (3) |
| MUN | NFO(H) 1.8/16% (2) | SUN(H) 2.0/20% (2) | BHA(A) 1.4/8% (4) | NEW(H) 2.1/23% (3) | AVL(A) 1.6/13% (3) | LIV(H) 1.7/14% (4) | BRE(A) 1.6/9% (4) | CHE(H) 2.0/18% (3) |
| ★ NFO | MUN(A) 1.8/16% (3) | NEW(A) 1.6/25% (3) | FUL(H) 2.0/34% (2) | HUL(H) 1.9/38% (3) | MCI(A) 1.2/14% (5) | BOU(H) 1.7/24% (3) | CHE(A) 1.5/20% (4) | BRE(H) 1.9/24% (3) |
| ★ LIV | HUL(A) 1.6/32% (3) | AVL(A) 1.6/23% (3) | COV(H) 2.3/42% (2) | SUN(A) 1.6/25% (3) | CRY(H) 2.6/36% (2) | MUN(A) 1.9/18% (3) | EVE(H) 2.1/35% (3) | ARS(A) 1.1/17% (5) |
| CHE | COV(A) 1.6/29% (2) | IPS(A) 1.7/26% (2) | NEW(H) 1.8/31% (3) | CRY(A) 1.8/23% (2) | SUN(H) 1.7/28% (2) | LEE(A) 1.0/17% (4) | NFO(H) 1.6/23% (2) | MUN(A) 1.7/14% (3) |
| ★ BOU | TOT(A) 1.2/25% (3) | CRY(A) 2.0/25% (2) | AVL(H) 2.0/29% (3) | BHA(A) 1.4/14% (4) | IPS(H) 2.4/37% (2) | NFO(A) 1.4/18% (3) | FUL(H) 2.1/34% (2) | LEE(A) 1.2/19% (4) |
| ★ MCI | NEW(A) 1.8/29% (3) | EVE(A) 1.8/28% (3) | TOT(H) 1.7/37% (3) | LEE(A) 1.3/22% (4) | NFO(H) 2.0/29% (2) | BHA(A) 1.6/17% (4) | ARS(H) 1.5/25% (4) | FUL(A) 1.9/30% (2) |
| ★ LEE | AVL(A) 1.5/28% (3) | HUL(A) 1.5/37% (3) | EVE(H) 1.9/40% (3) | MCI(H) 1.5/28% (4) | TOT(A) 1.2/33% (3) | CHE(H) 1.8/36% (3) | COV(A) 1.7/39% (2) | BOU(H) 1.7/32% (3) |
| SUN | EVE(A) 1.4/22% (3) | MUN(A) 1.6/14% (3) | HUL(H) 1.7/35% (3) | LIV(H) 1.4/20% (4) | CHE(A) 1.3/18% (4) | COV(H) 1.9/36% (2) | TOT(A) 1.1/22% (3) | AVL(H) 1.7/26% (3) |
| ★ AVL | LEE(H) 1.3/23% (3) | LIV(H) 1.4/20% (4) | BOU(A) 1.3/14% (3) | EVE(A) 1.4/21% (3) | MUN(H) 2.1/20% (2) | FUL(A) 1.5/23% (2) | IPS(H) 2.1/33% (2) | SUN(A) 1.4/19% (3) |
| EVE | SUN(H) 1.5/25% (2) | MCI(H) 1.3/16% (4) | LEE(A) 0.9/15% (4) | AVL(H) 1.6/24% (3) | COV(A) 1.4/26% (2) | BRE(H) 1.5/19% (3) | LIV(A) 1.0/12% (4) | NEW(H) 1.6/28% (3) |
| ★ NEW | MCI(H) 1.2/16% (4) | NFO(H) 1.4/21% (2) | CHE(A) 1.2/16% (4) | MUN(A) 1.5/12% (3) | FUL(H) 1.6/30% (2) | ARS(A) 0.9/11% (5) | BHA(H) 1.3/17% (4) | EVE(A) 1.3/20% (3) |
| CRY | ARS(H) 1.1/11% (4) | BOU(H) 1.4/13% (3) | BRE(A) 1.2/8% (4) | CHE(H) 1.5/16% (3) | LIV(A) 1.0/7% (4) | TOT(H) 1.2/20% (3) | HUL(A) 1.2/18% (3) | COV(H) 1.7/26% (2) |
| ★ TOT | BOU(H) 1.4/29% (3) | BHA(H) 1.4/25% (4) | MCI(A) 1.0/18% (5) | FUL(A) 1.3/31% (2) | LEE(H) 1.1/31% (3) | CRY(A) 1.6/30% (2) | SUN(H) 1.5/35% (2) | IPS(A) 1.5/33% (2) |
| IPS | BRE(H) 1.4/15% (3) | CHE(H) 1.3/18% (3) | ARS(A) 0.8/8% (5) | COV(H) 1.6/28% (2) | BOU(A) 1.0/9% (3) | HUL(H) 1.4/27% (3) | AVL(A) 1.1/12% (3) | TOT(H) 1.1/22% (3) |
| COV | CHE(H) 1.2/20% (3) | BRE(H) 1.3/17% (3) | LIV(A) 0.9/10% (4) | IPS(A) 1.3/21% (2) | EVE(H) 1.3/25% (3) | SUN(A) 1.0/15% (3) | LEE(H) 0.9/19% (3) | CRY(A) 1.3/18% (2) |
| FUL | BHA(H) 1.3/16% (4) | ARS(H) 1.0/16% (4) | NFO(A) 1.1/13% (3) | TOT(H) 1.2/27% (3) | NEW(A) 1.2/20% (3) | AVL(H) 1.5/23% (3) | BOU(A) 1.1/12% (3) | MCI(H) 1.2/15% (4) |
| ★ HUL | LIV(H) 1.1/20% (4) | LEE(H) 1.0/23% (3) | SUN(A) 1.1/19% (3) | NFO(A) 1.0/15% (3) | ARS(H) 0.9/18% (4) | IPS(A) 1.3/25% (2) | CRY(H) 1.7/30% (2) | BHA(A) 1.0/12% (4) |
