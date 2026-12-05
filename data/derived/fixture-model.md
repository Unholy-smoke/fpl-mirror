# Fixture model v0.2 — GW15–22

**Generated** 2026-12-05 22:30 UTC from mirror `2026-12-05T22:29:27Z`.
**Observed** 14 gameweek(s) — [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14]. With k=6 pseudo-matches, ratings are **30% prior / 70% data** for the 14 clubs on 14 matches, and **32% / 68%** for the 6 on 13. That weight shifts toward data every week.

League mean xG per team-match **1.49**; home 1.66 / away 1.33 at an assumed home advantage of ×1.25.

> **Read this as a first iteration, not an oracle.** The prior mapping and home advantage are assumptions to be
> refit around GW10. Ratings are mostly prior right now *by design* — that is what stops one bad afternoon
> becoming a permanent verdict. Fewest matches: ARS, EVE, FUL, NEW, TOT, SUN on 13.

## Next 8 gameweeks

**xG / CS** = expected goals created and expected clean sheets over GW15–18, **summed** not averaged. **Att** is opponent-adjusted, with the *(raw)* unadjusted per-game figure beside it — the gap between them is how flattering the fixtures have been. **Def** is the xG a club concedes relative to average, so *lower is better*. Both are centred on 1.00. **G−xG** is finishing over/underperformance so far — not in the model, shown to see whether it is worth adding. ★ = Ben owns a player, per picks-latest.json = GW14 squad, the last FINISHED gameweek; it may not be the current squad. Pass --squad for the live one.

| Club | Att *(raw)* | Def | xG15–18 | CS15–18 | xG15–22 | CS15–22 | G−xG | Owned |
|---|---|---|---|---|---|---|---|---|
| ★ ARS | 1.22 *(1.16)* | 0.63 | **8.13** | 1.57 | 16.77 | 3.39 | -2.6 | Raya, Calafiori |
| ★ MCI | 1.26 *(1.27)* | 0.85 | **7.87** | 1.30 | 14.47 | 2.42 | +0.4 | Haaland |
| ★ BHA | 1.24 *(1.25)* | 0.92 | **7.76** | 1.24 | 15.54 | 2.14 | -0.2 | De Cuyper, Groß |
| BRE | 1.16 *(1.12)* | 0.99 | **7.39** | 1.09 | 14.35 | 1.95 | +2.7 |  |
| SUN | 1.00 *(0.89)* | 1.03 | **6.94** | 0.91 | 13.27 | 2.02 | -8.4 |  |
| ★ BOU | 1.16 *(1.23)* | 0.85 | **6.51** | 1.20 | 13.94 | 2.36 | -5.7 | Hill, Evanilson |
| ★ NFO | 1.03 *(1.05)* | 0.96 | **6.47** | 0.93 | 12.54 | 1.99 | -9.0 | Gibbs-White |
| MUN | 1.08 *(1.18)* | 1.28 | **6.40** | 0.58 | 12.78 | 1.14 | -6.7 |  |
| ★ LIV | 1.15 *(1.20)* | 0.86 | **6.31** | 1.31 | 14.57 | 2.55 | -4.2 | Wirtz, Jacquet |
| CHE | 1.02 *(0.99)* | 0.98 | **6.22** | 0.98 | 12.82 | 2.00 | +6.3 |  |
| ★ LEE | 0.98 *(0.99)* | 0.80 | **5.47** | 1.26 | 11.22 | 2.57 | -1.6 | Muharemović |
| ★ NEW | 0.90 *(0.83)* | 1.13 | **5.45** | 0.70 | 10.37 | 1.34 | +1.8 | Barnes |
| CRY | 0.90 *(0.89)* | 1.37 | **5.33** | 0.48 | 10.22 | 1.00 | -0.5 |  |
| ★ AVL | 0.95 *(0.99)* | 1.06 | **5.25** | 0.88 | 10.85 | 1.64 | +0.3 | N.Jackson |
| IPS | 0.81 *(0.78)* | 1.29 | **5.16** | 0.60 | 9.68 | 1.31 | +1.7 |  |
| EVE | 0.91 *(0.86)* | 1.04 | **5.09** | 0.72 | 10.50 | 1.65 | -2.8 |  |
| FUL | 0.90 *(0.92)* | 0.97 | **4.73** | 0.83 | 10.02 | 1.89 | -4.8 |  |
| COV | 0.75 *(0.74)* | 1.12 | **4.62** | 0.76 | 9.07 | 1.51 | +0.5 |  |
| ★ TOT | 0.83 *(0.87)* | 0.82 | **4.56** | 1.10 | 9.19 | 2.21 | -2.0 | Kudus |
| ★ HUL | 0.76 *(0.74)* | 1.05 | **3.97** | 0.88 | 8.04 | 1.64 | +3.5 | Tzolakis |

## The same fixtures, priced

Expected goals **for** the club, and its clean-sheet probability, fixture by fixture. FDR in brackets for comparison — note where they disagree.

| Club | GW15 | GW16 | GW17 | GW18 | GW19 | GW20 | GW21 | GW22 |
|---|---|---|---|---|---|---|---|---|
| ★ ARS | BOU(H) 1.7/38% (3) | MUN(H) 2.6/41% (3) | CRY(A) 2.2/39% (2) | FUL(A) 1.6/39% (3) | IPS(H) 2.6/51% (2) | BRE(H) 2.0/38% (3) | HUL(A) 1.7/45% (2) | NEW(H) 2.3/47% (3) |
| ★ MCI | CHE(H) 2.0/31% (4) | HUL(H) 2.2/43% (2) | NEW(A) 1.9/28% (3) | EVE(A) 1.7/28% (3) | TOT(H) 1.7/39% (3) | LEE(A) 1.3/25% (3) | NFO(H) 2.0/31% (3) | BHA(A) 1.5/17% (4) |
| ★ BHA | EVE(H) 2.1/33% (3) | IPS(H) 2.7/37% (2) | FUL(A) 1.6/26% (3) | TOT(A) 1.4/28% (3) | MUN(H) 2.6/27% (3) | BOU(H) 1.7/24% (3) | BRE(A) 1.6/17% (4) | MCI(H) 1.8/22% (4) |
| BRE | FUL(A) 1.5/23% (3) | NEW(H) 2.2/30% (3) | IPS(A) 2.0/26% (2) | COV(A) 1.7/29% (2) | CRY(H) 2.6/31% (2) | ARS(A) 1.0/13% (5) | BHA(H) 1.8/19% (4) | EVE(A) 1.6/22% (3) |
| SUN | NFO(H) 1.6/25% (3) | CRY(H) 2.3/29% (2) | EVE(A) 1.4/21% (3) | MUN(A) 1.7/16% (3) | HUL(H) 1.7/36% (2) | LIV(H) 1.4/21% (4) | CHE(A) 1.3/18% (4) | COV(H) 1.9/36% (2) |
| ★ BOU | ARS(A) 1.0/18% (5) | COV(H) 2.2/43% (2) | TOT(A) 1.3/31% (3) | CRY(A) 2.1/28% (2) | AVL(H) 2.0/34% (3) | BHA(A) 1.4/17% (4) | IPS(H) 2.5/40% (2) | NFO(A) 1.5/24% (2) |
| ★ NFO | SUN(A) 1.4/20% (3) | EVE(H) 1.8/31% (3) | MUN(A) 1.7/18% (3) | NEW(A) 1.5/24% (3) | FUL(H) 1.7/32% (2) | HUL(H) 1.8/38% (2) | MCI(A) 1.2/13% (5) | BOU(H) 1.4/23% (3) |
| MUN | CRY(A) 2.0/15% (2) | ARS(A) 0.9/7% (5) | NFO(H) 1.7/17% (3) | SUN(H) 1.8/18% (2) | BHA(A) 1.3/7% (4) | NEW(H) 2.0/22% (3) | AVL(A) 1.5/13% (3) | LIV(H) 1.5/14% (4) |
| ★ LIV | LEE(H) 1.5/33% (3) | TOT(H) 1.6/39% (3) | HUL(A) 1.6/34% (2) | AVL(A) 1.6/26% (3) | COV(H) 2.1/43% (2) | SUN(A) 1.6/24% (3) | CRY(H) 2.6/36% (2) | MUN(A) 2.0/22% (3) |
| CHE | MCI(A) 1.2/13% (5) | AVL(H) 1.8/29% (3) | COV(A) 1.5/30% (2) | IPS(A) 1.7/27% (2) | NEW(H) 1.9/31% (3) | CRY(A) 1.9/23% (2) | SUN(H) 1.7/27% (2) | LEE(A) 1.1/20% (3) |
| ★ LEE | LIV(A) 1.1/22% (4) | FUL(H) 1.6/39% (2) | AVL(A) 1.4/29% (3) | HUL(A) 1.4/37% (2) | EVE(H) 1.7/38% (3) | MCI(H) 1.4/26% (4) | TOT(A) 1.1/33% (3) | CHE(H) 1.6/34% (4) |
| ★ NEW | IPS(A) 1.5/22% (2) | BRE(A) 1.2/11% (4) | MCI(H) 1.3/15% (4) | NFO(H) 1.4/21% (3) | CHE(A) 1.2/15% (4) | MUN(A) 1.5/13% (3) | FUL(H) 1.5/26% (2) | ARS(A) 0.8/10% (5) |
| CRY | MUN(H) 1.9/14% (3) | SUN(A) 1.2/10% (3) | ARS(H) 0.9/11% (4) | BOU(H) 1.3/12% (3) | BRE(A) 1.2/7% (4) | CHE(H) 1.5/16% (4) | LIV(A) 1.0/7% (4) | TOT(H) 1.2/22% (3) |
| ★ AVL | COV(A) 1.4/27% (2) | CHE(A) 1.2/17% (4) | LEE(H) 1.3/25% (3) | LIV(H) 1.4/20% (4) | BOU(A) 1.1/13% (4) | EVE(A) 1.3/20% (3) | MUN(H) 2.0/22% (3) | FUL(A) 1.2/21% (3) |
| IPS | NEW(H) 1.5/21% (3) | BHA(A) 1.0/7% (4) | BRE(H) 1.3/14% (3) | CHE(H) 1.3/17% (4) | ARS(A) 0.7/7% (5) | COV(H) 1.5/28% (2) | BOU(A) 0.9/8% (4) | HUL(H) 1.4/28% (2) |
| EVE | BHA(A) 1.1/12% (4) | NFO(A) 1.2/17% (2) | SUN(H) 1.5/25% (2) | MCI(H) 1.3/18% (4) | LEE(A) 1.0/18% (3) | AVL(H) 1.6/27% (3) | COV(A) 1.4/27% (2) | BRE(H) 1.5/20% (3) |
| FUL | BRE(H) 1.5/22% (3) | LEE(A) 1.0/20% (3) | BHA(H) 1.4/20% (4) | ARS(H) 0.9/21% (4) | NFO(A) 1.1/19% (2) | TOT(H) 1.2/34% (3) | NEW(A) 1.3/23% (3) | AVL(H) 1.6/29% (3) |
| COV | AVL(H) 1.3/24% (3) | BOU(A) 0.8/12% (4) | CHE(H) 1.2/22% (4) | BRE(H) 1.2/18% (3) | LIV(A) 0.9/12% (4) | IPS(A) 1.3/22% (2) | EVE(H) 1.3/26% (3) | SUN(A) 1.0/16% (3) |
| ★ TOT | HUL(A) 1.2/36% (2) | LIV(A) 1.0/21% (4) | BOU(H) 1.2/28% (3) | BHA(H) 1.3/26% (4) | MCI(A) 0.9/18% (5) | FUL(A) 1.1/29% (3) | LEE(H) 1.1/34% (3) | CRY(A) 1.5/29% (2) |
| ★ HUL | TOT(H) 1.0/31% (3) | MCI(A) 0.9/11% (5) | LIV(H) 1.1/20% (4) | LEE(H) 1.0/25% (3) | SUN(A) 1.0/17% (3) | NFO(A) 1.0/17% (2) | ARS(H) 0.8/18% (4) | IPS(A) 1.3/24% (2) |
