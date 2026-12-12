# Fixture model v0.2 — GW16–23

**Generated** 2026-12-12 18:58 UTC from mirror `2026-12-12T18:57:58Z`.
**Observed** 15 gameweek(s) — [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15]. With k=6 pseudo-matches, ratings are **29% prior / 71% data** for the 6 clubs on 15 matches, and **30% / 70%** for the 14 on 14. That weight shifts toward data every week.

League mean xG per team-match **1.50**; home 1.66 / away 1.33 at an assumed home advantage of ×1.25.

> **Read this as a first iteration, not an oracle.** The prior mapping and home advantage are assumptions to be
> refit around GW10. Ratings are mostly prior right now *by design* — that is what stops one bad afternoon
> becoming a permanent verdict. Fewest matches: ARS, AVL, BOU, BHA, CHE, COV, CRY, EVE, HUL, MCI, MUN, NFO, TOT, SUN on 14.

## Next 8 gameweeks

**xG / CS** = expected goals created and expected clean sheets over GW16–19, **summed** not averaged. **Att** is opponent-adjusted, with the *(raw)* unadjusted per-game figure beside it — the gap between them is how flattering the fixtures have been. **Def** is the xG a club concedes relative to average, so *lower is better*. Both are centred on 1.00. **G−xG** is finishing over/underperformance so far — not in the model, shown to see whether it is worth adding. ★ = Ben owns a player, per picks-latest.json = GW15 squad, the last FINISHED gameweek; it may not be the current squad. Pass --squad for the live one.

| Club | Att *(raw)* | Def | xG16–19 | CS16–19 | xG16–23 | CS16–23 | G−xG | Owned |
|---|---|---|---|---|---|---|---|---|
| ★ ARS | 1.20 *(1.12)* | 0.65 | **8.85** | 1.65 | 16.08 | 3.18 | -2.5 | Raya, Calafiori |
| BRE | 1.17 *(1.13)* | 1.01 | **8.46** | 1.15 | 15.40 | 1.91 | +2.6 |  |
| ★ BHA | 1.24 *(1.26)* | 0.92 | **8.28** | 1.15 | 15.27 | 2.03 | -0.4 | De Cuyper, Groß |
| ★ BOU | 1.16 *(1.23)* | 0.84 | **7.51** | 1.37 | 14.82 | 2.55 | -5.7 | Evanilson, Hill |
| ★ MCI | 1.25 *(1.27)* | 0.86 | **7.44** | 1.34 | 13.72 | 2.32 | +0.3 | Haaland |
| ★ LIV | 1.18 *(1.23)* | 0.86 | **7.06** | 1.40 | 15.36 | 2.56 | -6.6 | Jacquet, Wirtz |
| SUN | 0.97 *(0.88)* | 1.01 | **6.91** | 1.03 | 12.43 | 2.01 | -8.4 |  |
| CHE | 1.01 *(0.99)* | 0.98 | **6.81** | 1.19 | 13.08 | 2.17 | +6.3 |  |
| ★ NFO | 1.03 *(1.06)* | 0.97 | **6.80** | 1.02 | 12.56 | 1.96 | -9.1 | Gibbs-White |
| ★ LEE | 0.98 *(0.97)* | 0.82 | **6.13** | 1.35 | 11.64 | 2.61 | -2.7 | Muharemović |
| MUN | 1.07 *(1.18)* | 1.27 | **5.78** | 0.52 | 12.20 | 1.10 | -6.7 |  |
| EVE | 0.94 *(0.92)* | 1.05 | **5.19** | 0.77 | 10.92 | 1.63 | -3.4 |  |
| ★ NEW | 0.88 *(0.83)* | 1.08 | **4.99** | 0.67 | 10.08 | 1.36 | +2.4 | Barnes |
| ★ AVL | 0.94 *(0.99)* | 1.05 | **4.92** | 0.75 | 11.51 | 1.69 | +0.3 | N.Jackson |
| FUL | 0.93 *(0.96)* | 1.02 | **4.65** | 0.74 | 9.91 | 1.69 | -6.6 |  |
| CRY | 0.89 *(0.88)* | 1.36 | **4.61** | 0.42 | 9.52 | 1.05 | -0.5 |  |
| ★ TOT | 0.86 *(0.88)* | 0.81 | **4.49** | 0.94 | 9.85 | 2.23 | -2.5 | Kudus |
| IPS | 0.79 *(0.76)* | 1.26 | **4.27** | 0.48 | 9.12 | 1.27 | +0.8 |  |
| COV | 0.75 *(0.74)* | 1.12 | **4.17** | 0.62 | 8.77 | 1.49 | +0.5 |  |
| ★ HUL | 0.75 *(0.74)* | 1.05 | **3.97** | 0.74 | 8.71 | 1.63 | +3.6 | Tzolakis |

## The same fixtures, priced

Expected goals **for** the club, and its clean-sheet probability, fixture by fixture. FDR in brackets for comparison — note where they disagree.

| Club | GW16 | GW17 | GW18 | GW19 | GW20 | GW21 | GW22 | GW23 |
|---|---|---|---|---|---|---|---|---|
| ★ ARS | MUN(H) 2.5/40% (3) | CRY(A) 2.2/38% (2) | FUL(A) 1.6/37% (3) | IPS(H) 2.5/50% (2) | BRE(H) 2.0/36% (3) | HUL(A) 1.7/44% (2) | NEW(H) 2.2/47% (3) | MCI(A) 1.4/26% (5) |
| BRE | NEW(H) 2.1/31% (3) | IPS(A) 2.0/26% (2) | COV(A) 1.7/28% (2) | CRY(H) 2.6/30% (2) | ARS(A) 1.0/13% (5) | BHA(H) 1.8/19% (4) | EVE(A) 1.6/20% (3) | MUN(H) 2.5/23% (3) |
| ★ BHA | IPS(H) 2.6/38% (2) | FUL(A) 1.7/24% (3) | TOT(A) 1.3/27% (3) | MUN(H) 2.6/27% (3) | BOU(H) 1.7/24% (3) | BRE(A) 1.7/17% (4) | MCI(H) 1.8/21% (4) | NEW(A) 1.8/26% (3) |
| ★ BOU | COV(H) 2.2/43% (2) | TOT(A) 1.2/30% (3) | CRY(A) 2.1/29% (2) | AVL(H) 2.0/35% (3) | BHA(A) 1.4/18% (4) | IPS(H) 2.4/41% (2) | NFO(A) 1.5/24% (2) | FUL(H) 2.0/35% (2) |
| ★ MCI | HUL(H) 2.2/42% (2) | NEW(A) 1.8/29% (3) | EVE(A) 1.8/26% (3) | TOT(H) 1.7/37% (3) | LEE(A) 1.4/25% (3) | NFO(H) 2.0/31% (3) | BHA(A) 1.5/17% (4) | ARS(H) 1.4/25% (4) |
| ★ LIV | TOT(H) 1.6/37% (3) | HUL(A) 1.6/34% (2) | AVL(A) 1.6/26% (3) | COV(H) 2.2/42% (2) | SUN(A) 1.6/25% (3) | CRY(H) 2.7/36% (2) | MUN(A) 2.0/22% (3) | EVE(H) 2.1/34% (3) |
| SUN | CRY(H) 2.2/30% (2) | EVE(A) 1.4/20% (3) | MUN(A) 1.7/16% (3) | HUL(H) 1.7/36% (2) | LIV(H) 1.4/20% (4) | CHE(A) 1.3/18% (4) | COV(H) 1.8/36% (2) | TOT(A) 1.0/23% (3) |
| CHE | AVL(H) 1.8/29% (3) | COV(A) 1.5/30% (2) | IPS(A) 1.7/28% (2) | NEW(H) 1.8/32% (3) | CRY(A) 1.8/23% (2) | SUN(H) 1.7/28% (2) | LEE(A) 1.1/20% (3) | NFO(H) 1.6/26% (3) |
| ★ NFO | EVE(H) 1.8/30% (3) | MUN(A) 1.8/18% (3) | NEW(A) 1.5/24% (3) | FUL(H) 1.8/30% (2) | HUL(H) 1.8/38% (2) | MCI(A) 1.2/13% (5) | BOU(H) 1.4/23% (3) | CHE(A) 1.3/20% (4) |
| ★ LEE | FUL(H) 1.7/36% (2) | AVL(A) 1.4/28% (3) | HUL(A) 1.4/36% (2) | EVE(H) 1.7/36% (3) | MCI(H) 1.4/25% (4) | TOT(A) 1.1/31% (3) | CHE(H) 1.6/33% (4) | COV(A) 1.5/36% (2) |
| MUN | ARS(A) 0.9/8% (5) | NFO(H) 1.7/17% (3) | SUN(H) 1.8/19% (2) | BHA(A) 1.3/7% (4) | NEW(H) 1.9/23% (3) | AVL(A) 1.5/14% (3) | LIV(H) 1.5/14% (4) | BRE(A) 1.4/8% (4) |
| EVE | NFO(A) 1.2/16% (2) | SUN(H) 1.6/26% (2) | MCI(H) 1.3/17% (4) | LEE(A) 1.0/18% (3) | AVL(H) 1.7/27% (3) | COV(A) 1.4/27% (2) | BRE(H) 1.6/19% (3) | LIV(A) 1.1/13% (4) |
| ★ NEW | BRE(A) 1.2/12% (4) | MCI(H) 1.3/16% (4) | NFO(H) 1.4/23% (3) | CHE(A) 1.1/16% (4) | MUN(A) 1.5/14% (3) | FUL(H) 1.5/26% (2) | ARS(A) 0.8/12% (5) | BHA(H) 1.3/17% (4) |
| ★ AVL | CHE(A) 1.2/17% (4) | LEE(H) 1.3/25% (3) | LIV(H) 1.3/19% (4) | BOU(A) 1.1/13% (4) | EVE(A) 1.3/19% (3) | MUN(H) 2.0/22% (3) | FUL(A) 1.3/20% (3) | IPS(H) 2.0/33% (2) |
| FUL | LEE(A) 1.0/19% (3) | BHA(H) 1.4/18% (4) | ARS(H) 1.0/20% (4) | NFO(A) 1.2/17% (2) | TOT(H) 1.2/31% (3) | NEW(A) 1.3/23% (3) | AVL(H) 1.6/28% (3) | BOU(A) 1.0/14% (4) |
| CRY | SUN(A) 1.2/11% (3) | ARS(H) 1.0/11% (4) | BOU(H) 1.2/12% (3) | BRE(A) 1.2/7% (4) | CHE(H) 1.4/16% (4) | LIV(A) 1.0/7% (4) | TOT(H) 1.2/21% (3) | HUL(A) 1.2/18% (2) |
| ★ TOT | LIV(A) 1.0/21% (4) | BOU(H) 1.2/29% (3) | BHA(H) 1.3/26% (4) | MCI(A) 1.0/19% (5) | FUL(A) 1.2/29% (3) | LEE(H) 1.2/35% (3) | CRY(A) 1.6/30% (2) | SUN(H) 1.5/35% (2) |
| IPS | BHA(A) 1.0/7% (4) | BRE(H) 1.3/14% (3) | CHE(H) 1.3/18% (4) | ARS(A) 0.7/8% (5) | COV(H) 1.5/28% (2) | BOU(A) 0.9/9% (4) | HUL(H) 1.4/28% (2) | AVL(A) 1.1/14% (3) |
| COV | BOU(A) 0.8/12% (4) | CHE(H) 1.2/22% (4) | BRE(H) 1.3/17% (3) | LIV(A) 0.9/11% (4) | IPS(A) 1.3/23% (2) | EVE(H) 1.3/24% (3) | SUN(A) 1.0/16% (3) | LEE(H) 1.0/23% (3) |
| ★ HUL | MCI(A) 0.9/11% (5) | LIV(H) 1.1/19% (4) | LEE(H) 1.0/25% (3) | SUN(A) 1.0/18% (3) | NFO(A) 1.0/16% (2) | ARS(H) 0.8/19% (4) | IPS(A) 1.3/25% (2) | CRY(H) 1.7/29% (2) |
