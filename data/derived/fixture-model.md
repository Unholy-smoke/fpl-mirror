# Fixture model v0.2 — GW19–26

**Generated** 2026-12-29 20:46 UTC from mirror `2026-12-29T20:44:51Z`.
**Observed** 17 gameweek(s) — [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17]. With k=6 pseudo-matches, ratings are **26% prior / 74% data** for all 20 clubs on 17 matches. That weight shifts toward data every week.

League mean xG per team-match **1.52**; home 1.69 / away 1.36 at an assumed home advantage of ×1.25.

> **Read this as a first iteration, not an oracle.** The prior mapping and home advantage are assumptions to be
> refit around GW10. Ratings are mostly prior right now *by design* — that is what stops one bad afternoon
> becoming a permanent verdict.

## Next 8 gameweeks

**xG / CS** = expected goals created and expected clean sheets over GW19–22, **summed** not averaged. **Att** is opponent-adjusted, with the *(raw)* unadjusted per-game figure beside it — the gap between them is how flattering the fixtures have been. **Def** is the xG a club concedes relative to average, so *lower is better*. Both are centred on 1.00. **G−xG** is finishing over/underperformance so far — not in the model, shown to see whether it is worth adding. ★ = Ben owns a player, per picks-latest.json = GW18 squad, the last FINISHED gameweek; it may not be the current squad. Pass --squad for the live one.

| Club | Att *(raw)* | Def | xG19–22 | CS19–22 | xG19–26 | CS19–26 | G−xG | Owned |
|---|---|---|---|---|---|---|---|---|
| ★ LIV | 1.21 *(1.24)* | 0.88 | **8.71** | 1.20 | 16.11 | 2.43 | -8.2 | Wirtz, Jacquet |
| ★ ARS | 1.20 *(1.15)* | 0.71 | **8.42** | 1.64 | 15.90 | 3.02 | -0.7 | Raya, Ødegaard, Havertz |
| ★ BHA | 1.28 *(1.36)* | 0.88 | **8.23** | 0.93 | 16.24 | 2.13 | +0.8 | De Cuyper, Groß |
| ★ BOU | 1.12 *(1.17)* | 0.93 | **6.94** | 0.96 | 14.28 | 2.06 | -8.3 | Hill |
| ★ NFO | 1.07 *(1.08)* | 0.90 | **6.93** | 1.15 | 14.09 | 2.15 | -11.0 | Gibbs-White |
| ★ BRE | 1.11 *(1.08)* | 1.01 | **6.78** | 0.84 | 14.60 | 1.80 | +1.1 | Kayode |
| MUN | 1.13 *(1.19)* | 1.21 | **6.62** | 0.58 | 13.15 | 1.10 | -7.9 |  |
| ★ MCI | 1.27 *(1.32)* | 0.84 | **6.51** | 1.06 | 13.69 | 2.29 | -0.3 | Haaland |
| CHE | 1.01 *(0.99)* | 1.00 | **6.42** | 1.00 | 13.21 | 1.95 | +7.3 |  |
| ★ AVL | 1.00 *(1.05)* | 1.00 | **6.33** | 0.83 | 12.42 | 1.77 | +3.9 | N.Jackson |
| SUN | 0.94 *(0.88)* | 1.01 | **6.26** | 1.07 | 11.94 | 2.10 | -6.9 |  |
| ★ LEE | 1.03 *(1.02)* | 0.76 | **6.19** | 1.34 | 12.69 | 2.70 | -4.5 | Muharemović |
| EVE | 0.89 *(0.86)* | 1.06 | **5.35** | 0.86 | 10.37 | 1.68 | -4.3 |  |
| ★ NEW | 0.86 *(0.82)* | 1.06 | **5.10** | 0.71 | 10.07 | 1.40 | +4.8 | Barnes |
| TOT | 0.88 *(0.88)* | 0.81 | **5.05** | 1.13 | 10.32 | 2.25 | -4.8 |  |
| CRY | 0.85 *(0.84)* | 1.31 | **4.78** | 0.53 | 10.21 | 1.19 | +1.2 |  |
| IPS | 0.79 *(0.76)* | 1.23 | **4.76** | 0.74 | 8.94 | 1.35 | -1.8 |  |
| FUL | 0.82 *(0.85)* | 1.15 | **4.72** | 0.78 | 8.97 | 1.31 | -7.1 |  |
| COV | 0.75 *(0.73)* | 1.18 | **4.51** | 0.69 | 8.95 | 1.33 | -1.0 |  |
| ★ HUL | 0.78 *(0.72)* | 1.06 | **4.29** | 0.75 | 9.25 | 1.52 | +4.2 | Tzolakis |

## The same fixtures, priced

Expected goals **for** the club, and its clean-sheet probability, fixture by fixture. FDR in brackets for comparison — note where they disagree.

| Club | GW19 | GW20 | GW21 | GW22 | GW23 | GW24 | GW25 | GW26 |
|---|---|---|---|---|---|---|---|---|
| ★ LIV | COV(H) 2.4/41% (2) | SUN(A) 1.7/24% (3) | CRY(H) 2.7/36% (2) | MUN(A) 2.0/18% (3) | EVE(H) 2.2/35% (3) | ARS(A) 1.2/17% (5) | COV(A) 1.9/33% (2) | HUL(H) 2.2/39% (3) |
| ★ ARS | IPS(H) 2.5/47% (2) | BRE(H) 2.0/34% (3) | HUL(A) 1.7/39% (3) | NEW(H) 2.2/44% (3) | MCI(A) 1.4/22% (5) | LIV(H) 1.8/31% (4) | IPS(A) 2.0/39% (2) | FUL(H) 2.3/45% (2) |
| ★ BHA | MUN(H) 2.6/26% (2) | BOU(H) 2.0/26% (3) | BRE(A) 1.8/19% (4) | MCI(H) 1.8/22% (4) | NEW(A) 1.8/28% (3) | HUL(H) 2.3/39% (3) | MUN(A) 2.1/18% (3) | TOT(H) 1.8/35% (3) |
| ★ BOU | AVL(H) 1.9/28% (3) | BHA(A) 1.3/13% (4) | IPS(H) 2.3/37% (2) | NFO(A) 1.4/18% (3) | FUL(H) 2.2/35% (2) | LEE(A) 1.2/20% (4) | AVL(A) 1.5/20% (3) | CRY(H) 2.5/34% (2) |
| ★ NFO | FUL(H) 2.1/37% (2) | HUL(H) 1.9/38% (3) | MCI(A) 1.2/14% (5) | BOU(H) 1.7/25% (3) | CHE(A) 1.5/21% (4) | BRE(H) 1.8/26% (3) | FUL(A) 1.7/28% (2) | MUN(H) 2.2/25% (2) |
| ★ BRE | CRY(H) 2.5/31% (2) | ARS(A) 1.1/13% (5) | BHA(H) 1.7/17% (4) | EVE(A) 1.6/22% (3) | MUN(H) 2.3/21% (2) | NFO(A) 1.4/16% (3) | CRY(A) 2.0/23% (2) | COV(H) 2.2/36% (2) |
| MUN | BHA(A) 1.4/7% (4) | NEW(H) 2.0/24% (3) | AVL(A) 1.5/13% (3) | LIV(H) 1.7/14% (4) | BRE(A) 1.5/10% (4) | CHE(H) 1.9/19% (3) | BHA(H) 1.7/12% (4) | NFO(A) 1.4/11% (3) |
| ★ MCI | TOT(H) 1.7/37% (3) | LEE(A) 1.3/23% (4) | NFO(H) 1.9/30% (2) | BHA(A) 1.5/16% (4) | ARS(H) 1.5/26% (4) | FUL(A) 2.0/31% (2) | TOT(A) 1.4/29% (3) | NEW(H) 2.3/37% (3) |
| CHE | NEW(H) 1.8/31% (3) | CRY(A) 1.8/24% (2) | SUN(H) 1.7/28% (2) | LEE(A) 1.0/17% (4) | NFO(H) 1.5/23% (2) | MUN(A) 1.7/15% (3) | NEW(A) 1.5/23% (3) | IPS(H) 2.1/34% (2) |
| ★ AVL | BOU(A) 1.3/15% (3) | EVE(A) 1.4/22% (3) | MUN(H) 2.1/22% (2) | FUL(A) 1.6/25% (2) | IPS(H) 2.1/34% (2) | SUN(A) 1.4/20% (3) | BOU(H) 1.6/22% (3) | LEE(A) 1.0/17% (4) |
| SUN | HUL(H) 1.7/34% (3) | LIV(H) 1.4/19% (4) | CHE(A) 1.3/18% (4) | COV(H) 1.9/36% (2) | TOT(A) 1.0/22% (3) | AVL(H) 1.6/25% (3) | HUL(A) 1.4/26% (3) | EVE(H) 1.7/30% (3) |
| ★ LEE | EVE(H) 1.8/40% (3) | MCI(H) 1.5/27% (4) | TOT(A) 1.1/32% (3) | CHE(H) 1.7/35% (3) | COV(A) 1.6/38% (2) | BOU(H) 1.6/31% (3) | EVE(A) 1.5/32% (3) | AVL(H) 1.8/35% (3) |
| EVE | LEE(A) 0.9/16% (4) | AVL(H) 1.5/24% (3) | COV(A) 1.4/26% (2) | BRE(H) 1.5/20% (3) | LIV(A) 1.1/12% (4) | NEW(H) 1.6/29% (3) | LEE(H) 1.1/23% (3) | SUN(A) 1.2/18% (3) |
| ★ NEW | CHE(A) 1.2/16% (4) | MUN(A) 1.4/13% (3) | FUL(H) 1.7/31% (2) | ARS(A) 0.8/12% (5) | BHA(H) 1.3/16% (4) | EVE(A) 1.2/20% (3) | CHE(H) 1.5/23% (3) | MCI(A) 1.0/10% (5) |
| TOT | MCI(A) 1.0/18% (5) | FUL(A) 1.4/32% (2) | LEE(H) 1.1/32% (3) | CRY(A) 1.6/31% (2) | SUN(H) 1.5/36% (2) | IPS(A) 1.5/34% (2) | MCI(H) 1.2/25% (4) | BHA(A) 1.0/17% (4) |
| CRY | BRE(A) 1.2/8% (4) | CHE(H) 1.4/17% (3) | LIV(A) 1.0/7% (4) | TOT(H) 1.2/21% (3) | HUL(A) 1.2/18% (3) | COV(H) 1.7/27% (2) | BRE(H) 1.5/14% (3) | BOU(A) 1.1/8% (3) |
| IPS | ARS(A) 0.8/8% (5) | COV(H) 1.6/29% (2) | BOU(A) 1.0/10% (3) | HUL(H) 1.4/27% (3) | AVL(A) 1.1/12% (3) | TOT(H) 1.1/23% (3) | ARS(H) 0.9/14% (4) | CHE(A) 1.1/12% (4) |
| FUL | NFO(A) 1.0/12% (3) | TOT(H) 1.1/26% (3) | NEW(A) 1.2/19% (3) | AVL(H) 1.4/21% (3) | BOU(A) 1.0/11% (3) | MCI(H) 1.2/14% (4) | NFO(H) 1.3/19% (2) | ARS(A) 0.8/10% (5) |
| COV | LIV(A) 0.9/9% (4) | IPS(A) 1.2/21% (2) | EVE(H) 1.3/24% (3) | SUN(A) 1.0/15% (3) | LEE(H) 1.0/19% (3) | CRY(A) 1.3/18% (2) | LIV(H) 1.1/15% (4) | BRE(A) 1.0/11% (4) |
| ★ HUL | SUN(A) 1.1/18% (3) | NFO(A) 1.0/15% (3) | ARS(H) 0.9/18% (4) | IPS(A) 1.3/24% (2) | CRY(H) 1.7/30% (2) | BHA(A) 0.9/10% (4) | SUN(H) 1.3/26% (2) | LIV(A) 0.9/12% (4) |
