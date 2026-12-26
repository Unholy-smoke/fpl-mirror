# Fixture model v0.2 — GW18–25

**Generated** 2026-12-26 15:56 UTC from mirror `2026-12-26T15:56:08Z`.
**Observed** 17 gameweek(s) — [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17]. With k=6 pseudo-matches, ratings are **26% prior / 74% data** for the 2 clubs on 17 matches, and **27% / 73%** for the 18 on 16. That weight shifts toward data every week.

League mean xG per team-match **1.53**; home 1.70 / away 1.36 at an assumed home advantage of ×1.25.

> **Read this as a first iteration, not an oracle.** The prior mapping and home advantage are assumptions to be
> refit around GW10. Ratings are mostly prior right now *by design* — that is what stops one bad afternoon
> becoming a permanent verdict. Fewest matches: ARS, BOU, BRE, BHA, CHE, COV, CRY, EVE, FUL, HUL, IPS, LIV, MCI, MUN, NEW, NFO, TOT, SUN on 16.

## Next 8 gameweeks

**xG / CS** = expected goals created and expected clean sheets over GW18–21, **summed** not averaged. **Att** is opponent-adjusted, with the *(raw)* unadjusted per-game figure beside it — the gap between them is how flattering the fixtures have been. **Def** is the xG a club concedes relative to average, so *lower is better*. Both are centred on 1.00. **G−xG** is finishing over/underperformance so far — not in the model, shown to see whether it is worth adding. ★ = Ben owns a player, per picks-latest.json = GW17 squad, the last FINISHED gameweek; it may not be the current squad. Pass --squad for the live one.

| Club | Att *(raw)* | Def | xG18–21 | CS18–21 | xG18–25 | CS18–25 | G−xG | Owned |
|---|---|---|---|---|---|---|---|---|
| ★ ARS | 1.21 *(1.16)* | 0.72 | **8.17** | 1.54 | 15.59 | 2.88 | -0.4 | Raya, Havertz |
| ★ LIV | 1.16 *(1.20)* | 0.87 | **8.08** | 1.25 | 15.09 | 2.29 | -6.3 | Jacquet, Wirtz |
| ★ BOU | 1.12 *(1.20)* | 0.93 | **7.73** | 1.04 | 13.95 | 1.96 | -7.3 | Hill |
| ★ BHA | 1.24 *(1.30)* | 0.91 | **7.62** | 0.91 | 15.38 | 1.93 | +0.3 | De Cuyper, Groß |
| ★ BRE | 1.13 *(1.10)* | 1.01 | **7.20** | 0.89 | 14.69 | 1.69 | +2.2 | Kayode |
| MUN | 1.16 *(1.24)* | 1.23 | **7.10** | 0.63 | 14.17 | 1.18 | -9.3 |  |
| CHE | 1.00 *(0.97)* | 0.99 | **7.03** | 1.08 | 12.75 | 1.86 | +6.3 |  |
| ★ MCI | 1.26 *(1.31)* | 0.84 | **6.84** | 1.16 | 13.21 | 2.16 | -0.1 | Haaland |
| ★ NFO | 1.09 *(1.10)* | 0.93 | **6.74** | 1.11 | 13.44 | 2.06 | -9.9 | Gibbs-White |
| ★ AVL | 1.00 *(1.04)* | 1.00 | **6.29** | 0.79 | 12.90 | 1.78 | +3.9 | N.Jackson |
| SUN | 0.95 *(0.89)* | 1.01 | **5.92** | 0.86 | 11.77 | 1.96 | -7.8 |  |
| ★ LEE | 1.03 *(1.02)* | 0.76 | **5.90** | 1.36 | 12.37 | 2.72 | -4.5 | Muharemović |
| ★ NEW | 0.87 *(0.83)* | 1.05 | **5.65** | 0.80 | 10.58 | 1.52 | +4.7 | Barnes |
| EVE | 0.89 *(0.85)* | 1.06 | **5.11** | 0.82 | 10.44 | 1.64 | -2.9 |  |
| CRY | 0.87 *(0.87)* | 1.33 | **5.05** | 0.44 | 10.65 | 1.22 | +0.7 |  |
| ★ TOT | 0.88 *(0.88)* | 0.81 | **4.82** | 1.06 | 10.66 | 2.29 | -4.5 | Kudus |
| COV | 0.74 *(0.72)* | 1.16 | **4.75** | 0.73 | 9.17 | 1.42 | -0.6 |  |
| IPS | 0.79 *(0.75)* | 1.25 | **4.67** | 0.63 | 9.18 | 1.37 | -0.5 |  |
| FUL | 0.85 *(0.89)* | 1.10 | **4.51** | 0.75 | 9.58 | 1.44 | -6.8 |  |
| ★ HUL | 0.77 *(0.70)* | 1.02 | **3.96** | 0.77 | 9.27 | 1.71 | +4.8 | Tzolakis |

## The same fixtures, priced

Expected goals **for** the club, and its clean-sheet probability, fixture by fixture. FDR in brackets for comparison — note where they disagree.

| Club | GW18 | GW19 | GW20 | GW21 | GW22 | GW23 | GW24 | GW25 |
|---|---|---|---|---|---|---|---|---|
| ★ ARS | FUL(A) 1.8/35% (2) | IPS(H) 2.6/46% (2) | BRE(H) 2.1/33% (3) | HUL(A) 1.7/39% (3) | NEW(H) 2.2/43% (3) | MCI(A) 1.4/22% (5) | LIV(H) 1.8/32% (4) | IPS(A) 2.1/38% (2) |
| ★ LIV | AVL(A) 1.6/23% (3) | COV(H) 2.3/42% (2) | SUN(A) 1.6/25% (3) | CRY(H) 2.6/36% (2) | MUN(A) 1.9/18% (3) | EVE(H) 2.1/35% (3) | ARS(A) 1.1/17% (5) | COV(A) 1.8/34% (2) |
| ★ BOU | CRY(A) 2.0/25% (2) | AVL(H) 1.9/28% (3) | BHA(A) 1.4/14% (4) | IPS(H) 2.4/37% (2) | NFO(A) 1.4/18% (3) | FUL(H) 2.1/34% (2) | LEE(A) 1.2/20% (4) | AVL(A) 1.5/20% (3) |
| ★ BHA | TOT(A) 1.4/26% (3) | MUN(H) 2.6/24% (2) | BOU(H) 2.0/25% (3) | BRE(A) 1.7/17% (4) | MCI(H) 1.8/21% (4) | NEW(A) 1.8/26% (3) | HUL(H) 2.1/39% (3) | MUN(A) 2.1/17% (3) |
| ★ BRE | COV(A) 1.8/28% (2) | CRY(H) 2.6/30% (2) | ARS(A) 1.1/12% (5) | BHA(H) 1.8/18% (4) | EVE(A) 1.6/22% (3) | MUN(H) 2.4/20% (2) | NFO(A) 1.4/15% (3) | CRY(A) 2.0/23% (2) |
| MUN | SUN(H) 2.0/20% (2) | BHA(A) 1.4/8% (4) | NEW(H) 2.1/23% (3) | AVL(A) 1.6/12% (3) | LIV(H) 1.7/14% (4) | BRE(A) 1.6/9% (4) | CHE(H) 2.0/19% (3) | BHA(H) 1.8/13% (4) |
| CHE | IPS(A) 1.7/26% (2) | NEW(H) 1.8/31% (3) | CRY(A) 1.8/23% (2) | SUN(H) 1.7/28% (2) | LEE(A) 1.0/18% (4) | NFO(H) 1.6/23% (2) | MUN(A) 1.7/14% (3) | NEW(A) 1.4/23% (3) |
| ★ MCI | EVE(A) 1.8/28% (3) | TOT(H) 1.7/37% (3) | LEE(A) 1.3/23% (4) | NFO(H) 2.0/29% (2) | BHA(A) 1.6/17% (4) | ARS(H) 1.5/25% (4) | FUL(A) 1.9/30% (2) | TOT(A) 1.4/28% (3) |
| ★ NFO | NEW(A) 1.6/25% (3) | FUL(H) 2.0/34% (2) | HUL(H) 1.9/38% (3) | MCI(A) 1.2/14% (5) | BOU(H) 1.7/24% (3) | CHE(A) 1.5/21% (4) | BRE(H) 1.9/24% (3) | FUL(A) 1.6/26% (2) |
| ★ AVL | LIV(H) 1.5/21% (4) | BOU(A) 1.3/15% (3) | EVE(A) 1.4/22% (3) | MUN(H) 2.1/21% (2) | FUL(A) 1.5/24% (2) | IPS(H) 2.1/34% (2) | SUN(A) 1.4/20% (3) | BOU(H) 1.6/22% (3) |
| SUN | MUN(A) 1.6/14% (3) | HUL(H) 1.6/35% (3) | LIV(H) 1.4/20% (4) | CHE(A) 1.3/18% (4) | COV(H) 1.9/36% (2) | TOT(A) 1.1/22% (3) | AVL(H) 1.6/25% (3) | HUL(A) 1.3/27% (3) |
| ★ LEE | HUL(A) 1.4/37% (3) | EVE(H) 1.9/40% (3) | MCI(H) 1.5/27% (4) | TOT(A) 1.1/32% (3) | CHE(H) 1.7/35% (3) | COV(A) 1.6/38% (2) | BOU(H) 1.6/31% (3) | EVE(A) 1.5/32% (3) |
| ★ NEW | NFO(H) 1.4/21% (2) | CHE(A) 1.2/17% (4) | MUN(A) 1.5/12% (3) | FUL(H) 1.6/30% (2) | ARS(A) 0.9/11% (5) | BHA(H) 1.4/17% (4) | EVE(A) 1.3/20% (3) | CHE(H) 1.5/24% (3) |
| EVE | MCI(H) 1.3/16% (4) | LEE(A) 0.9/16% (4) | AVL(H) 1.5/23% (3) | COV(A) 1.4/26% (2) | BRE(H) 1.5/19% (3) | LIV(A) 1.0/12% (4) | NEW(H) 1.6/28% (3) | LEE(H) 1.2/23% (3) |
| CRY | BOU(H) 1.4/13% (3) | BRE(A) 1.2/8% (4) | CHE(H) 1.5/16% (3) | LIV(A) 1.0/7% (4) | TOT(H) 1.2/21% (3) | HUL(A) 1.2/18% (3) | COV(H) 1.7/26% (2) | BRE(H) 1.5/13% (3) |
| ★ TOT | BHA(H) 1.4/25% (4) | MCI(A) 1.0/18% (5) | FUL(A) 1.3/31% (2) | LEE(H) 1.1/32% (3) | CRY(A) 1.6/30% (2) | SUN(H) 1.5/35% (2) | IPS(A) 1.5/33% (2) | MCI(H) 1.3/25% (4) |
| COV | BRE(H) 1.3/17% (3) | LIV(A) 0.9/10% (4) | IPS(A) 1.3/21% (2) | EVE(H) 1.3/25% (3) | SUN(A) 1.0/15% (3) | LEE(H) 1.0/20% (3) | CRY(A) 1.3/18% (2) | LIV(H) 1.1/16% (4) |
| IPS | CHE(H) 1.3/18% (3) | ARS(A) 0.8/8% (5) | COV(H) 1.6/28% (2) | BOU(A) 1.0/9% (3) | HUL(H) 1.4/27% (3) | AVL(A) 1.1/12% (3) | TOT(H) 1.1/23% (3) | ARS(H) 1.0/13% (4) |
| FUL | ARS(H) 1.0/16% (4) | NFO(A) 1.1/13% (3) | TOT(H) 1.2/27% (3) | NEW(A) 1.2/19% (3) | AVL(H) 1.4/22% (3) | BOU(A) 1.1/12% (3) | MCI(H) 1.2/15% (4) | NFO(H) 1.3/20% (2) |
| ★ HUL | LEE(H) 1.0/24% (3) | SUN(A) 1.1/19% (3) | NFO(A) 1.0/15% (3) | ARS(H) 0.9/19% (4) | IPS(A) 1.3/25% (2) | CRY(H) 1.7/30% (2) | BHA(A) 1.0/12% (4) | SUN(H) 1.3/27% (2) |
