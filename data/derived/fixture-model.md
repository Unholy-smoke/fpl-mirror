# Fixture model v0.2 — GW20–27

**Generated** 2027-01-02 14:26 UTC from mirror `2027-01-02T14:25:38Z`.
**Observed** 19 gameweek(s) — [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19]. With k=6 pseudo-matches, ratings are **24% prior / 76% data** for the 2 clubs on 19 matches, and **25% / 75%** for the 18 on 18. That weight shifts toward data every week.

League mean xG per team-match **1.53**; home 1.70 / away 1.36 at an assumed home advantage of ×1.25.

> **Read this as a first iteration, not an oracle.** The prior mapping and home advantage are assumptions to be
> refit around GW10. Ratings are mostly prior right now *by design* — that is what stops one bad afternoon
> becoming a permanent verdict. Fewest matches: ARS, AVL, BOU, BRE, BHA, CHE, COV, CRY, FUL, HUL, IPS, LIV, MCI, MUN, NEW, NFO, TOT, SUN on 18.

## Next 8 gameweeks

**xG / CS** = expected goals created and expected clean sheets over GW20–23, **summed** not averaged. **Att** is opponent-adjusted, with the *(raw)* unadjusted per-game figure beside it — the gap between them is how flattering the fixtures have been. **Def** is the xG a club concedes relative to average, so *lower is better*. Both are centred on 1.00. **G−xG** is finishing over/underperformance so far — not in the model, shown to see whether it is worth adding. ★ = Ben owns a player, per picks-latest.json = GW19 squad, the last FINISHED gameweek; it may not be the current squad. Pass --squad for the live one.

| Club | Att *(raw)* | Def | xG20–23 | CS20–23 | xG20–27 | CS20–27 | G−xG | Owned |
|---|---|---|---|---|---|---|---|---|
| ★ LIV | 1.25 *(1.29)* | 0.90 | **8.73** | 1.14 | 15.65 | 2.26 | -6.5 | Jacquet, Wirtz, Szoboszlai |
| BOU | 1.14 *(1.21)* | 0.91 | **7.53** | 1.07 | 14.73 | 2.15 | -9.4 |  |
| ★ ARS | 1.23 *(1.19)* | 0.71 | **7.52** | 1.40 | 15.88 | 2.80 | -1.8 | Raya, Gabriel, Ødegaard |
| BHA | 1.27 *(1.33)* | 0.91 | **7.37** | 0.89 | 15.60 | 2.10 | +0.4 |  |
| AVL | 1.02 *(1.07)* | 1.04 | **7.25** | 1.00 | 12.90 | 1.79 | +3.6 |  |
| MUN | 1.11 *(1.18)* | 1.16 | **6.84** | 0.63 | 13.10 | 1.22 | -7.5 |  |
| ★ BRE | 1.14 *(1.11)* | 1.00 | **6.71** | 0.76 | 14.17 | 1.76 | +1.4 | Thiago, Kayode |
| ★ NFO | 1.08 *(1.09)* | 0.91 | **6.31** | 0.99 | 13.55 | 2.03 | -11.1 | Gibbs-White |
| ★ CHE | 1.02 *(1.01)* | 0.96 | **6.14** | 0.98 | 12.82 | 1.95 | +9.3 | João Pedro |
| ★ MCI | 1.23 *(1.26)* | 0.83 | **6.12** | 0.93 | 13.47 | 2.25 | -0.8 | Haaland |
| LEE | 1.05 *(1.07)* | 0.73 | **6.09** | 1.39 | 12.76 | 2.79 | -1.0 |  |
| TOT | 0.90 *(0.92)* | 0.80 | **5.73** | 1.33 | 11.03 | 2.37 | -6.3 |  |
| EVE | 0.86 *(0.82)* | 1.03 | **5.44** | 0.83 | 10.59 | 1.77 | -4.9 |  |
| ★ SUN | 0.91 *(0.84)* | 1.00 | **5.44** | 0.94 | 11.64 | 2.03 | -7.2 | Hume, Ahoka, O'Nien |
| NEW | 0.87 *(0.83)* | 1.08 | **5.29** | 0.69 | 10.36 | 1.41 | +5.2 |  |
| ★ IPS | 0.76 *(0.72)* | 1.24 | **4.96** | 0.77 | 9.09 | 1.35 | -1.9 | Walton |
| FUL | 0.83 *(0.84)* | 1.18 | **4.83** | 0.71 | 9.09 | 1.30 | -7.2 |  |
| HUL | 0.75 *(0.69)* | 1.08 | **4.83** | 0.85 | 9.02 | 1.48 | +4.1 |  |
| CRY | 0.83 *(0.81)* | 1.34 | **4.71** | 0.59 | 10.23 | 1.24 | +0.6 |  |
| COV | 0.74 *(0.72)* | 1.20 | **4.46** | 0.79 | 9.09 | 1.36 | -1.0 |  |

## The same fixtures, priced

Expected goals **for** the club, and its clean-sheet probability, fixture by fixture. FDR in brackets for comparison — note where they disagree.

| Club | GW20 | GW21 | GW22 | GW23 | GW24 | GW25 | GW26 | GW27 |
|---|---|---|---|---|---|---|---|---|
| ★ LIV | SUN(A) 1.7/25% (3) | CRY(H) 2.8/36% (2) | MUN(A) 2.0/18% (3) | EVE(H) 2.2/35% (3) | ARS(A) 1.2/15% (5) | COV(A) 2.0/32% (2) | HUL(H) 2.3/40% (3) | TOT(A) 1.4/25% (3) |
| BOU | BHA(A) 1.4/14% (4) | IPS(H) 2.4/39% (2) | NFO(A) 1.4/19% (3) | FUL(H) 2.3/36% (2) | LEE(A) 1.1/20% (4) | AVL(A) 1.6/21% (3) | CRY(H) 2.6/36% (2) | COV(A) 1.9/32% (2) |
| ★ ARS | BRE(H) 2.1/33% (3) | HUL(A) 1.8/40% (3) | NEW(H) 2.3/43% (3) | MCI(A) 1.4/23% (5) | LIV(H) 1.9/30% (4) | IPS(A) 2.1/40% (2) | FUL(H) 2.5/45% (2) | MUN(A) 1.9/26% (3) |
| BHA | BOU(H) 2.0/24% (3) | BRE(A) 1.7/17% (4) | MCI(H) 1.8/22% (4) | NEW(A) 1.9/26% (3) | HUL(H) 2.3/39% (3) | MUN(A) 2.0/18% (3) | TOT(H) 1.7/33% (3) | IPS(A) 2.1/31% (2) |
| AVL | EVE(A) 1.4/22% (3) | MUN(H) 2.0/21% (2) | FUL(A) 1.6/23% (2) | IPS(H) 2.2/34% (2) | SUN(A) 1.4/20% (3) | BOU(H) 1.6/20% (3) | LEE(A) 1.0/15% (4) | CHE(H) 1.7/24% (3) |
| MUN | NEW(H) 2.0/25% (3) | AVL(A) 1.6/13% (3) | LIV(H) 1.7/14% (4) | BRE(A) 1.5/11% (4) | CHE(H) 1.8/20% (3) | BHA(H) 1.7/13% (4) | NFO(A) 1.4/12% (3) | ARS(H) 1.3/14% (4) |
| ★ BRE | ARS(A) 1.1/12% (5) | BHA(H) 1.8/18% (4) | EVE(A) 1.6/23% (3) | MUN(H) 2.3/22% (2) | NFO(A) 1.4/16% (3) | CRY(A) 2.1/25% (2) | COV(H) 2.3/37% (2) | NEW(A) 1.7/23% (3) |
| ★ NFO | HUL(H) 2.0/39% (3) | MCI(A) 1.2/15% (5) | BOU(H) 1.7/24% (3) | CHE(A) 1.4/21% (4) | BRE(H) 1.8/24% (3) | FUL(A) 1.7/28% (2) | MUN(H) 2.1/25% (2) | EVE(A) 1.5/26% (3) |
| ★ CHE | CRY(A) 1.8/26% (2) | SUN(H) 1.7/30% (2) | LEE(A) 1.0/18% (4) | NFO(H) 1.6/24% (2) | MUN(A) 1.6/16% (3) | NEW(A) 1.5/24% (3) | IPS(H) 2.1/37% (2) | AVL(A) 1.4/19% (3) |
| ★ MCI | LEE(A) 1.2/23% (4) | NFO(H) 1.9/29% (2) | BHA(A) 1.5/17% (4) | ARS(H) 1.5/25% (4) | FUL(A) 2.0/31% (2) | TOT(A) 1.3/28% (3) | NEW(H) 2.3/38% (3) | HUL(A) 1.8/35% (3) |
| LEE | MCI(H) 1.5/30% (4) | TOT(A) 1.2/33% (3) | CHE(H) 1.7/37% (3) | COV(A) 1.7/40% (2) | BOU(H) 1.6/32% (3) | EVE(A) 1.5/35% (3) | AVL(H) 1.9/36% (3) | FUL(A) 1.7/36% (2) |
| TOT | FUL(A) 1.4/32% (2) | LEE(H) 1.1/32% (3) | CRY(A) 1.6/32% (2) | SUN(H) 1.5/37% (2) | IPS(A) 1.5/35% (2) | MCI(H) 1.3/26% (4) | BHA(A) 1.1/18% (4) | LIV(H) 1.4/25% (4) |
| EVE | AVL(H) 1.5/24% (3) | COV(A) 1.4/27% (2) | BRE(H) 1.5/20% (3) | LIV(A) 1.1/11% (4) | NEW(H) 1.6/30% (3) | LEE(H) 1.1/23% (3) | SUN(A) 1.2/20% (3) | NFO(H) 1.3/22% (2) |
| ★ SUN | LIV(H) 1.4/18% (4) | CHE(A) 1.2/18% (4) | COV(H) 1.9/37% (2) | TOT(A) 1.0/22% (3) | AVL(H) 1.6/25% (3) | HUL(A) 1.3/28% (3) | EVE(H) 1.6/31% (3) | CRY(A) 1.7/25% (2) |
| NEW | MUN(A) 1.4/13% (3) | FUL(H) 1.7/30% (2) | ARS(A) 0.8/10% (5) | BHA(H) 1.3/15% (4) | EVE(A) 1.2/21% (3) | CHE(H) 1.4/23% (3) | MCI(A) 1.0/11% (5) | BRE(H) 1.5/19% (3) |
| ★ IPS | COV(H) 1.6/29% (2) | BOU(A) 0.9/9% (3) | HUL(H) 1.4/28% (3) | AVL(A) 1.1/12% (3) | TOT(H) 1.0/22% (3) | ARS(H) 0.9/13% (4) | CHE(A) 1.0/12% (4) | BHA(H) 1.2/12% (4) |
| FUL | TOT(H) 1.1/24% (3) | NEW(A) 1.2/18% (3) | AVL(H) 1.5/19% (3) | BOU(A) 1.0/10% (3) | MCI(H) 1.2/14% (4) | NFO(H) 1.3/18% (2) | ARS(A) 0.8/9% (5) | LEE(H) 1.0/18% (3) |
| HUL | NFO(A) 0.9/14% (3) | ARS(H) 0.9/17% (4) | IPS(A) 1.3/25% (2) | CRY(H) 1.7/30% (2) | BHA(A) 0.9/10% (4) | SUN(H) 1.3/26% (2) | LIV(A) 0.9/10% (4) | MCI(H) 1.1/17% (4) |
| CRY | CHE(H) 1.4/16% (3) | LIV(A) 1.0/6% (4) | TOT(H) 1.1/19% (3) | HUL(A) 1.2/18% (3) | COV(H) 1.7/26% (2) | BRE(H) 1.4/13% (3) | BOU(A) 1.0/7% (3) | SUN(H) 1.4/19% (2) |
| COV | IPS(A) 1.2/21% (2) | EVE(H) 1.3/25% (3) | SUN(A) 1.0/16% (3) | LEE(H) 0.9/18% (3) | CRY(A) 1.3/18% (2) | LIV(H) 1.1/13% (4) | BRE(A) 1.0/10% (4) | BOU(H) 1.1/15% (3) |
