# Fixture model v0.2 — GW16–23

**Generated** 2026-12-14 01:24 UTC from mirror `2026-12-14T01:23:51Z`.
**Observed** 15 gameweek(s) — [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15]. With k=6 pseudo-matches, ratings are **29% prior / 71% data** for the 18 clubs on 15 matches, and **30% / 70%** for the 2 on 14. That weight shifts toward data every week.

League mean xG per team-match **1.53**; home 1.69 / away 1.36 at an assumed home advantage of ×1.25.

> **Read this as a first iteration, not an oracle.** The prior mapping and home advantage are assumptions to be
> refit around GW10. Ratings are mostly prior right now *by design* — that is what stops one bad afternoon
> becoming a permanent verdict. Fewest matches: HUL, TOT on 14.

## Next 8 gameweeks

**xG / CS** = expected goals created and expected clean sheets over GW16–19, **summed** not averaged. **Att** is opponent-adjusted, with the *(raw)* unadjusted per-game figure beside it — the gap between them is how flattering the fixtures have been. **Def** is the xG a club concedes relative to average, so *lower is better*. Both are centred on 1.00. **G−xG** is finishing over/underperformance so far — not in the model, shown to see whether it is worth adding. ★ = Ben owns a player, per picks-latest.json = GW15 squad, the last FINISHED gameweek; it may not be the current squad. Pass --squad for the live one.

| Club | Att *(raw)* | Def | xG16–19 | CS16–19 | xG16–23 | CS16–23 | G−xG | Owned |
|---|---|---|---|---|---|---|---|---|
| ★ ARS | 1.25 *(1.19)* | 0.67 | **9.34** | 1.60 | 16.93 | 3.08 | -2.2 | Raya, Calafiori |
| BRE | 1.16 *(1.11)* | 0.99 | **8.57** | 1.18 | 15.47 | 1.95 | +2.7 |  |
| ★ BHA | 1.22 *(1.25)* | 0.90 | **8.18** | 1.18 | 15.20 | 2.07 | -0.5 | De Cuyper, Groß |
| ★ BOU | 1.18 *(1.20)* | 0.88 | **7.91** | 1.28 | 15.44 | 2.39 | -6.5 | Evanilson, Hill |
| ★ MCI | 1.27 *(1.31)* | 0.86 | **7.58** | 1.34 | 14.06 | 2.27 | +0.1 | Haaland |
| ★ LIV | 1.16 *(1.21)* | 0.85 | **7.16** | 1.38 | 15.52 | 2.54 | -6.7 | Jacquet, Wirtz |
| SUN | 0.98 *(0.90)* | 1.02 | **7.05** | 1.01 | 12.80 | 1.97 | -8.7 |  |
| CHE | 1.02 *(0.97)* | 0.99 | **6.97** | 1.14 | 13.44 | 2.07 | +7.8 |  |
| ★ NFO | 1.04 *(1.06)* | 0.98 | **6.89** | 1.00 | 12.89 | 1.89 | -9.2 | Gibbs-White |
| ★ LEE | 0.97 *(0.95)* | 0.81 | **6.08** | 1.34 | 11.73 | 2.59 | -2.8 | Muharemović |
| MUN | 1.08 *(1.20)* | 1.26 | **5.97** | 0.50 | 12.46 | 1.07 | -8.5 |  |
| ★ AVL | 0.99 *(1.05)* | 1.03 | **5.32** | 0.75 | 12.28 | 1.72 | +3.0 | N.Jackson |
| EVE | 0.92 *(0.88)* | 1.04 | **5.15** | 0.76 | 10.81 | 1.61 | -3.1 |  |
| ★ NEW | 0.87 *(0.81)* | 1.07 | **5.03** | 0.66 | 10.08 | 1.34 | +2.4 | Barnes |
| CRY | 0.88 *(0.89)* | 1.37 | **4.71** | 0.38 | 9.65 | 0.98 | -0.4 |  |
| FUL | 0.92 *(0.94)* | 1.01 | **4.65** | 0.73 | 9.91 | 1.66 | -6.4 |  |
| ★ TOT | 0.85 *(0.87)* | 0.80 | **4.53** | 0.93 | 9.92 | 2.21 | -2.5 | Kudus |
| IPS | 0.78 *(0.75)* | 1.25 | **4.26** | 0.47 | 9.19 | 1.25 | +0.9 |  |
| COV | 0.73 *(0.72)* | 1.18 | **4.17** | 0.55 | 8.72 | 1.35 | -0.4 |  |
| ★ HUL | 0.74 *(0.72)* | 1.04 | **4.00** | 0.73 | 8.80 | 1.61 | +3.6 | Tzolakis |

## The same fixtures, priced

Expected goals **for** the club, and its clean-sheet probability, fixture by fixture. FDR in brackets for comparison — note where they disagree.

| Club | GW16 | GW17 | GW18 | GW19 | GW20 | GW21 | GW22 | GW23 |
|---|---|---|---|---|---|---|---|---|
| ★ ARS | MUN(H) 2.7/38% (3) | CRY(A) 2.3/37% (2) | FUL(A) 1.7/36% (3) | IPS(H) 2.6/50% (2) | BRE(H) 2.1/35% (3) | HUL(A) 1.8/43% (2) | NEW(H) 2.3/46% (3) | MCI(A) 1.5/24% (5) |
| BRE | NEW(H) 2.1/31% (3) | IPS(A) 2.0/27% (2) | COV(A) 1.8/29% (2) | CRY(H) 2.7/31% (2) | ARS(A) 1.0/12% (5) | BHA(H) 1.8/19% (4) | EVE(A) 1.6/21% (3) | MUN(H) 2.5/23% (3) |
| ★ BHA | IPS(H) 2.6/39% (2) | FUL(A) 1.7/25% (3) | TOT(A) 1.3/27% (3) | MUN(H) 2.6/27% (3) | BOU(H) 1.8/24% (3) | BRE(A) 1.6/17% (4) | MCI(H) 1.8/21% (4) | NEW(A) 1.8/27% (3) |
| ★ BOU | COV(H) 2.4/42% (2) | TOT(A) 1.3/28% (3) | CRY(A) 2.2/27% (2) | AVL(H) 2.1/31% (3) | BHA(A) 1.4/16% (4) | IPS(H) 2.5/40% (2) | NFO(A) 1.6/21% (2) | FUL(H) 2.0/34% (2) |
| ★ MCI | HUL(H) 2.2/42% (2) | NEW(A) 1.8/28% (3) | EVE(A) 1.8/26% (3) | TOT(H) 1.7/37% (3) | LEE(A) 1.4/24% (3) | NFO(H) 2.1/30% (3) | BHA(A) 1.5/17% (4) | ARS(H) 1.4/23% (4) |
| ★ LIV | TOT(H) 1.6/37% (3) | HUL(A) 1.6/34% (2) | AVL(A) 1.6/24% (3) | COV(H) 2.3/43% (2) | SUN(A) 1.6/24% (3) | CRY(H) 2.7/36% (2) | MUN(A) 2.0/21% (3) | EVE(H) 2.1/35% (3) |
| SUN | CRY(H) 2.3/29% (2) | EVE(A) 1.4/20% (3) | MUN(A) 1.7/15% (3) | HUL(H) 1.7/36% (2) | LIV(H) 1.4/20% (4) | CHE(A) 1.3/17% (4) | COV(H) 2.0/36% (2) | TOT(A) 1.1/23% (3) |
| CHE | AVL(H) 1.8/26% (3) | COV(A) 1.6/29% (2) | IPS(A) 1.7/27% (2) | NEW(H) 1.8/31% (3) | CRY(A) 1.9/23% (2) | SUN(H) 1.8/27% (2) | LEE(A) 1.1/20% (3) | NFO(H) 1.7/25% (3) |
| ★ NFO | EVE(H) 1.8/30% (3) | MUN(A) 1.8/17% (3) | NEW(A) 1.5/24% (3) | FUL(H) 1.8/30% (2) | HUL(H) 1.8/37% (2) | MCI(A) 1.2/12% (5) | BOU(H) 1.5/21% (3) | CHE(A) 1.4/19% (4) |
| ★ LEE | FUL(H) 1.7/36% (2) | AVL(A) 1.4/25% (3) | HUL(A) 1.4/36% (2) | EVE(H) 1.7/36% (3) | MCI(H) 1.4/25% (4) | TOT(A) 1.1/31% (3) | CHE(H) 1.6/32% (4) | COV(A) 1.5/36% (2) |
| MUN | ARS(A) 1.0/7% (5) | NFO(H) 1.8/17% (3) | SUN(H) 1.9/19% (2) | BHA(A) 1.3/7% (4) | NEW(H) 2.0/23% (3) | AVL(A) 1.5/12% (3) | LIV(H) 1.6/14% (4) | BRE(A) 1.5/8% (4) |
| ★ AVL | CHE(A) 1.3/17% (4) | LEE(H) 1.4/26% (3) | LIV(H) 1.4/20% (4) | BOU(A) 1.2/13% (4) | EVE(A) 1.4/20% (3) | MUN(H) 2.1/22% (3) | FUL(A) 1.4/20% (3) | IPS(H) 2.1/34% (2) |
| EVE | NFO(A) 1.2/16% (2) | SUN(H) 1.6/25% (2) | MCI(H) 1.3/17% (4) | LEE(A) 1.0/18% (3) | AVL(H) 1.6/25% (3) | COV(A) 1.5/28% (2) | BRE(H) 1.5/20% (3) | LIV(A) 1.1/13% (4) |
| ★ NEW | BRE(A) 1.2/12% (4) | MCI(H) 1.3/16% (4) | NFO(H) 1.4/22% (3) | CHE(A) 1.2/16% (4) | MUN(A) 1.5/14% (3) | FUL(H) 1.5/26% (2) | ARS(A) 0.8/10% (5) | BHA(H) 1.3/17% (4) |
| CRY | SUN(A) 1.2/10% (3) | ARS(H) 1.0/10% (4) | BOU(H) 1.3/11% (3) | BRE(A) 1.2/7% (4) | CHE(H) 1.5/15% (4) | LIV(A) 1.0/7% (4) | TOT(H) 1.2/21% (3) | HUL(A) 1.2/18% (2) |
| FUL | LEE(A) 1.0/19% (3) | BHA(H) 1.4/19% (4) | ARS(H) 1.0/18% (4) | NFO(A) 1.2/17% (2) | TOT(H) 1.2/31% (3) | NEW(A) 1.3/23% (3) | AVL(H) 1.6/26% (3) | BOU(A) 1.1/13% (4) |
| ★ TOT | LIV(A) 1.0/21% (4) | BOU(H) 1.3/28% (3) | BHA(H) 1.3/27% (4) | MCI(A) 1.0/18% (5) | FUL(A) 1.2/29% (3) | LEE(H) 1.2/35% (3) | CRY(A) 1.6/30% (2) | SUN(H) 1.5/35% (2) |
| IPS | BHA(A) 0.9/8% (4) | BRE(H) 1.3/14% (3) | CHE(H) 1.3/18% (4) | ARS(A) 0.7/7% (5) | COV(H) 1.6/29% (2) | BOU(A) 0.9/8% (4) | HUL(H) 1.4/29% (2) | AVL(A) 1.1/12% (3) |
| COV | BOU(A) 0.9/9% (4) | CHE(H) 1.2/20% (4) | BRE(H) 1.2/16% (3) | LIV(A) 0.8/10% (4) | IPS(A) 1.2/21% (2) | EVE(H) 1.3/23% (3) | SUN(A) 1.0/14% (3) | LEE(H) 1.0/21% (3) |
| ★ HUL | MCI(A) 0.9/11% (5) | LIV(H) 1.1/19% (4) | LEE(H) 1.0/25% (3) | SUN(A) 1.0/18% (3) | NFO(A) 1.0/16% (2) | ARS(H) 0.8/17% (4) | IPS(A) 1.3/25% (2) | CRY(H) 1.7/29% (2) |
