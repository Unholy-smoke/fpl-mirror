# Fixture model v0.2 — GW20–27

**Generated** 2027-01-02 18:56 UTC from mirror `2027-01-02T18:55:23Z`.
**Observed** 19 gameweek(s) — [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19]. With k=6 pseudo-matches, ratings are **24% prior / 76% data** for the 14 clubs on 19 matches, and **25% / 75%** for the 6 on 18. That weight shifts toward data every week.

League mean xG per team-match **1.53**; home 1.70 / away 1.36 at an assumed home advantage of ×1.25.

> **Read this as a first iteration, not an oracle.** The prior mapping and home advantage are assumptions to be
> refit around GW10. Ratings are mostly prior right now *by design* — that is what stops one bad afternoon
> becoming a permanent verdict. Fewest matches: AVL, BOU, CHE, MCI, NEW, TOT on 18.

## Next 8 gameweeks

**xG / CS** = expected goals created and expected clean sheets over GW20–23, **summed** not averaged. **Att** is opponent-adjusted, with the *(raw)* unadjusted per-game figure beside it — the gap between them is how flattering the fixtures have been. **Def** is the xG a club concedes relative to average, so *lower is better*. Both are centred on 1.00. **G−xG** is finishing over/underperformance so far — not in the model, shown to see whether it is worth adding. ★ = Ben owns a player, per picks-latest.json = GW19 squad, the last FINISHED gameweek; it may not be the current squad. Pass --squad for the live one.

| Club | Att *(raw)* | Def | xG20–23 | CS20–23 | xG20–27 | CS20–27 | G−xG | Owned |
|---|---|---|---|---|---|---|---|---|
| ★ LIV | 1.26 *(1.31)* | 0.88 | **8.77** | 1.15 | 15.71 | 2.31 | -7.2 | Jacquet, Wirtz, Szoboszlai |
| ★ ARS | 1.21 *(1.18)* | 0.71 | **7.50** | 1.40 | 15.62 | 2.80 | -1.3 | Raya, Gabriel, Ødegaard |
| BHA | 1.28 *(1.34)* | 0.92 | **7.50** | 0.88 | 15.72 | 2.08 | +1.9 |  |
| BOU | 1.15 *(1.21)* | 0.91 | **7.48** | 1.07 | 14.75 | 2.13 | -9.4 |  |
| AVL | 1.02 *(1.07)* | 1.04 | **7.21** | 0.99 | 12.86 | 1.78 | +3.6 |  |
| MUN | 1.12 *(1.17)* | 1.17 | **6.93** | 0.62 | 13.24 | 1.22 | -7.0 |  |
| ★ BRE | 1.15 *(1.16)* | 1.05 | **6.79** | 0.70 | 14.34 | 1.62 | +2.4 | Thiago, Kayode |
| ★ NFO | 1.07 *(1.08)* | 0.90 | **6.23** | 1.01 | 13.46 | 2.06 | -11.5 | Gibbs-White |
| ★ CHE | 1.02 *(1.00)* | 0.96 | **6.13** | 0.97 | 12.81 | 1.93 | +9.3 | João Pedro |
| ★ MCI | 1.23 *(1.26)* | 0.83 | **6.12** | 0.94 | 13.46 | 2.25 | -0.8 | Haaland |
| LEE | 1.06 *(1.07)* | 0.73 | **6.12** | 1.40 | 12.79 | 2.79 | -1.0 |  |
| TOT | 0.91 *(0.92)* | 0.81 | **5.72** | 1.31 | 11.00 | 2.35 | -6.3 |  |
| EVE | 0.86 *(0.82)* | 1.03 | **5.53** | 0.83 | 10.66 | 1.77 | -4.9 |  |
| ★ SUN | 0.90 *(0.84)* | 0.98 | **5.39** | 0.97 | 11.56 | 2.08 | -8.6 | Hume, Ahoka, O'Nien |
| NEW | 0.87 *(0.83)* | 1.08 | **5.28** | 0.69 | 10.45 | 1.40 | +5.2 |  |
| ★ IPS | 0.76 *(0.71)* | 1.22 | **4.97** | 0.80 | 9.12 | 1.40 | -2.6 | Walton |
| CRY | 0.87 *(0.86)* | 1.35 | **4.92** | 0.58 | 10.77 | 1.23 | +2.1 |  |
| FUL | 0.82 *(0.82)* | 1.16 | **4.79** | 0.72 | 9.01 | 1.33 | -8.0 |  |
| HUL | 0.74 *(0.67)* | 1.07 | **4.72** | 0.85 | 8.80 | 1.48 | +4.6 |  |
| COV | 0.73 *(0.70)* | 1.20 | **4.36** | 0.79 | 8.97 | 1.33 | -0.5 |  |

## The same fixtures, priced

Expected goals **for** the club, and its clean-sheet probability, fixture by fixture. FDR in brackets for comparison — note where they disagree.

| Club | GW20 | GW21 | GW22 | GW23 | GW24 | GW25 | GW26 | GW27 |
|---|---|---|---|---|---|---|---|---|
| ★ LIV | SUN(A) 1.7/26% (3) | CRY(H) 2.9/35% (2) | MUN(A) 2.0/19% (3) | EVE(H) 2.2/35% (3) | ARS(A) 1.2/16% (5) | COV(A) 2.1/33% (2) | HUL(H) 2.3/41% (3) | TOT(A) 1.4/26% (3) |
| ★ ARS | BRE(H) 2.2/33% (3) | HUL(A) 1.8/41% (3) | NEW(H) 2.2/43% (3) | MCI(A) 1.4/23% (5) | LIV(H) 1.8/30% (4) | IPS(A) 2.0/40% (2) | FUL(H) 2.4/45% (2) | MUN(A) 1.9/26% (3) |
| BHA | BOU(H) 2.0/24% (3) | BRE(A) 1.8/17% (4) | MCI(H) 1.8/22% (4) | NEW(A) 1.9/26% (3) | HUL(H) 2.3/40% (3) | MUN(A) 2.0/17% (3) | TOT(H) 1.8/32% (3) | IPS(A) 2.1/30% (2) |
| BOU | BHA(A) 1.4/14% (4) | IPS(H) 2.4/39% (2) | NFO(A) 1.4/19% (3) | FUL(H) 2.3/36% (2) | LEE(A) 1.1/19% (4) | AVL(A) 1.6/20% (3) | CRY(H) 2.6/34% (2) | COV(A) 1.9/32% (2) |
| AVL | EVE(A) 1.4/22% (3) | MUN(H) 2.0/20% (2) | FUL(A) 1.6/23% (2) | IPS(H) 2.1/34% (2) | SUN(A) 1.4/20% (3) | BOU(H) 1.6/20% (3) | LEE(A) 1.0/15% (4) | CHE(H) 1.7/24% (3) |
| MUN | NEW(H) 2.1/25% (3) | AVL(A) 1.6/13% (3) | LIV(H) 1.7/14% (4) | BRE(A) 1.6/10% (4) | CHE(H) 1.8/20% (3) | BHA(H) 1.7/13% (4) | NFO(A) 1.4/12% (3) | ARS(H) 1.4/15% (4) |
| ★ BRE | ARS(A) 1.1/12% (5) | BHA(H) 1.8/16% (4) | EVE(A) 1.6/21% (3) | MUN(H) 2.3/20% (2) | NFO(A) 1.4/15% (3) | CRY(A) 2.1/21% (2) | COV(H) 2.3/35% (2) | NEW(A) 1.7/21% (3) |
| ★ NFO | HUL(H) 1.9/40% (3) | MCI(A) 1.2/15% (5) | BOU(H) 1.7/25% (3) | CHE(A) 1.4/21% (4) | BRE(H) 1.9/24% (3) | FUL(A) 1.7/29% (2) | MUN(H) 2.1/25% (2) | EVE(A) 1.5/27% (3) |
| ★ CHE | CRY(A) 1.9/24% (2) | SUN(H) 1.7/31% (2) | LEE(A) 1.0/18% (4) | NFO(H) 1.6/25% (2) | MUN(A) 1.6/16% (3) | NEW(A) 1.5/24% (3) | IPS(H) 2.1/37% (2) | AVL(A) 1.4/19% (3) |
| ★ MCI | LEE(A) 1.2/22% (4) | NFO(H) 1.9/30% (2) | BHA(A) 1.5/16% (4) | ARS(H) 1.5/25% (4) | FUL(A) 1.9/31% (2) | TOT(A) 1.3/28% (3) | NEW(H) 2.3/37% (3) | HUL(A) 1.8/35% (3) |
| LEE | MCI(H) 1.5/30% (4) | TOT(A) 1.2/33% (3) | CHE(H) 1.7/37% (3) | COV(A) 1.7/41% (2) | BOU(H) 1.6/32% (3) | EVE(A) 1.5/34% (3) | AVL(H) 1.9/36% (3) | FUL(A) 1.7/36% (2) |
| TOT | FUL(A) 1.4/33% (2) | LEE(H) 1.1/31% (3) | CRY(A) 1.7/30% (2) | SUN(H) 1.5/37% (2) | IPS(A) 1.5/35% (2) | MCI(H) 1.3/26% (4) | BHA(A) 1.1/17% (4) | LIV(H) 1.4/25% (4) |
| EVE | AVL(H) 1.5/24% (3) | COV(A) 1.4/28% (2) | BRE(H) 1.5/20% (3) | LIV(A) 1.0/11% (4) | NEW(H) 1.6/30% (3) | LEE(H) 1.1/23% (3) | SUN(A) 1.1/20% (3) | NFO(H) 1.3/22% (2) |
| ★ SUN | LIV(H) 1.4/19% (4) | CHE(A) 1.2/18% (4) | COV(H) 1.8/38% (2) | TOT(A) 1.0/22% (3) | AVL(H) 1.6/26% (3) | HUL(A) 1.3/29% (3) | EVE(H) 1.6/32% (3) | CRY(A) 1.7/24% (2) |
| NEW | MUN(A) 1.4/13% (3) | FUL(H) 1.7/30% (2) | ARS(A) 0.8/11% (5) | BHA(H) 1.4/15% (4) | EVE(A) 1.2/20% (3) | CHE(H) 1.4/22% (3) | MCI(A) 1.0/10% (5) | BRE(H) 1.5/18% (3) |
| ★ IPS | COV(H) 1.6/30% (2) | BOU(A) 0.9/9% (3) | HUL(H) 1.4/29% (3) | AVL(A) 1.1/12% (3) | TOT(H) 1.0/22% (3) | ARS(H) 0.9/13% (4) | CHE(A) 1.0/12% (4) | BHA(H) 1.2/12% (4) |
| CRY | CHE(H) 1.4/15% (3) | LIV(A) 1.0/6% (4) | TOT(H) 1.2/19% (3) | HUL(A) 1.3/18% (3) | COV(H) 1.8/26% (2) | BRE(H) 1.5/12% (3) | BOU(A) 1.1/7% (3) | SUN(H) 1.4/19% (2) |
| FUL | TOT(H) 1.1/24% (3) | NEW(A) 1.2/18% (3) | AVL(H) 1.5/20% (3) | BOU(A) 1.0/10% (3) | MCI(H) 1.2/14% (4) | NFO(H) 1.3/18% (2) | ARS(A) 0.8/9% (5) | LEE(H) 1.0/19% (3) |
| HUL | NFO(A) 0.9/14% (3) | ARS(H) 0.9/17% (4) | IPS(A) 1.2/25% (2) | CRY(H) 1.7/28% (2) | BHA(A) 0.9/10% (4) | SUN(H) 1.2/27% (2) | LIV(A) 0.9/10% (4) | MCI(H) 1.0/17% (4) |
| COV | IPS(A) 1.2/21% (2) | EVE(H) 1.3/24% (3) | SUN(A) 1.0/16% (3) | LEE(H) 0.9/18% (3) | CRY(A) 1.3/17% (2) | LIV(H) 1.1/13% (4) | BRE(A) 1.0/10% (4) | BOU(H) 1.1/15% (3) |
