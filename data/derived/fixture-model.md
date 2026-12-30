# Fixture model v0.2 — GW19–26

**Generated** 2026-12-30 21:42 UTC from mirror `2026-12-30T21:41:33Z`.
**Observed** 18 gameweek(s) — [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18]. With k=6 pseudo-matches, ratings are **25% prior / 75% data** for the 16 clubs on 18 matches, and **26% / 74%** for the 4 on 17. That weight shifts toward data every week.

League mean xG per team-match **1.53**; home 1.70 / away 1.36 at an assumed home advantage of ×1.25.

> **Read this as a first iteration, not an oracle.** The prior mapping and home advantage are assumptions to be
> refit around GW10. Ratings are mostly prior right now *by design* — that is what stops one bad afternoon
> becoming a permanent verdict. Fewest matches: AVL, CHE, IPS, LIV on 17.

## Next 8 gameweeks

**xG / CS** = expected goals created and expected clean sheets over GW19–22, **summed** not averaged. **Att** is opponent-adjusted, with the *(raw)* unadjusted per-game figure beside it — the gap between them is how flattering the fixtures have been. **Def** is the xG a club concedes relative to average, so *lower is better*. Both are centred on 1.00. **G−xG** is finishing over/underperformance so far — not in the model, shown to see whether it is worth adding. ★ = Ben owns a player, per picks-latest.json = GW18 squad, the last FINISHED gameweek; it may not be the current squad. Pass --squad for the live one.

| Club | Att *(raw)* | Def | xG19–22 | CS19–22 | xG19–26 | CS19–26 | G−xG | Owned |
|---|---|---|---|---|---|---|---|---|
| ★ LIV | 1.21 *(1.24)* | 0.88 | **8.74** | 1.22 | 16.18 | 2.47 | -8.2 | Wirtz, Jacquet |
| ★ ARS | 1.23 *(1.19)* | 0.71 | **8.68** | 1.63 | 16.38 | 3.00 | -1.6 | Raya, Ødegaard, Havertz |
| ★ BHA | 1.28 *(1.33)* | 0.91 | **8.05** | 0.89 | 16.03 | 2.04 | +0.4 | De Cuyper, Groß |
| ★ BOU | 1.14 *(1.21)* | 0.91 | **7.15** | 0.99 | 14.68 | 2.12 | -9.3 | Hill |
| ★ NFO | 1.09 *(1.09)* | 0.92 | **7.06** | 1.14 | 14.27 | 2.11 | -11.0 | Gibbs-White |
| ★ BRE | 1.13 *(1.11)* | 1.00 | **7.00** | 0.85 | 15.01 | 1.83 | +1.5 | Kayode |
| MUN | 1.12 *(1.19)* | 1.17 | **6.64** | 0.61 | 13.19 | 1.17 | -7.6 |  |
| CHE | 1.01 *(0.99)* | 1.00 | **6.41** | 1.01 | 13.18 | 1.96 | +7.3 |  |
| ★ MCI | 1.23 *(1.27)* | 0.83 | **6.34** | 1.05 | 13.37 | 2.27 | -0.8 | Haaland |
| ★ AVL | 1.00 *(1.05)* | 1.00 | **6.22** | 0.83 | 12.22 | 1.77 | +3.9 | N.Jackson |
| ★ LEE | 1.05 *(1.05)* | 0.73 | **6.21** | 1.40 | 12.77 | 2.83 | -1.8 | Muharemović |
| SUN | 0.91 *(0.84)* | 1.00 | **6.12** | 1.10 | 11.58 | 2.15 | -7.2 |  |
| EVE | 0.87 *(0.84)* | 1.02 | **5.25** | 0.89 | 10.15 | 1.75 | -5.2 |  |
| TOT | 0.91 *(0.92)* | 0.81 | **5.23** | 1.15 | 10.68 | 2.29 | -6.3 |  |
| ★ NEW | 0.87 *(0.83)* | 1.08 | **5.15** | 0.69 | 10.18 | 1.37 | +5.1 | Barnes |
| IPS | 0.79 *(0.76)* | 1.23 | **4.81** | 0.74 | 9.00 | 1.34 | -1.8 |  |
| FUL | 0.83 *(0.85)* | 1.17 | **4.80** | 0.73 | 9.09 | 1.24 | -7.2 |  |
| CRY | 0.83 *(0.82)* | 1.33 | **4.66** | 0.50 | 10.00 | 1.14 | +0.6 |  |
| COV | 0.74 *(0.73)* | 1.20 | **4.44** | 0.69 | 8.84 | 1.29 | -1.1 |  |
| ★ HUL | 0.75 *(0.69)* | 1.08 | **4.13** | 0.73 | 8.96 | 1.49 | +4.1 | Tzolakis |

## The same fixtures, priced

Expected goals **for** the club, and its clean-sheet probability, fixture by fixture. FDR in brackets for comparison — note where they disagree.

| Club | GW19 | GW20 | GW21 | GW22 | GW23 | GW24 | GW25 | GW26 |
|---|---|---|---|---|---|---|---|---|
| ★ LIV | COV(H) 2.5/41% (2) | SUN(A) 1.6/26% (3) | CRY(H) 2.7/37% (2) | MUN(A) 1.9/19% (3) | EVE(H) 2.1/35% (3) | ARS(A) 1.2/16% (5) | COV(A) 2.0/33% (2) | HUL(H) 2.2/40% (3) |
| ★ ARS | IPS(H) 2.6/46% (2) | BRE(H) 2.1/33% (3) | HUL(A) 1.8/40% (3) | NEW(H) 2.2/43% (3) | MCI(A) 1.4/23% (5) | LIV(H) 1.8/31% (4) | IPS(A) 2.0/38% (2) | FUL(H) 2.4/45% (2) |
| ★ BHA | MUN(H) 2.5/25% (2) | BOU(H) 2.0/24% (3) | BRE(A) 1.7/17% (4) | MCI(H) 1.8/22% (4) | NEW(A) 1.9/26% (3) | HUL(H) 2.3/39% (3) | MUN(A) 2.0/18% (3) | TOT(H) 1.7/33% (3) |
| ★ BOU | AVL(H) 1.9/29% (3) | BHA(A) 1.4/14% (4) | IPS(H) 2.4/38% (2) | NFO(A) 1.4/19% (3) | FUL(H) 2.3/36% (2) | LEE(A) 1.1/20% (4) | AVL(A) 1.5/21% (3) | CRY(H) 2.6/36% (2) |
| ★ NFO | FUL(H) 2.2/36% (2) | HUL(H) 2.0/39% (3) | MCI(A) 1.2/15% (5) | BOU(H) 1.7/24% (3) | CHE(A) 1.5/21% (4) | BRE(H) 1.9/24% (3) | FUL(A) 1.7/27% (2) | MUN(H) 2.2/25% (2) |
| ★ BRE | CRY(H) 2.6/32% (2) | ARS(A) 1.1/12% (5) | BHA(H) 1.8/18% (4) | EVE(A) 1.6/23% (3) | MUN(H) 2.2/22% (2) | NFO(A) 1.4/16% (3) | CRY(A) 2.1/24% (2) | COV(H) 2.3/36% (2) |
| MUN | BHA(A) 1.4/8% (4) | NEW(H) 2.1/25% (3) | AVL(A) 1.5/14% (3) | LIV(H) 1.7/15% (4) | BRE(A) 1.5/11% (4) | CHE(H) 1.9/20% (3) | BHA(H) 1.7/13% (4) | NFO(A) 1.4/12% (3) |
| CHE | NEW(H) 1.9/31% (3) | CRY(A) 1.8/24% (2) | SUN(H) 1.7/29% (2) | LEE(A) 1.0/17% (4) | NFO(H) 1.6/23% (2) | MUN(A) 1.6/15% (3) | NEW(A) 1.5/23% (3) | IPS(H) 2.1/34% (2) |
| ★ MCI | TOT(H) 1.7/36% (3) | LEE(A) 1.2/23% (4) | NFO(H) 1.9/29% (2) | BHA(A) 1.5/17% (4) | ARS(H) 1.5/25% (4) | FUL(A) 2.0/31% (2) | TOT(A) 1.3/28% (3) | NEW(H) 2.3/37% (3) |
| ★ AVL | BOU(A) 1.2/14% (3) | EVE(A) 1.4/23% (3) | MUN(H) 2.0/22% (2) | FUL(A) 1.6/24% (2) | IPS(H) 2.1/34% (2) | SUN(A) 1.4/21% (3) | BOU(H) 1.6/21% (3) | LEE(A) 1.0/17% (4) |
| ★ LEE | EVE(H) 1.8/42% (3) | MCI(H) 1.5/29% (4) | TOT(A) 1.1/32% (3) | CHE(H) 1.8/36% (3) | COV(A) 1.7/40% (2) | BOU(H) 1.6/32% (3) | EVE(A) 1.5/34% (3) | AVL(H) 1.8/37% (3) |
| SUN | HUL(H) 1.7/36% (3) | LIV(H) 1.4/19% (4) | CHE(A) 1.2/18% (4) | COV(H) 1.9/36% (2) | TOT(A) 1.0/21% (3) | AVL(H) 1.5/26% (3) | HUL(A) 1.3/28% (3) | EVE(H) 1.6/31% (3) |
| EVE | LEE(A) 0.9/16% (4) | AVL(H) 1.5/25% (3) | COV(A) 1.4/27% (2) | BRE(H) 1.5/21% (3) | LIV(A) 1.0/12% (4) | NEW(H) 1.6/30% (3) | LEE(H) 1.1/23% (3) | SUN(A) 1.2/21% (3) |
| TOT | MCI(A) 1.0/19% (5) | FUL(A) 1.4/32% (2) | LEE(H) 1.1/32% (3) | CRY(A) 1.6/32% (2) | SUN(H) 1.5/37% (2) | IPS(A) 1.5/34% (2) | MCI(H) 1.3/26% (4) | BHA(A) 1.1/17% (4) |
| ★ NEW | CHE(A) 1.2/16% (4) | MUN(A) 1.4/13% (3) | FUL(H) 1.7/30% (2) | ARS(A) 0.8/11% (5) | BHA(H) 1.4/15% (4) | EVE(A) 1.2/20% (3) | CHE(H) 1.5/23% (3) | MCI(A) 1.0/11% (5) |
| IPS | ARS(A) 0.8/8% (5) | COV(H) 1.6/29% (2) | BOU(A) 1.0/9% (3) | HUL(H) 1.5/28% (3) | AVL(A) 1.1/12% (3) | TOT(H) 1.1/22% (3) | ARS(H) 1.0/13% (4) | CHE(A) 1.1/12% (4) |
| FUL | NFO(A) 1.0/11% (3) | TOT(H) 1.1/24% (3) | NEW(A) 1.2/18% (3) | AVL(H) 1.4/20% (3) | BOU(A) 1.0/10% (3) | MCI(H) 1.2/14% (4) | NFO(H) 1.3/18% (2) | ARS(A) 0.8/9% (5) |
| CRY | BRE(A) 1.1/8% (4) | CHE(H) 1.4/16% (3) | LIV(A) 1.0/6% (4) | TOT(H) 1.1/19% (3) | HUL(A) 1.2/18% (3) | COV(H) 1.7/26% (2) | BRE(H) 1.4/13% (3) | BOU(A) 1.0/8% (3) |
| COV | LIV(A) 0.9/9% (4) | IPS(A) 1.2/20% (2) | EVE(H) 1.3/24% (3) | SUN(A) 1.0/16% (3) | LEE(H) 0.9/18% (3) | CRY(A) 1.3/19% (2) | LIV(H) 1.1/14% (4) | BRE(A) 1.0/10% (4) |
| ★ HUL | SUN(A) 1.0/19% (3) | NFO(A) 0.9/14% (3) | ARS(H) 0.9/17% (4) | IPS(A) 1.3/23% (2) | CRY(H) 1.7/30% (2) | BHA(A) 0.9/10% (4) | SUN(H) 1.3/26% (2) | LIV(A) 0.9/11% (4) |
