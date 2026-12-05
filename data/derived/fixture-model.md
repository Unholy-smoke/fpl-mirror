# Fixture model v0.2 — GW15–22

**Generated** 2026-12-05 12:22 UTC from mirror `2026-12-05T12:21:18Z`.
**Observed** 13 gameweek(s) — [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13]. With k=6 pseudo-matches, ratings are **32% prior / 68% data** for all 20 clubs on 13 matches. That weight shifts toward data every week.

League mean xG per team-match **1.49**; home 1.66 / away 1.33 at an assumed home advantage of ×1.25.

> **Read this as a first iteration, not an oracle.** The prior mapping and home advantage are assumptions to be
> refit around GW10. Ratings are mostly prior right now *by design* — that is what stops one bad afternoon
> becoming a permanent verdict.

## Next 8 gameweeks

**xG / CS** = expected goals created and expected clean sheets over GW15–18, **summed** not averaged. **Att** is opponent-adjusted, with the *(raw)* unadjusted per-game figure beside it — the gap between them is how flattering the fixtures have been. **Def** is the xG a club concedes relative to average, so *lower is better*. Both are centred on 1.00. **G−xG** is finishing over/underperformance so far — not in the model, shown to see whether it is worth adding. ★ = Ben owns a player, per picks-latest.json = GW14 squad, the last FINISHED gameweek; it may not be the current squad. Pass --squad for the live one.

| Club | Att *(raw)* | Def | xG15–18 | CS15–18 | xG15–22 | CS15–22 | G−xG | Owned |
|---|---|---|---|---|---|---|---|---|
| ★ ARS | 1.22 *(1.16)* | 0.63 | **8.14** | 1.56 | 16.81 | 3.38 | -2.6 | Raya, Calafiori |
| ★ BHA | 1.25 *(1.28)* | 0.92 | **7.86** | 1.23 | 15.62 | 2.14 | +1.1 | De Cuyper, Groß |
| ★ MCI | 1.23 *(1.25)* | 0.83 | **7.76** | 1.35 | 14.25 | 2.50 | +1.7 | Haaland |
| BRE | 1.14 *(1.10)* | 0.97 | **7.26** | 1.11 | 14.11 | 1.99 | +3.7 |  |
| SUN | 1.00 *(0.89)* | 1.02 | **6.97** | 0.91 | 13.27 | 2.03 | -8.4 |  |
| ★ LIV | 1.18 *(1.26)* | 0.81 | **6.61** | 1.39 | 15.09 | 2.71 | -3.5 | Wirtz, Jacquet |
| ★ BOU | 1.18 *(1.25)* | 0.85 | **6.58** | 1.20 | 14.24 | 2.34 | -4.3 | Hill, Evanilson |
| ★ NFO | 1.03 *(1.05)* | 0.97 | **6.45** | 0.93 | 12.52 | 1.99 | -7.4 | Gibbs-White |
| MUN | 1.06 *(1.16)* | 1.28 | **6.33** | 0.57 | 12.58 | 1.12 | -7.5 |  |
| CHE | 0.97 *(0.92)* | 1.01 | **5.93** | 0.94 | 12.18 | 1.91 | +6.2 |  |
| ★ LEE | 1.00 *(1.00)* | 0.82 | **5.58** | 1.21 | 11.47 | 2.53 | -2.5 | Muharemović |
| CRY | 0.92 *(0.92)* | 1.37 | **5.48** | 0.47 | 10.46 | 1.01 | -2.9 |  |
| ★ NEW | 0.90 *(0.83)* | 1.12 | **5.44** | 0.71 | 10.39 | 1.37 | +1.8 | Barnes |
| IPS | 0.83 *(0.82)* | 1.32 | **5.30** | 0.59 | 9.94 | 1.27 | +1.1 |  |
| ★ AVL | 0.95 *(0.97)* | 1.09 | **5.23** | 0.85 | 10.85 | 1.57 | -0.8 | N.Jackson |
| EVE | 0.90 *(0.86)* | 1.04 | **5.05** | 0.72 | 10.45 | 1.66 | -2.8 |  |
| FUL | 0.89 *(0.92)* | 0.97 | **4.70** | 0.83 | 10.01 | 1.89 | -4.8 |  |
| COV | 0.75 *(0.74)* | 1.11 | **4.66** | 0.79 | 9.08 | 1.55 | +0.6 |  |
| ★ TOT | 0.83 *(0.87)* | 0.82 | **4.49** | 1.09 | 9.11 | 2.19 | -2.0 | Kudus |
| ★ HUL | 0.75 *(0.75)* | 1.07 | **3.89** | 0.85 | 7.98 | 1.58 | +2.4 | Tzolakis |

## The same fixtures, priced

Expected goals **for** the club, and its clean-sheet probability, fixture by fixture. FDR in brackets for comparison — note where they disagree.

| Club | GW15 | GW16 | GW17 | GW18 | GW19 | GW20 | GW21 | GW22 |
|---|---|---|---|---|---|---|---|---|
| ★ ARS | BOU(H) 1.7/37% (3) | MUN(H) 2.6/41% (3) | CRY(A) 2.2/38% (2) | FUL(A) 1.6/39% (3) | IPS(H) 2.7/50% (2) | BRE(H) 2.0/39% (3) | HUL(A) 1.7/46% (2) | NEW(H) 2.3/47% (3) |
| ★ BHA | EVE(H) 2.1/33% (3) | IPS(H) 2.7/36% (2) | FUL(A) 1.6/26% (3) | TOT(A) 1.4/28% (3) | MUN(H) 2.7/27% (3) | BOU(H) 1.8/24% (3) | BRE(A) 1.6/18% (4) | MCI(H) 1.7/22% (4) |
| ★ MCI | CHE(H) 2.1/34% (4) | HUL(H) 2.2/43% (2) | NEW(A) 1.8/29% (3) | EVE(A) 1.7/29% (3) | TOT(H) 1.7/40% (3) | LEE(A) 1.3/25% (3) | NFO(H) 2.0/32% (3) | BHA(A) 1.5/18% (4) |
| BRE | FUL(A) 1.5/24% (3) | NEW(H) 2.1/31% (3) | IPS(A) 2.0/26% (2) | COV(A) 1.7/30% (2) | CRY(H) 2.6/30% (2) | ARS(A) 0.9/14% (5) | BHA(H) 1.7/20% (4) | EVE(A) 1.6/23% (3) |
| SUN | NFO(H) 1.6/25% (3) | CRY(H) 2.3/29% (2) | EVE(A) 1.4/22% (3) | MUN(A) 1.7/16% (3) | HUL(H) 1.8/36% (2) | LIV(H) 1.3/20% (4) | CHE(A) 1.3/19% (4) | COV(H) 1.8/36% (2) |
| ★ LIV | LEE(H) 1.6/34% (3) | TOT(H) 1.6/41% (3) | HUL(A) 1.7/36% (2) | AVL(A) 1.7/28% (3) | COV(H) 2.2/45% (2) | SUN(A) 1.6/26% (3) | CRY(H) 2.7/37% (2) | MUN(A) 2.0/24% (3) |
| ★ BOU | ARS(A) 1.0/18% (5) | COV(H) 2.2/43% (2) | TOT(A) 1.3/31% (3) | CRY(A) 2.1/27% (2) | AVL(H) 2.1/34% (3) | BHA(A) 1.4/17% (4) | IPS(H) 2.6/39% (2) | NFO(A) 1.5/24% (2) |
| ★ NFO | SUN(A) 1.4/20% (3) | EVE(H) 1.8/31% (3) | MUN(A) 1.8/18% (3) | NEW(A) 1.5/23% (3) | FUL(H) 1.7/32% (2) | HUL(H) 1.8/38% (2) | MCI(A) 1.1/14% (5) | BOU(H) 1.4/22% (3) |
| MUN | CRY(A) 1.9/14% (2) | ARS(A) 0.9/7% (5) | NFO(H) 1.7/17% (3) | SUN(H) 1.8/18% (2) | BHA(A) 1.3/7% (4) | NEW(H) 2.0/21% (3) | AVL(A) 1.5/13% (3) | LIV(H) 1.4/13% (4) |
| CHE | MCI(A) 1.1/13% (5) | AVL(H) 1.7/28% (3) | COV(A) 1.4/29% (2) | IPS(A) 1.7/25% (2) | NEW(H) 1.8/30% (3) | CRY(A) 1.8/21% (2) | SUN(H) 1.6/26% (2) | LEE(A) 1.1/19% (3) |
| ★ LEE | LIV(A) 1.1/20% (4) | FUL(H) 1.6/38% (2) | AVL(A) 1.5/28% (3) | HUL(A) 1.4/36% (2) | EVE(H) 1.7/37% (3) | MCI(H) 1.4/26% (4) | TOT(A) 1.1/32% (3) | CHE(H) 1.7/35% (4) |
| CRY | MUN(H) 2.0/14% (3) | SUN(A) 1.3/10% (3) | ARS(H) 1.0/11% (4) | BOU(H) 1.3/12% (3) | BRE(A) 1.2/7% (4) | CHE(H) 1.5/17% (4) | LIV(A) 1.0/7% (4) | TOT(H) 1.3/22% (3) |
| ★ NEW | IPS(A) 1.6/21% (2) | BRE(A) 1.2/12% (4) | MCI(H) 1.2/16% (4) | NFO(H) 1.4/22% (3) | CHE(A) 1.2/16% (4) | MUN(A) 1.5/14% (3) | FUL(H) 1.5/26% (2) | ARS(A) 0.8/10% (5) |
| IPS | NEW(H) 1.6/21% (3) | BHA(A) 1.0/7% (4) | BRE(H) 1.3/14% (3) | CHE(H) 1.4/18% (4) | ARS(A) 0.7/7% (5) | COV(H) 1.5/27% (2) | BOU(A) 0.9/8% (4) | HUL(H) 1.5/27% (2) |
| ★ AVL | COV(A) 1.4/26% (2) | CHE(A) 1.3/17% (4) | LEE(H) 1.3/23% (3) | LIV(H) 1.3/18% (4) | BOU(A) 1.1/12% (4) | EVE(A) 1.3/19% (3) | MUN(H) 2.0/21% (3) | FUL(A) 1.2/20% (3) |
| EVE | BHA(A) 1.1/12% (4) | NFO(A) 1.2/17% (2) | SUN(H) 1.5/25% (2) | MCI(H) 1.3/18% (4) | LEE(A) 1.0/18% (3) | AVL(H) 1.6/27% (3) | COV(A) 1.3/28% (2) | BRE(H) 1.5/21% (3) |
| FUL | BRE(H) 1.4/23% (3) | LEE(A) 1.0/20% (3) | BHA(H) 1.4/20% (4) | ARS(H) 0.9/21% (4) | NFO(A) 1.1/19% (2) | TOT(H) 1.2/34% (3) | NEW(A) 1.3/23% (3) | AVL(H) 1.6/29% (3) |
| COV | AVL(H) 1.4/25% (3) | BOU(A) 0.8/11% (4) | CHE(H) 1.3/24% (4) | BRE(H) 1.2/19% (3) | LIV(A) 0.8/11% (4) | IPS(A) 1.3/22% (2) | EVE(H) 1.3/26% (3) | SUN(A) 1.0/16% (3) |
| ★ TOT | HUL(A) 1.2/36% (2) | LIV(A) 0.9/20% (4) | BOU(H) 1.2/28% (3) | BHA(H) 1.3/26% (4) | MCI(A) 0.9/19% (5) | FUL(A) 1.1/30% (3) | LEE(H) 1.1/33% (3) | CRY(A) 1.5/28% (2) |
| ★ HUL | TOT(H) 1.0/31% (3) | MCI(A) 0.8/11% (5) | LIV(H) 1.0/19% (4) | LEE(H) 1.0/24% (3) | SUN(A) 1.0/17% (3) | NFO(A) 1.0/16% (2) | ARS(H) 0.8/18% (4) | IPS(A) 1.3/23% (2) |
