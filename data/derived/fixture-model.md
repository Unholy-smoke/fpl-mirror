# Fixture model v0.2 — GW18–25

**Generated** 2026-12-27 18:27 UTC from mirror `2026-12-27T18:26:52Z`.
**Observed** 17 gameweek(s) — [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17]. With k=6 pseudo-matches, ratings are **26% prior / 74% data** for the 18 clubs on 17 matches, and **27% / 73%** for the 2 on 16. That weight shifts toward data every week.

League mean xG per team-match **1.53**; home 1.70 / away 1.36 at an assumed home advantage of ×1.25.

> **Read this as a first iteration, not an oracle.** The prior mapping and home advantage are assumptions to be
> refit around GW10. Ratings are mostly prior right now *by design* — that is what stops one bad afternoon
> becoming a permanent verdict. Fewest matches: ARS, CRY on 16.

## Next 8 gameweeks

**xG / CS** = expected goals created and expected clean sheets over GW18–21, **summed** not averaged. **Att** is opponent-adjusted, with the *(raw)* unadjusted per-game figure beside it — the gap between them is how flattering the fixtures have been. **Def** is the xG a club concedes relative to average, so *lower is better*. Both are centred on 1.00. **G−xG** is finishing over/underperformance so far — not in the model, shown to see whether it is worth adding. ★ = Ben owns a player, per picks-latest.json = GW17 squad, the last FINISHED gameweek; it may not be the current squad. Pass --squad for the live one.

| Club | Att *(raw)* | Def | xG18–21 | CS18–21 | xG18–25 | CS18–25 | G−xG | Owned |
|---|---|---|---|---|---|---|---|---|
| ★ LIV | 1.20 *(1.24)* | 0.88 | **8.40** | 1.23 | 15.62 | 2.25 | -8.2 | Jacquet, Wirtz |
| ★ ARS | 1.22 *(1.16)* | 0.72 | **8.27** | 1.54 | 15.70 | 2.87 | -0.4 | Raya, Havertz |
| ★ BHA | 1.28 *(1.36)* | 0.88 | **7.80** | 0.99 | 15.86 | 2.06 | +0.8 | De Cuyper, Groß |
| ★ BOU | 1.12 *(1.17)* | 0.93 | **7.59** | 1.04 | 13.80 | 1.97 | -8.3 | Hill |
| CHE | 1.01 *(0.99)* | 1.00 | **7.08** | 1.08 | 12.79 | 1.87 | +7.4 |  |
| ★ BRE | 1.11 *(1.07)* | 1.01 | **7.02** | 0.88 | 14.24 | 1.70 | +1.1 | Kayode |
| MUN | 1.12 *(1.19)* | 1.21 | **6.83** | 0.66 | 13.64 | 1.21 | -7.9 |  |
| ★ MCI | 1.27 *(1.32)* | 0.84 | **6.80** | 1.18 | 13.23 | 2.20 | -0.3 | Haaland |
| ★ NFO | 1.07 *(1.07)* | 0.90 | **6.75** | 1.16 | 13.38 | 2.18 | -10.9 | Gibbs-White |
| ★ AVL | 1.00 *(1.04)* | 1.00 | **6.26** | 0.78 | 12.87 | 1.79 | +3.9 | N.Jackson |
| SUN | 0.94 *(0.88)* | 1.01 | **5.92** | 0.86 | 11.78 | 1.95 | -6.9 |  |
| ★ LEE | 1.03 *(1.02)* | 0.76 | **5.91** | 1.36 | 12.40 | 2.72 | -4.5 | Muharemović |
| ★ NEW | 0.86 *(0.82)* | 1.06 | **5.57** | 0.81 | 10.40 | 1.52 | +4.8 | Barnes |
| EVE | 0.89 *(0.86)* | 1.05 | **5.09** | 0.82 | 10.40 | 1.66 | -4.3 |  |
| CRY | 0.87 *(0.87)* | 1.33 | **5.06** | 0.44 | 10.70 | 1.21 | +0.7 |  |
| ★ TOT | 0.87 *(0.88)* | 0.81 | **4.79** | 1.07 | 10.58 | 2.32 | -4.8 | Kudus |
| COV | 0.75 *(0.73)* | 1.17 | **4.76** | 0.72 | 9.22 | 1.39 | -1.0 |  |
| IPS | 0.79 *(0.76)* | 1.23 | **4.69** | 0.65 | 9.24 | 1.40 | -1.8 |  |
| FUL | 0.82 *(0.85)* | 1.15 | **4.32** | 0.72 | 9.18 | 1.37 | -7.1 |  |
| ★ HUL | 0.78 *(0.72)* | 1.06 | **4.01** | 0.73 | 9.37 | 1.62 | +4.2 | Tzolakis |

## The same fixtures, priced

Expected goals **for** the club, and its clean-sheet probability, fixture by fixture. FDR in brackets for comparison — note where they disagree.

| Club | GW18 | GW19 | GW20 | GW21 | GW22 | GW23 | GW24 | GW25 |
|---|---|---|---|---|---|---|---|---|
| ★ LIV | AVL(A) 1.6/22% (3) | COV(H) 2.4/41% (2) | SUN(A) 1.6/24% (3) | CRY(H) 2.7/35% (2) | MUN(A) 2.0/19% (3) | EVE(H) 2.2/35% (3) | ARS(A) 1.2/16% (5) | COV(A) 1.9/33% (2) |
| ★ ARS | FUL(A) 1.9/37% (2) | IPS(H) 2.5/46% (2) | BRE(H) 2.1/34% (3) | HUL(A) 1.7/38% (3) | NEW(H) 2.2/43% (3) | MCI(A) 1.4/21% (5) | LIV(H) 1.8/31% (4) | IPS(A) 2.0/38% (2) |
| ★ BHA | TOT(A) 1.4/27% (3) | MUN(H) 2.6/26% (2) | BOU(H) 2.0/26% (3) | BRE(A) 1.8/19% (4) | MCI(H) 1.8/22% (4) | NEW(A) 1.8/28% (3) | HUL(H) 2.3/39% (3) | MUN(A) 2.1/19% (3) |
| ★ BOU | CRY(A) 2.0/25% (2) | AVL(H) 1.9/28% (3) | BHA(A) 1.3/13% (4) | IPS(H) 2.3/37% (2) | NFO(A) 1.4/18% (3) | FUL(H) 2.2/35% (2) | LEE(A) 1.2/20% (4) | AVL(A) 1.5/20% (3) |
| CHE | IPS(A) 1.7/26% (2) | NEW(H) 1.8/31% (3) | CRY(A) 1.8/23% (2) | SUN(H) 1.7/28% (2) | LEE(A) 1.0/17% (4) | NFO(H) 1.5/23% (2) | MUN(A) 1.7/15% (3) | NEW(A) 1.5/23% (3) |
| ★ BRE | COV(A) 1.8/28% (2) | CRY(H) 2.5/31% (2) | ARS(A) 1.1/12% (5) | BHA(H) 1.7/17% (4) | EVE(A) 1.6/22% (3) | MUN(H) 2.3/21% (2) | NFO(A) 1.4/16% (3) | CRY(A) 2.0/23% (2) |
| MUN | SUN(H) 1.9/21% (2) | BHA(A) 1.3/7% (4) | NEW(H) 2.0/24% (3) | AVL(A) 1.5/13% (3) | LIV(H) 1.7/14% (4) | BRE(A) 1.5/10% (4) | CHE(H) 1.9/19% (3) | BHA(H) 1.7/12% (4) |
| ★ MCI | EVE(A) 1.8/28% (3) | TOT(H) 1.7/37% (3) | LEE(A) 1.3/23% (4) | NFO(H) 1.9/30% (2) | BHA(A) 1.5/16% (4) | ARS(H) 1.6/25% (4) | FUL(A) 2.0/31% (2) | TOT(A) 1.4/29% (3) |
| ★ NFO | NEW(A) 1.5/27% (3) | FUL(H) 2.1/37% (2) | HUL(H) 1.9/38% (3) | MCI(A) 1.2/14% (5) | BOU(H) 1.7/26% (3) | CHE(A) 1.4/21% (4) | BRE(H) 1.8/26% (3) | FUL(A) 1.7/29% (2) |
| ★ AVL | LIV(H) 1.5/19% (4) | BOU(A) 1.3/15% (3) | EVE(A) 1.4/22% (3) | MUN(H) 2.1/22% (2) | FUL(A) 1.6/25% (2) | IPS(H) 2.1/34% (2) | SUN(A) 1.4/20% (3) | BOU(H) 1.6/22% (3) |
| SUN | MUN(A) 1.5/15% (3) | HUL(H) 1.7/34% (3) | LIV(H) 1.4/19% (4) | CHE(A) 1.3/18% (4) | COV(H) 1.9/36% (2) | TOT(A) 1.0/22% (3) | AVL(H) 1.6/25% (3) | HUL(A) 1.4/26% (3) |
| ★ LEE | HUL(A) 1.5/36% (3) | EVE(H) 1.8/40% (3) | MCI(H) 1.5/27% (4) | TOT(A) 1.1/32% (3) | CHE(H) 1.7/35% (3) | COV(A) 1.6/38% (2) | BOU(H) 1.6/31% (3) | EVE(A) 1.5/32% (3) |
| ★ NEW | NFO(H) 1.3/21% (2) | CHE(A) 1.2/16% (4) | MUN(A) 1.4/13% (3) | FUL(H) 1.7/31% (2) | ARS(A) 0.8/11% (5) | BHA(H) 1.3/16% (4) | EVE(A) 1.2/20% (3) | CHE(H) 1.5/23% (3) |
| EVE | MCI(H) 1.3/16% (4) | LEE(A) 0.9/16% (4) | AVL(H) 1.5/24% (3) | COV(A) 1.4/26% (2) | BRE(H) 1.5/20% (3) | LIV(A) 1.1/12% (4) | NEW(H) 1.6/29% (3) | LEE(H) 1.1/23% (3) |
| CRY | BOU(H) 1.4/13% (3) | BRE(A) 1.2/8% (4) | CHE(H) 1.5/16% (3) | LIV(A) 1.0/7% (4) | TOT(H) 1.2/21% (3) | HUL(A) 1.2/17% (3) | COV(H) 1.7/26% (2) | BRE(H) 1.5/13% (3) |
| ★ TOT | BHA(H) 1.3/25% (4) | MCI(A) 1.0/18% (5) | FUL(A) 1.4/32% (2) | LEE(H) 1.1/32% (3) | CRY(A) 1.6/30% (2) | SUN(H) 1.5/36% (2) | IPS(A) 1.5/34% (2) | MCI(H) 1.2/25% (4) |
| COV | BRE(H) 1.3/17% (3) | LIV(A) 0.9/9% (4) | IPS(A) 1.2/21% (2) | EVE(H) 1.3/24% (3) | SUN(A) 1.0/15% (3) | LEE(H) 1.0/19% (3) | CRY(A) 1.4/18% (2) | LIV(H) 1.1/15% (4) |
| IPS | CHE(H) 1.3/18% (3) | ARS(A) 0.8/8% (5) | COV(H) 1.6/29% (2) | BOU(A) 1.0/10% (3) | HUL(H) 1.4/27% (3) | AVL(A) 1.1/12% (3) | TOT(H) 1.1/23% (3) | ARS(H) 1.0/13% (4) |
| FUL | ARS(H) 1.0/15% (4) | NFO(A) 1.0/12% (3) | TOT(H) 1.1/26% (3) | NEW(A) 1.2/19% (3) | AVL(H) 1.4/21% (3) | BOU(A) 1.0/11% (3) | MCI(H) 1.2/14% (4) | NFO(H) 1.3/19% (2) |
| ★ HUL | LEE(H) 1.0/23% (3) | SUN(A) 1.1/18% (3) | NFO(A) 1.0/15% (3) | ARS(H) 1.0/17% (4) | IPS(A) 1.3/24% (2) | CRY(H) 1.8/29% (2) | BHA(A) 0.9/10% (4) | SUN(H) 1.3/26% (2) |
