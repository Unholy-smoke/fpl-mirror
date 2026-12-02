# Fixture model v0.2 — GW14–21

**Generated** 2026-12-02 11:45 UTC from mirror `2026-12-02T11:44:34Z`.
**Observed** 13 gameweek(s) — [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13]. With k=6 pseudo-matches, ratings are **32% prior / 68% data** for the 2 clubs on 13 matches, and **33% / 67%** for the 18 on 12. That weight shifts toward data every week.

League mean xG per team-match **1.50**; home 1.66 / away 1.33 at an assumed home advantage of ×1.25.

> **Read this as a first iteration, not an oracle.** The prior mapping and home advantage are assumptions to be
> refit around GW10. Ratings are mostly prior right now *by design* — that is what stops one bad afternoon
> becoming a permanent verdict. Fewest matches: ARS, AVL, BOU, BRE, BHA, CHE, CRY, EVE, FUL, HUL, LEE, LIV, MCI, MUN, NEW, NFO, TOT, SUN on 12.

## Next 8 gameweeks

**xG / CS** = expected goals created and expected clean sheets over GW14–17, **summed** not averaged. **Att** is opponent-adjusted, with the *(raw)* unadjusted per-game figure beside it — the gap between them is how flattering the fixtures have been. **Def** is the xG a club concedes relative to average, so *lower is better*. Both are centred on 1.00. **G−xG** is finishing over/underperformance so far — not in the model, shown to see whether it is worth adding. ★ = Ben owns a player, per picks-latest.json = GW13 squad, the last FINISHED gameweek; it may not be the current squad. Pass --squad for the live one.

| Club | Att *(raw)* | Def | xG14–17 | CS14–17 | xG14–21 | CS14–21 | G−xG | Owned |
|---|---|---|---|---|---|---|---|---|
| ★ BHA | 1.26 *(1.32)* | 0.93 | **8.19** | 1.15 | 15.60 | 2.08 | +2.3 | De Cuyper, Groß |
| ★ MCI | 1.26 *(1.30)* | 0.86 | **7.82** | 1.24 | 14.65 | 2.43 | +0.7 | Haaland |
| ★ ARS | 1.16 *(1.10)* | 0.62 | **7.54** | 1.59 | 15.09 | 3.35 | -0.7 | Calafiori, Raya |
| BRE | 1.12 *(1.11)* | 0.92 | **7.20** | 1.08 | 14.08 | 2.11 | +4.1 |  |
| SUN | 1.02 *(0.93)* | 1.00 | **6.84** | 1.01 | 13.16 | 1.97 | -8.6 |  |
| ★ BOU | 1.19 *(1.27)* | 0.85 | **6.66** | 1.36 | 15.02 | 2.53 | -2.8 | Evanilson |
| ★ NFO | 1.04 *(1.08)* | 0.93 | **6.58** | 0.95 | 12.98 | 2.07 | -7.3 | Gibbs-White |
| ★ LEE | 1.04 *(1.06)* | 0.84 | **6.57** | 1.23 | 12.49 | 2.52 | -2.0 | Muharemović |
| MUN | 1.07 *(1.17)* | 1.28 | **6.47** | 0.68 | 13.09 | 1.27 | -7.1 |  |
| ★ LIV | 1.16 *(1.21)* | 0.83 | **6.44** | 1.34 | 14.39 | 2.67 | -2.8 | Jacquet, Wirtz |
| ★ AVL | 0.95 *(0.95)* | 1.05 | **6.15** | 0.97 | 11.86 | 1.73 | -1.1 | N.Jackson |
| ★ CHE | 0.97 *(0.89)* | 1.00 | **5.57** | 0.90 | 12.50 | 1.93 | +6.1 | Rogers |
| NEW | 0.90 *(0.79)* | 1.14 | **5.43** | 0.69 | 11.05 | 1.45 | +1.8 |  |
| CRY | 0.92 *(0.93)* | 1.38 | **5.40** | 0.47 | 10.36 | 0.90 | -2.7 |  |
| EVE | 0.87 *(0.82)* | 1.04 | **5.07** | 0.81 | 10.09 | 1.70 | -1.7 |  |
| FUL | 0.90 *(0.94)* | 1.01 | **5.01** | 0.82 | 9.66 | 1.74 | -5.0 |  |
| IPS | 0.83 *(0.82)* | 1.31 | **4.78** | 0.52 | 9.32 | 1.13 | +1.1 |  |
| COV | 0.75 *(0.74)* | 1.11 | **4.66** | 0.74 | 9.21 | 1.54 | +0.6 |  |
| ★ TOT | 0.86 *(0.92)* | 0.83 | **4.30** | 1.11 | 8.97 | 2.14 | -2.5 | Kudus |
| ★ HUL | 0.73 *(0.71)* | 1.09 | **3.66** | 0.69 | 7.29 | 1.41 | +3.3 | Tzolakis, Egan |

## The same fixtures, priced

Expected goals **for** the club, and its clean-sheet probability, fixture by fixture. FDR in brackets for comparison — note where they disagree.

| Club | GW14 | GW15 | GW16 | GW17 | GW18 | GW19 | GW20 | GW21 |
|---|---|---|---|---|---|---|---|---|
| ★ BHA | NFO(A) 1.6/20% (2) | EVE(H) 2.2/34% (3) | IPS(H) 2.8/36% (2) | FUL(A) 1.7/25% (3) | TOT(A) 1.4/26% (3) | MUN(H) 2.7/27% (3) | BOU(H) 1.8/23% (3) | BRE(A) 1.5/18% (4) |
| ★ MCI | BRE(A) 1.5/20% (4) | CHE(H) 2.1/33% (4) | HUL(H) 2.3/43% (2) | NEW(A) 1.9/28% (3) | EVE(A) 1.7/29% (3) | TOT(H) 1.7/37% (3) | LEE(A) 1.4/23% (3) | NFO(H) 1.9/30% (3) |
| ★ ARS | TOT(A) 1.3/41% (3) | BOU(H) 1.6/37% (3) | MUN(H) 2.5/41% (3) | CRY(A) 2.1/39% (2) | FUL(A) 1.6/40% (3) | IPS(H) 2.5/50% (2) | BRE(H) 1.8/40% (3) | HUL(A) 1.7/47% (2) |
| BRE | MCI(H) 1.6/21% (4) | FUL(A) 1.5/25% (3) | NEW(H) 2.1/33% (3) | IPS(A) 2.0/28% (2) | COV(A) 1.7/32% (2) | CRY(H) 2.6/33% (2) | ARS(A) 0.9/17% (5) | BHA(H) 1.7/21% (4) |
| SUN | NEW(A) 1.5/23% (3) | NFO(H) 1.6/25% (3) | CRY(H) 2.3/30% (2) | EVE(A) 1.4/24% (3) | MUN(A) 1.7/17% (3) | HUL(H) 1.8/38% (2) | LIV(H) 1.4/21% (4) | CHE(A) 1.4/20% (4) |
| ★ BOU | HUL(H) 2.2/44% (2) | ARS(A) 1.0/19% (5) | COV(H) 2.2/43% (2) | TOT(A) 1.3/30% (3) | CRY(A) 2.2/27% (2) | AVL(H) 2.1/34% (3) | BHA(A) 1.5/17% (4) | IPS(H) 2.6/39% (2) |
| ★ NFO | BHA(H) 1.6/21% (4) | SUN(A) 1.4/21% (3) | EVE(H) 1.8/34% (3) | MUN(A) 1.8/19% (3) | NEW(A) 1.6/25% (3) | FUL(H) 1.7/33% (2) | HUL(H) 1.9/41% (2) | MCI(A) 1.2/14% (5) |
| ★ LEE | IPS(H) 2.3/40% (2) | LIV(A) 1.1/20% (4) | FUL(H) 1.7/37% (2) | AVL(A) 1.4/27% (3) | HUL(A) 1.5/36% (2) | EVE(H) 1.8/38% (3) | MCI(H) 1.5/25% (4) | TOT(A) 1.1/30% (3) |
| MUN | COV(H) 2.0/28% (2) | CRY(A) 2.0/14% (2) | ARS(A) 0.9/8% (5) | NFO(H) 1.7/17% (3) | SUN(H) 1.8/18% (2) | BHA(A) 1.3/7% (4) | NEW(H) 2.0/22% (3) | AVL(A) 1.5/13% (3) |
| ★ LIV | CHE(A) 1.5/26% (4) | LEE(H) 1.6/32% (3) | TOT(H) 1.6/39% (3) | HUL(A) 1.7/37% (2) | AVL(A) 1.6/27% (3) | COV(H) 2.1/44% (2) | SUN(A) 1.5/25% (3) | CRY(H) 2.7/36% (2) |
| ★ AVL | CRY(H) 2.2/28% (2) | COV(A) 1.4/27% (2) | CHE(A) 1.3/18% (4) | LEE(H) 1.3/24% (3) | LIV(H) 1.3/20% (4) | BOU(A) 1.1/12% (4) | EVE(A) 1.3/22% (3) | MUN(H) 2.0/22% (3) |
| ★ CHE | LIV(H) 1.3/21% (4) | MCI(A) 1.1/12% (5) | AVL(H) 1.7/28% (3) | COV(A) 1.4/29% (2) | IPS(A) 1.7/25% (2) | NEW(H) 1.8/30% (3) | CRY(A) 1.8/22% (2) | SUN(H) 1.6/26% (2) |
| NEW | SUN(H) 1.5/22% (2) | IPS(A) 1.6/21% (2) | BRE(A) 1.1/12% (4) | MCI(H) 1.3/15% (4) | NFO(H) 1.4/21% (3) | CHE(A) 1.2/16% (4) | MUN(A) 1.5/13% (3) | FUL(H) 1.5/26% (2) |
| CRY | AVL(A) 1.3/11% (3) | MUN(H) 2.0/14% (3) | SUN(A) 1.2/10% (3) | ARS(H) 0.9/12% (4) | BOU(H) 1.3/11% (3) | BRE(A) 1.1/8% (4) | CHE(H) 1.5/17% (4) | LIV(A) 1.0/7% (4) |
| EVE | FUL(H) 1.5/29% (2) | BHA(A) 1.1/11% (4) | NFO(A) 1.1/16% (2) | SUN(H) 1.4/25% (2) | MCI(H) 1.2/18% (4) | LEE(A) 1.0/17% (3) | AVL(H) 1.5/27% (3) | COV(A) 1.3/28% (2) |
| FUL | EVE(A) 1.2/23% (3) | BRE(H) 1.4/22% (3) | LEE(A) 1.0/18% (3) | BHA(H) 1.4/18% (4) | ARS(H) 0.9/21% (4) | NFO(A) 1.1/17% (2) | TOT(H) 1.2/32% (3) | NEW(A) 1.4/22% (3) |
| IPS | LEE(A) 0.9/10% (3) | NEW(H) 1.6/21% (3) | BHA(A) 1.0/6% (4) | BRE(H) 1.3/14% (3) | CHE(H) 1.4/18% (4) | ARS(A) 0.7/8% (5) | COV(H) 1.5/27% (2) | BOU(A) 0.9/7% (4) |
| COV | MUN(A) 1.3/14% (3) | AVL(H) 1.3/25% (3) | BOU(A) 0.8/11% (4) | CHE(H) 1.2/24% (4) | BRE(H) 1.1/19% (3) | LIV(A) 0.8/12% (4) | IPS(A) 1.3/22% (2) | EVE(H) 1.3/28% (3) |
| ★ TOT | ARS(H) 0.9/28% (4) | HUL(A) 1.2/37% (2) | LIV(A) 0.9/20% (4) | BOU(H) 1.2/27% (3) | BHA(H) 1.3/25% (4) | MCI(A) 1.0/18% (5) | FUL(A) 1.2/29% (3) | LEE(H) 1.2/32% (3) |
| ★ HUL | BOU(A) 0.8/11% (4) | TOT(H) 1.0/29% (3) | MCI(A) 0.8/10% (5) | LIV(H) 1.0/19% (4) | LEE(H) 1.0/22% (3) | SUN(A) 1.0/16% (3) | NFO(A) 0.9/15% (2) | ARS(H) 0.8/19% (4) |
