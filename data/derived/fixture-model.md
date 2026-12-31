# Fixture model v0.2 — GW19–26

**Generated** 2026-12-31 21:35 UTC from mirror `2026-12-31T21:34:36Z`.
**Observed** 18 gameweek(s) — [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18]. With k=6 pseudo-matches, ratings are **25% prior / 75% data** for all 20 clubs on 18 matches. That weight shifts toward data every week.

League mean xG per team-match **1.53**; home 1.70 / away 1.36 at an assumed home advantage of ×1.25.

> **Read this as a first iteration, not an oracle.** The prior mapping and home advantage are assumptions to be
> refit around GW10. Ratings are mostly prior right now *by design* — that is what stops one bad afternoon
> becoming a permanent verdict.

## Next 8 gameweeks

**xG / CS** = expected goals created and expected clean sheets over GW19–22, **summed** not averaged. **Att** is opponent-adjusted, with the *(raw)* unadjusted per-game figure beside it — the gap between them is how flattering the fixtures have been. **Def** is the xG a club concedes relative to average, so *lower is better*. Both are centred on 1.00. **G−xG** is finishing over/underperformance so far — not in the model, shown to see whether it is worth adding. ★ = Ben owns a player, per picks-latest.json = GW18 squad, the last FINISHED gameweek; it may not be the current squad. Pass --squad for the live one.

| Club | Att *(raw)* | Def | xG19–22 | CS19–22 | xG19–26 | CS19–26 | G−xG | Owned |
|---|---|---|---|---|---|---|---|---|
| ★ LIV | 1.25 *(1.29)* | 0.90 | **9.10** | 1.20 | 16.83 | 2.41 | -6.5 | Wirtz, Jacquet |
| ★ ARS | 1.23 *(1.19)* | 0.71 | **8.73** | 1.65 | 16.53 | 3.02 | -1.8 | Raya, Ødegaard, Havertz |
| ★ BHA | 1.27 *(1.33)* | 0.91 | **8.02** | 0.88 | 15.98 | 2.04 | +0.4 | De Cuyper, Groß |
| ★ BOU | 1.14 *(1.21)* | 0.91 | **7.27** | 1.00 | 14.91 | 2.12 | -9.4 | Hill |
| ★ NFO | 1.08 *(1.09)* | 0.91 | **7.06** | 1.15 | 14.21 | 2.13 | -11.1 | Gibbs-White |
| ★ BRE | 1.14 *(1.11)* | 1.00 | **7.03** | 0.86 | 15.08 | 1.85 | +1.4 | Kayode |
| MUN | 1.11 *(1.18)* | 1.17 | **6.71** | 0.60 | 13.15 | 1.16 | -7.5 |  |
| CHE | 1.02 *(1.01)* | 0.96 | **6.44** | 1.06 | 13.26 | 2.08 | +9.3 |  |
| ★ AVL | 1.02 *(1.07)* | 1.04 | **6.35** | 0.79 | 12.50 | 1.68 | +3.6 | N.Jackson |
| ★ MCI | 1.23 *(1.26)* | 0.83 | **6.32** | 1.05 | 13.37 | 2.26 | -0.8 | Haaland |
| ★ LEE | 1.05 *(1.05)* | 0.73 | **6.16** | 1.41 | 12.80 | 2.83 | -1.8 | Muharemović |
| SUN | 0.91 *(0.84)* | 1.00 | **6.12** | 1.09 | 11.65 | 2.14 | -7.2 |  |
| EVE | 0.87 *(0.84)* | 1.02 | **5.29** | 0.88 | 10.20 | 1.73 | -5.2 |  |
| TOT | 0.90 *(0.92)* | 0.80 | **5.23** | 1.15 | 10.68 | 2.31 | -6.3 |  |
| ★ NEW | 0.87 *(0.83)* | 1.08 | **5.08** | 0.69 | 10.02 | 1.37 | +5.2 | Barnes |
| FUL | 0.83 *(0.84)* | 1.18 | **4.83** | 0.72 | 9.10 | 1.22 | -7.2 |  |
| IPS | 0.76 *(0.72)* | 1.24 | **4.62** | 0.73 | 8.66 | 1.31 | -1.9 |  |
| CRY | 0.83 *(0.81)* | 1.34 | **4.62** | 0.48 | 9.95 | 1.13 | +0.6 |  |
| COV | 0.74 *(0.72)* | 1.20 | **4.45** | 0.69 | 8.86 | 1.28 | -1.0 |  |
| ★ HUL | 0.75 *(0.69)* | 1.08 | **4.14** | 0.74 | 8.99 | 1.50 | +4.1 | Tzolakis |

## The same fixtures, priced

Expected goals **for** the club, and its clean-sheet probability, fixture by fixture. FDR in brackets for comparison — note where they disagree.

| Club | GW19 | GW20 | GW21 | GW22 | GW23 | GW24 | GW25 | GW26 |
|---|---|---|---|---|---|---|---|---|
| ★ LIV | COV(H) 2.6/40% (2) | SUN(A) 1.7/25% (3) | CRY(H) 2.8/36% (2) | MUN(A) 2.0/18% (3) | EVE(H) 2.2/35% (3) | ARS(A) 1.2/15% (5) | COV(A) 2.0/32% (2) | HUL(H) 2.3/40% (3) |
| ★ ARS | IPS(H) 2.6/48% (2) | BRE(H) 2.1/33% (3) | HUL(A) 1.8/40% (3) | NEW(H) 2.3/43% (3) | MCI(A) 1.4/23% (5) | LIV(H) 1.9/30% (4) | IPS(A) 2.1/40% (2) | FUL(H) 2.5/45% (2) |
| ★ BHA | MUN(H) 2.5/25% (2) | BOU(H) 2.0/24% (3) | BRE(A) 1.7/17% (4) | MCI(H) 1.8/22% (4) | NEW(A) 1.9/26% (3) | HUL(H) 2.3/39% (3) | MUN(A) 2.0/18% (3) | TOT(H) 1.7/33% (3) |
| ★ BOU | AVL(H) 2.0/28% (3) | BHA(A) 1.4/14% (4) | IPS(H) 2.4/39% (2) | NFO(A) 1.4/19% (3) | FUL(H) 2.3/36% (2) | LEE(A) 1.1/20% (4) | AVL(A) 1.6/21% (3) | CRY(H) 2.6/36% (2) |
| ★ NFO | FUL(H) 2.2/36% (2) | HUL(H) 2.0/39% (3) | MCI(A) 1.2/15% (5) | BOU(H) 1.7/24% (3) | CHE(A) 1.4/21% (4) | BRE(H) 1.8/24% (3) | FUL(A) 1.7/28% (2) | MUN(H) 2.1/25% (2) |
| ★ BRE | CRY(H) 2.6/33% (2) | ARS(A) 1.1/12% (5) | BHA(H) 1.8/18% (4) | EVE(A) 1.6/23% (3) | MUN(H) 2.3/22% (2) | NFO(A) 1.4/16% (3) | CRY(A) 2.1/25% (2) | COV(H) 2.3/37% (2) |
| MUN | BHA(A) 1.4/8% (4) | NEW(H) 2.0/25% (3) | AVL(A) 1.6/13% (3) | LIV(H) 1.7/14% (4) | BRE(A) 1.5/10% (4) | CHE(H) 1.8/20% (3) | BHA(H) 1.7/13% (4) | NFO(A) 1.4/12% (3) |
| CHE | NEW(H) 1.9/32% (3) | CRY(A) 1.8/26% (2) | SUN(H) 1.7/30% (2) | LEE(A) 1.0/18% (4) | NFO(H) 1.6/24% (2) | MUN(A) 1.6/16% (3) | NEW(A) 1.5/24% (3) | IPS(H) 2.1/37% (2) |
| ★ AVL | BOU(A) 1.3/13% (3) | EVE(A) 1.4/22% (3) | MUN(H) 2.0/21% (2) | FUL(A) 1.6/23% (2) | IPS(H) 2.2/34% (2) | SUN(A) 1.4/20% (3) | BOU(H) 1.6/20% (3) | LEE(A) 1.0/16% (4) |
| ★ MCI | TOT(H) 1.7/36% (3) | LEE(A) 1.2/23% (4) | NFO(H) 1.9/29% (2) | BHA(A) 1.5/17% (4) | ARS(H) 1.5/25% (4) | FUL(A) 2.0/31% (2) | TOT(A) 1.3/28% (3) | NEW(H) 2.3/38% (3) |
| ★ LEE | EVE(H) 1.8/42% (3) | MCI(H) 1.5/29% (4) | TOT(A) 1.1/33% (3) | CHE(H) 1.7/36% (3) | COV(A) 1.7/40% (2) | BOU(H) 1.6/32% (3) | EVE(A) 1.5/34% (3) | AVL(H) 1.9/36% (3) |
| SUN | HUL(H) 1.7/36% (3) | LIV(H) 1.4/18% (4) | CHE(A) 1.2/18% (4) | COV(H) 1.9/37% (2) | TOT(A) 1.0/22% (3) | AVL(H) 1.6/25% (3) | HUL(A) 1.3/28% (3) | EVE(H) 1.6/31% (3) |
| EVE | LEE(A) 0.9/16% (4) | AVL(H) 1.5/24% (3) | COV(A) 1.4/28% (2) | BRE(H) 1.5/21% (3) | LIV(A) 1.1/11% (4) | NEW(H) 1.6/30% (3) | LEE(H) 1.1/23% (3) | SUN(A) 1.2/20% (3) |
| TOT | MCI(A) 1.0/19% (5) | FUL(A) 1.4/32% (2) | LEE(H) 1.1/32% (3) | CRY(A) 1.6/32% (2) | SUN(H) 1.5/37% (2) | IPS(A) 1.5/35% (2) | MCI(H) 1.3/26% (4) | BHA(A) 1.1/18% (4) |
| ★ NEW | CHE(A) 1.1/15% (4) | MUN(A) 1.4/13% (3) | FUL(H) 1.7/30% (2) | ARS(A) 0.8/10% (5) | BHA(H) 1.3/15% (4) | EVE(A) 1.2/20% (3) | CHE(H) 1.4/22% (3) | MCI(A) 1.0/11% (5) |
| FUL | NFO(A) 1.0/11% (3) | TOT(H) 1.1/24% (3) | NEW(A) 1.2/18% (3) | AVL(H) 1.5/19% (3) | BOU(A) 1.0/10% (3) | MCI(H) 1.2/14% (4) | NFO(H) 1.3/18% (2) | ARS(A) 0.8/9% (5) |
| IPS | ARS(A) 0.7/8% (5) | COV(H) 1.6/29% (2) | BOU(A) 0.9/9% (3) | HUL(H) 1.4/28% (3) | AVL(A) 1.1/12% (3) | TOT(H) 1.0/22% (3) | ARS(H) 0.9/13% (4) | CHE(A) 1.0/12% (4) |
| CRY | BRE(A) 1.1/8% (4) | CHE(H) 1.4/16% (3) | LIV(A) 1.0/6% (4) | TOT(H) 1.1/19% (3) | HUL(A) 1.2/18% (3) | COV(H) 1.7/26% (2) | BRE(H) 1.4/13% (3) | BOU(A) 1.0/7% (3) |
| COV | LIV(A) 0.9/8% (4) | IPS(A) 1.2/21% (2) | EVE(H) 1.3/24% (3) | SUN(A) 1.0/16% (3) | LEE(H) 0.9/18% (3) | CRY(A) 1.3/18% (2) | LIV(H) 1.1/13% (4) | BRE(A) 1.0/10% (4) |
| ★ HUL | SUN(A) 1.0/19% (3) | NFO(A) 0.9/14% (3) | ARS(H) 0.9/17% (4) | IPS(A) 1.3/25% (2) | CRY(H) 1.7/30% (2) | BHA(A) 0.9/10% (4) | SUN(H) 1.3/26% (2) | LIV(A) 0.9/10% (4) |
