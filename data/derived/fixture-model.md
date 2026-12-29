# Fixture model v0.2 — GW19–26

**Generated** 2026-12-29 21:57 UTC from mirror `2026-12-29T21:56:19Z`.
**Observed** 18 gameweek(s) — [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18]. With k=6 pseudo-matches, ratings are **25% prior / 75% data** for the 4 clubs on 18 matches, and **26% / 74%** for the 16 on 17. That weight shifts toward data every week.

League mean xG per team-match **1.52**; home 1.69 / away 1.35 at an assumed home advantage of ×1.25.

> **Read this as a first iteration, not an oracle.** The prior mapping and home advantage are assumptions to be
> refit around GW10. Ratings are mostly prior right now *by design* — that is what stops one bad afternoon
> becoming a permanent verdict. Fewest matches: ARS, AVL, BOU, BRE, CHE, COV, CRY, EVE, FUL, IPS, LIV, MCI, MUN, NEW, NFO, SUN on 17.

## Next 8 gameweeks

**xG / CS** = expected goals created and expected clean sheets over GW19–22, **summed** not averaged. **Att** is opponent-adjusted, with the *(raw)* unadjusted per-game figure beside it — the gap between them is how flattering the fixtures have been. **Def** is the xG a club concedes relative to average, so *lower is better*. Both are centred on 1.00. **G−xG** is finishing over/underperformance so far — not in the model, shown to see whether it is worth adding. ★ = Ben owns a player, per picks-latest.json = GW18 squad, the last FINISHED gameweek; it may not be the current squad. Pass --squad for the live one.

| Club | Att *(raw)* | Def | xG19–22 | CS19–22 | xG19–26 | CS19–26 | G−xG | Owned |
|---|---|---|---|---|---|---|---|---|
| ★ LIV | 1.21 *(1.24)* | 0.88 | **8.70** | 1.20 | 16.12 | 2.45 | -8.2 | Wirtz, Jacquet |
| ★ ARS | 1.20 *(1.15)* | 0.71 | **8.44** | 1.66 | 15.90 | 3.04 | -0.7 | Raya, Ødegaard, Havertz |
| ★ BHA | 1.28 *(1.33)* | 0.91 | **8.19** | 0.89 | 16.18 | 2.05 | +0.5 | De Cuyper, Groß |
| ★ BOU | 1.12 *(1.17)* | 0.93 | **6.97** | 0.97 | 14.25 | 2.06 | -8.3 | Hill |
| ★ NFO | 1.07 *(1.08)* | 0.90 | **6.94** | 1.16 | 14.09 | 2.17 | -11.0 | Gibbs-White |
| ★ BRE | 1.11 *(1.08)* | 1.01 | **6.83** | 0.84 | 14.66 | 1.80 | +1.1 | Kayode |
| MUN | 1.13 *(1.19)* | 1.21 | **6.66** | 0.58 | 13.25 | 1.11 | -7.9 |  |
| ★ MCI | 1.27 *(1.32)* | 0.84 | **6.50** | 1.04 | 13.65 | 2.26 | -0.3 | Haaland |
| CHE | 1.01 *(0.99)* | 1.00 | **6.35** | 1.00 | 13.12 | 1.95 | +7.3 |  |
| ★ AVL | 1.00 *(1.05)* | 1.00 | **6.32** | 0.84 | 12.37 | 1.77 | +3.9 | N.Jackson |
| SUN | 0.94 *(0.88)* | 1.01 | **6.28** | 1.09 | 11.97 | 2.13 | -6.9 |  |
| ★ LEE | 1.04 *(1.04)* | 0.74 | **6.26** | 1.38 | 12.83 | 2.81 | -1.6 | Muharemović |
| EVE | 0.88 *(0.86)* | 1.06 | **5.30** | 0.86 | 10.27 | 1.67 | -4.3 |  |
| TOT | 0.90 *(0.92)* | 0.81 | **5.16** | 1.14 | 10.61 | 2.26 | -6.2 |  |
| ★ NEW | 0.86 *(0.82)* | 1.06 | **5.09** | 0.71 | 10.10 | 1.41 | +4.8 | Barnes |
| CRY | 0.85 *(0.84)* | 1.31 | **4.77** | 0.52 | 10.21 | 1.20 | +1.2 |  |
| IPS | 0.79 *(0.76)* | 1.23 | **4.76** | 0.75 | 8.92 | 1.36 | -1.8 |  |
| FUL | 0.82 *(0.85)* | 1.15 | **4.71** | 0.77 | 8.96 | 1.31 | -7.1 |  |
| COV | 0.75 *(0.73)* | 1.17 | **4.50** | 0.70 | 8.89 | 1.33 | -1.0 |  |
| ★ HUL | 0.76 *(0.69)* | 1.07 | **4.12** | 0.74 | 8.92 | 1.49 | +4.1 | Tzolakis |

## The same fixtures, priced

Expected goals **for** the club, and its clean-sheet probability, fixture by fixture. FDR in brackets for comparison — note where they disagree.

| Club | GW19 | GW20 | GW21 | GW22 | GW23 | GW24 | GW25 | GW26 |
|---|---|---|---|---|---|---|---|---|
| ★ LIV | COV(H) 2.4/41% (2) | SUN(A) 1.6/24% (3) | CRY(H) 2.7/36% (2) | MUN(A) 2.0/18% (3) | EVE(H) 2.2/35% (3) | ARS(A) 1.2/17% (5) | COV(A) 1.9/33% (2) | HUL(H) 2.2/40% (3) |
| ★ ARS | IPS(H) 2.5/47% (2) | BRE(H) 2.0/35% (3) | HUL(A) 1.7/41% (3) | NEW(H) 2.2/44% (3) | MCI(A) 1.4/22% (5) | LIV(H) 1.8/32% (4) | IPS(A) 2.0/39% (2) | FUL(H) 2.3/46% (2) |
| ★ BHA | MUN(H) 2.6/25% (2) | BOU(H) 2.0/25% (3) | BRE(A) 1.7/18% (4) | MCI(H) 1.8/21% (4) | NEW(A) 1.8/26% (3) | HUL(H) 2.3/39% (3) | MUN(A) 2.1/17% (3) | TOT(H) 1.7/33% (3) |
| ★ BOU | AVL(H) 1.9/28% (3) | BHA(A) 1.4/13% (4) | IPS(H) 2.3/37% (2) | NFO(A) 1.4/18% (3) | FUL(H) 2.2/35% (2) | LEE(A) 1.1/19% (4) | AVL(A) 1.5/20% (3) | CRY(H) 2.5/34% (2) |
| ★ NFO | FUL(H) 2.1/37% (2) | HUL(H) 1.9/40% (3) | MCI(A) 1.2/14% (5) | BOU(H) 1.7/25% (3) | CHE(A) 1.5/21% (4) | BRE(H) 1.8/26% (3) | FUL(A) 1.7/28% (2) | MUN(H) 2.2/25% (2) |
| ★ BRE | CRY(H) 2.5/31% (2) | ARS(A) 1.1/13% (5) | BHA(H) 1.7/17% (4) | EVE(A) 1.6/22% (3) | MUN(H) 2.3/21% (2) | NFO(A) 1.4/16% (3) | CRY(A) 2.0/23% (2) | COV(H) 2.2/36% (2) |
| MUN | BHA(A) 1.4/7% (4) | NEW(H) 2.0/24% (3) | AVL(A) 1.5/13% (3) | LIV(H) 1.7/14% (4) | BRE(A) 1.5/10% (4) | CHE(H) 1.9/19% (3) | BHA(H) 1.7/12% (4) | NFO(A) 1.4/11% (3) |
| ★ MCI | TOT(H) 1.7/36% (3) | LEE(A) 1.3/23% (4) | NFO(H) 1.9/30% (2) | BHA(A) 1.6/16% (4) | ARS(H) 1.5/26% (4) | FUL(A) 2.0/31% (2) | TOT(A) 1.4/28% (3) | NEW(H) 2.3/37% (3) |
| CHE | NEW(H) 1.8/31% (3) | CRY(A) 1.8/24% (2) | SUN(H) 1.7/28% (2) | LEE(A) 1.0/17% (4) | NFO(H) 1.5/23% (2) | MUN(A) 1.7/15% (3) | NEW(A) 1.5/23% (3) | IPS(H) 2.1/34% (2) |
| ★ AVL | BOU(A) 1.3/15% (3) | EVE(A) 1.4/22% (3) | MUN(H) 2.1/22% (2) | FUL(A) 1.6/25% (2) | IPS(H) 2.1/34% (2) | SUN(A) 1.4/20% (3) | BOU(H) 1.6/22% (3) | LEE(A) 1.0/17% (4) |
| SUN | HUL(H) 1.7/36% (3) | LIV(H) 1.4/19% (4) | CHE(A) 1.3/18% (4) | COV(H) 1.9/36% (2) | TOT(A) 1.0/21% (3) | AVL(H) 1.6/25% (3) | HUL(A) 1.4/27% (3) | EVE(H) 1.7/30% (3) |
| ★ LEE | EVE(H) 1.9/41% (3) | MCI(H) 1.5/28% (4) | TOT(A) 1.1/32% (3) | CHE(H) 1.8/36% (3) | COV(A) 1.7/39% (2) | BOU(H) 1.6/33% (3) | EVE(A) 1.5/33% (3) | AVL(H) 1.8/37% (3) |
| EVE | LEE(A) 0.9/15% (4) | AVL(H) 1.5/24% (3) | COV(A) 1.4/26% (2) | BRE(H) 1.5/20% (3) | LIV(A) 1.1/12% (4) | NEW(H) 1.6/29% (3) | LEE(H) 1.1/22% (3) | SUN(A) 1.2/18% (3) |
| TOT | MCI(A) 1.0/18% (5) | FUL(A) 1.4/33% (2) | LEE(H) 1.1/32% (3) | CRY(A) 1.6/31% (2) | SUN(H) 1.5/36% (2) | IPS(A) 1.5/34% (2) | MCI(H) 1.3/25% (4) | BHA(A) 1.1/18% (4) |
| ★ NEW | CHE(A) 1.2/16% (4) | MUN(A) 1.4/13% (3) | FUL(H) 1.7/31% (2) | ARS(A) 0.8/12% (5) | BHA(H) 1.3/16% (4) | EVE(A) 1.2/20% (3) | CHE(H) 1.5/23% (3) | MCI(A) 1.0/10% (5) |
| CRY | BRE(A) 1.2/9% (4) | CHE(H) 1.4/17% (3) | LIV(A) 1.0/7% (4) | TOT(H) 1.2/20% (3) | HUL(A) 1.2/19% (3) | COV(H) 1.7/27% (2) | BRE(H) 1.5/14% (3) | BOU(A) 1.1/8% (3) |
| IPS | ARS(A) 0.8/8% (5) | COV(H) 1.6/29% (2) | BOU(A) 1.0/10% (3) | HUL(H) 1.4/28% (3) | AVL(A) 1.1/12% (3) | TOT(H) 1.1/22% (3) | ARS(H) 0.9/14% (4) | CHE(A) 1.1/12% (4) |
| FUL | NFO(A) 1.0/12% (3) | TOT(H) 1.1/25% (3) | NEW(A) 1.2/19% (3) | AVL(H) 1.4/21% (3) | BOU(A) 1.0/11% (3) | MCI(H) 1.2/14% (4) | NFO(H) 1.3/19% (2) | ARS(A) 0.8/10% (5) |
| COV | LIV(A) 0.9/9% (4) | IPS(A) 1.2/21% (2) | EVE(H) 1.3/24% (3) | SUN(A) 1.0/15% (3) | LEE(H) 0.9/19% (3) | CRY(A) 1.3/19% (2) | LIV(H) 1.1/15% (4) | BRE(A) 1.0/11% (4) |
| ★ HUL | SUN(A) 1.0/18% (3) | NFO(A) 0.9/14% (3) | ARS(H) 0.9/18% (4) | IPS(A) 1.3/24% (2) | CRY(H) 1.7/29% (2) | BHA(A) 0.9/10% (4) | SUN(H) 1.3/25% (2) | LIV(A) 0.9/11% (4) |
