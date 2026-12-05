# Fixture model v0.2 — GW15–22

**Generated** 2026-12-05 18:28 UTC from mirror `2026-12-05T18:27:27Z`.
**Observed** 14 gameweek(s) — [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14]. With k=6 pseudo-matches, ratings are **30% prior / 70% data** for the 8 clubs on 14 matches, and **32% / 68%** for the 12 on 13. That weight shifts toward data every week.

League mean xG per team-match **1.49**; home 1.65 / away 1.32 at an assumed home advantage of ×1.25.

> **Read this as a first iteration, not an oracle.** The prior mapping and home advantage are assumptions to be
> refit around GW10. Ratings are mostly prior right now *by design* — that is what stops one bad afternoon
> becoming a permanent verdict. Fewest matches: ARS, BRE, BHA, COV, EVE, FUL, MCI, MUN, NEW, NFO, TOT, SUN on 13.

## Next 8 gameweeks

**xG / CS** = expected goals created and expected clean sheets over GW15–18, **summed** not averaged. **Att** is opponent-adjusted, with the *(raw)* unadjusted per-game figure beside it — the gap between them is how flattering the fixtures have been. **Def** is the xG a club concedes relative to average, so *lower is better*. Both are centred on 1.00. **G−xG** is finishing over/underperformance so far — not in the model, shown to see whether it is worth adding. ★ = Ben owns a player, per picks-latest.json = GW14 squad, the last FINISHED gameweek; it may not be the current squad. Pass --squad for the live one.

| Club | Att *(raw)* | Def | xG15–18 | CS15–18 | xG15–22 | CS15–22 | G−xG | Owned |
|---|---|---|---|---|---|---|---|---|
| ★ ARS | 1.23 *(1.17)* | 0.63 | **8.14** | 1.58 | 16.74 | 3.40 | -2.6 | Raya, Calafiori |
| ★ BHA | 1.26 *(1.29)* | 0.92 | **7.83** | 1.24 | 15.63 | 2.16 | +1.1 | De Cuyper, Groß |
| ★ MCI | 1.23 *(1.26)* | 0.84 | **7.69** | 1.32 | 14.15 | 2.47 | +1.7 | Haaland |
| BRE | 1.15 *(1.10)* | 0.97 | **7.26** | 1.12 | 14.11 | 2.01 | +3.7 |  |
| SUN | 1.00 *(0.90)* | 1.03 | **6.97** | 0.92 | 13.30 | 2.02 | -8.4 |  |
| ★ NFO | 1.03 *(1.06)* | 0.97 | **6.48** | 0.92 | 12.53 | 1.98 | -7.4 | Gibbs-White |
| ★ BOU | 1.16 *(1.24)* | 0.85 | **6.48** | 1.20 | 13.90 | 2.36 | -5.7 | Hill, Evanilson |
| MUN | 1.07 *(1.16)* | 1.29 | **6.37** | 0.58 | 12.71 | 1.13 | -7.5 |  |
| ★ LIV | 1.15 *(1.21)* | 0.86 | **6.30** | 1.31 | 14.53 | 2.55 | -4.2 | Wirtz, Jacquet |
| CHE | 1.02 *(1.00)* | 0.98 | **6.17** | 0.99 | 12.75 | 2.01 | +6.3 |  |
| ★ LEE | 0.98 *(0.99)* | 0.80 | **5.46** | 1.26 | 11.19 | 2.59 | -1.6 | Muharemović |
| ★ NEW | 0.90 *(0.84)* | 1.13 | **5.40** | 0.71 | 10.32 | 1.35 | +1.8 | Barnes |
| CRY | 0.89 *(0.88)* | 1.36 | **5.30** | 0.48 | 10.14 | 1.01 | -0.4 |  |
| ★ AVL | 0.95 *(0.99)* | 1.06 | **5.21** | 0.89 | 10.81 | 1.66 | +0.4 | N.Jackson |
| IPS | 0.81 *(0.78)* | 1.29 | **5.13** | 0.60 | 9.63 | 1.31 | +1.7 |  |
| EVE | 0.91 *(0.87)* | 1.04 | **5.08** | 0.72 | 10.43 | 1.66 | -2.8 |  |
| FUL | 0.90 *(0.92)* | 0.98 | **4.69** | 0.83 | 9.98 | 1.89 | -4.8 |  |
| COV | 0.75 *(0.74)* | 1.11 | **4.59** | 0.77 | 9.05 | 1.54 | +0.6 |  |
| ★ TOT | 0.83 *(0.88)* | 0.83 | **4.55** | 1.10 | 9.16 | 2.22 | -2.0 | Kudus |
| ★ HUL | 0.76 *(0.74)* | 1.06 | **3.95** | 0.88 | 8.02 | 1.65 | +3.5 | Tzolakis |

## The same fixtures, priced

Expected goals **for** the club, and its clean-sheet probability, fixture by fixture. FDR in brackets for comparison — note where they disagree.

| Club | GW15 | GW16 | GW17 | GW18 | GW19 | GW20 | GW21 | GW22 |
|---|---|---|---|---|---|---|---|---|
| ★ ARS | BOU(H) 1.7/38% (3) | MUN(H) 2.6/41% (3) | CRY(A) 2.2/39% (2) | FUL(A) 1.6/39% (3) | IPS(H) 2.6/51% (2) | BRE(H) 2.0/39% (3) | HUL(A) 1.7/46% (2) | NEW(H) 2.3/47% (3) |
| ★ BHA | EVE(H) 2.2/33% (3) | IPS(H) 2.7/37% (2) | FUL(A) 1.6/26% (3) | TOT(A) 1.4/28% (3) | MUN(H) 2.7/27% (3) | BOU(H) 1.8/24% (3) | BRE(A) 1.6/18% (4) | MCI(H) 1.7/22% (4) |
| ★ MCI | CHE(H) 2.0/32% (4) | HUL(H) 2.1/43% (2) | NEW(A) 1.8/29% (3) | EVE(A) 1.7/28% (3) | TOT(H) 1.7/40% (3) | LEE(A) 1.3/26% (3) | NFO(H) 2.0/32% (3) | BHA(A) 1.5/17% (4) |
| BRE | FUL(A) 1.5/24% (3) | NEW(H) 2.1/31% (3) | IPS(A) 2.0/27% (2) | COV(A) 1.7/30% (2) | CRY(H) 2.6/32% (2) | ARS(A) 1.0/14% (5) | BHA(H) 1.7/20% (4) | EVE(A) 1.6/23% (3) |
| SUN | NFO(H) 1.6/25% (3) | CRY(H) 2.3/30% (2) | EVE(A) 1.4/21% (3) | MUN(A) 1.7/16% (3) | HUL(H) 1.7/36% (2) | LIV(H) 1.4/21% (4) | CHE(A) 1.3/18% (4) | COV(H) 1.8/36% (2) |
| ★ NFO | SUN(A) 1.4/20% (3) | EVE(H) 1.8/31% (3) | MUN(A) 1.8/18% (3) | NEW(A) 1.5/23% (3) | FUL(H) 1.7/32% (2) | HUL(H) 1.8/38% (2) | MCI(A) 1.1/14% (5) | BOU(H) 1.4/22% (3) |
| ★ BOU | ARS(A) 1.0/18% (5) | COV(H) 2.1/43% (2) | TOT(A) 1.3/31% (3) | CRY(A) 2.1/29% (2) | AVL(H) 2.0/35% (3) | BHA(A) 1.4/17% (4) | IPS(H) 2.5/40% (2) | NFO(A) 1.5/24% (2) |
| MUN | CRY(A) 1.9/15% (2) | ARS(A) 0.9/7% (5) | NFO(H) 1.7/17% (3) | SUN(H) 1.8/18% (2) | BHA(A) 1.3/7% (4) | NEW(H) 2.0/21% (3) | AVL(A) 1.5/13% (3) | LIV(H) 1.5/14% (4) |
| ★ LIV | LEE(H) 1.5/33% (3) | TOT(H) 1.6/39% (3) | HUL(A) 1.6/34% (2) | AVL(A) 1.6/26% (3) | COV(H) 2.1/42% (2) | SUN(A) 1.6/24% (3) | CRY(H) 2.6/36% (2) | MUN(A) 2.0/22% (3) |
| CHE | MCI(A) 1.1/14% (5) | AVL(H) 1.8/29% (3) | COV(A) 1.5/29% (2) | IPS(A) 1.7/27% (2) | NEW(H) 1.9/31% (3) | CRY(A) 1.8/23% (2) | SUN(H) 1.7/27% (2) | LEE(A) 1.1/20% (3) |
| ★ LEE | LIV(A) 1.1/22% (4) | FUL(H) 1.6/39% (2) | AVL(A) 1.4/29% (3) | HUL(A) 1.4/37% (2) | EVE(H) 1.7/38% (3) | MCI(H) 1.4/27% (4) | TOT(A) 1.1/33% (3) | CHE(H) 1.6/34% (4) |
| ★ NEW | IPS(A) 1.5/22% (2) | BRE(A) 1.2/12% (4) | MCI(H) 1.3/16% (4) | NFO(H) 1.5/21% (3) | CHE(A) 1.2/15% (4) | MUN(A) 1.5/13% (3) | FUL(H) 1.5/26% (2) | ARS(A) 0.8/10% (5) |
| CRY | MUN(H) 1.9/14% (3) | SUN(A) 1.2/10% (3) | ARS(H) 0.9/11% (4) | BOU(H) 1.3/12% (3) | BRE(A) 1.1/8% (4) | CHE(H) 1.5/16% (4) | LIV(A) 1.0/7% (4) | TOT(H) 1.2/22% (3) |
| ★ AVL | COV(A) 1.4/27% (2) | CHE(A) 1.2/17% (4) | LEE(H) 1.2/25% (3) | LIV(H) 1.3/20% (4) | BOU(A) 1.1/13% (4) | EVE(A) 1.3/20% (3) | MUN(H) 2.0/22% (3) | FUL(A) 1.2/21% (3) |
| IPS | NEW(H) 1.5/21% (3) | BHA(A) 1.0/7% (4) | BRE(H) 1.3/14% (3) | CHE(H) 1.3/17% (4) | ARS(A) 0.7/7% (5) | COV(H) 1.5/28% (2) | BOU(A) 0.9/8% (4) | HUL(H) 1.4/28% (2) |
| EVE | BHA(A) 1.1/12% (4) | NFO(A) 1.2/17% (2) | SUN(H) 1.5/25% (2) | MCI(H) 1.3/18% (4) | LEE(A) 1.0/18% (3) | AVL(H) 1.6/27% (3) | COV(A) 1.3/27% (2) | BRE(H) 1.5/21% (3) |
| FUL | BRE(H) 1.4/23% (3) | LEE(A) 0.9/20% (3) | BHA(H) 1.4/20% (4) | ARS(H) 0.9/20% (4) | NFO(A) 1.2/19% (2) | TOT(H) 1.2/34% (3) | NEW(A) 1.3/23% (3) | AVL(H) 1.6/30% (3) |
| COV | AVL(H) 1.3/25% (3) | BOU(A) 0.8/12% (4) | CHE(H) 1.2/22% (4) | BRE(H) 1.2/19% (3) | LIV(A) 0.9/12% (4) | IPS(A) 1.3/22% (2) | EVE(H) 1.3/26% (3) | SUN(A) 1.0/16% (3) |
| ★ TOT | HUL(A) 1.2/36% (2) | LIV(A) 0.9/21% (4) | BOU(H) 1.2/28% (3) | BHA(H) 1.3/25% (4) | MCI(A) 0.9/19% (5) | FUL(A) 1.1/29% (3) | LEE(H) 1.1/34% (3) | CRY(A) 1.5/30% (2) |
| ★ HUL | TOT(H) 1.0/31% (3) | MCI(A) 0.8/12% (5) | LIV(H) 1.1/20% (4) | LEE(H) 1.0/25% (3) | SUN(A) 1.0/17% (3) | NFO(A) 1.0/17% (2) | ARS(H) 0.8/18% (4) | IPS(A) 1.3/24% (2) |
