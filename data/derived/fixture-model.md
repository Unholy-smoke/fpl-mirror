# Fixture model v0.2 — GW18–25

**Generated** 2026-12-27 14:29 UTC from mirror `2026-12-27T14:28:43Z`.
**Observed** 17 gameweek(s) — [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17]. With k=6 pseudo-matches, ratings are **26% prior / 74% data** for the 14 clubs on 17 matches, and **27% / 73%** for the 6 on 16. That weight shifts toward data every week.

League mean xG per team-match **1.53**; home 1.70 / away 1.36 at an assumed home advantage of ×1.25.

> **Read this as a first iteration, not an oracle.** The prior mapping and home advantage are assumptions to be
> refit around GW10. Ratings are mostly prior right now *by design* — that is what stops one bad afternoon
> becoming a permanent verdict. Fewest matches: ARS, CHE, COV, CRY, MUN, NFO on 16.

## Next 8 gameweeks

**xG / CS** = expected goals created and expected clean sheets over GW18–21, **summed** not averaged. **Att** is opponent-adjusted, with the *(raw)* unadjusted per-game figure beside it — the gap between them is how flattering the fixtures have been. **Def** is the xG a club concedes relative to average, so *lower is better*. Both are centred on 1.00. **G−xG** is finishing over/underperformance so far — not in the model, shown to see whether it is worth adding. ★ = Ben owns a player, per picks-latest.json = GW17 squad, the last FINISHED gameweek; it may not be the current squad. Pass --squad for the live one.

| Club | Att *(raw)* | Def | xG18–21 | CS18–21 | xG18–25 | CS18–25 | G−xG | Owned |
|---|---|---|---|---|---|---|---|---|
| ★ LIV | 1.20 *(1.24)* | 0.88 | **8.34** | 1.24 | 15.56 | 2.25 | -8.2 | Jacquet, Wirtz |
| ★ ARS | 1.21 *(1.16)* | 0.72 | **8.25** | 1.55 | 15.67 | 2.88 | -0.4 | Raya, Havertz |
| ★ BHA | 1.28 *(1.35)* | 0.88 | **7.85** | 0.97 | 15.95 | 2.04 | +0.8 | De Cuyper, Groß |
| ★ BOU | 1.11 *(1.16)* | 0.93 | **7.55** | 1.04 | 13.79 | 1.97 | -8.3 | Hill |
| MUN | 1.16 *(1.24)* | 1.23 | **7.04** | 0.63 | 14.06 | 1.17 | -9.3 |  |
| CHE | 1.00 *(0.97)* | 0.99 | **6.99** | 1.09 | 12.71 | 1.87 | +6.3 |  |
| ★ BRE | 1.11 *(1.07)* | 1.01 | **6.98** | 0.89 | 14.29 | 1.70 | +1.1 | Kayode |
| ★ NFO | 1.09 *(1.10)* | 0.93 | **6.89** | 1.12 | 13.64 | 2.10 | -9.9 | Gibbs-White |
| ★ MCI | 1.26 *(1.32)* | 0.84 | **6.85** | 1.18 | 13.27 | 2.19 | -0.3 | Haaland |
| ★ AVL | 1.00 *(1.04)* | 1.00 | **6.29** | 0.78 | 12.89 | 1.79 | +3.9 | N.Jackson |
| SUN | 0.94 *(0.88)* | 1.01 | **5.94** | 0.85 | 11.77 | 1.95 | -6.9 |  |
| ★ LEE | 1.03 *(1.02)* | 0.76 | **5.91** | 1.36 | 12.37 | 2.73 | -4.5 | Muharemović |
| ★ NEW | 0.86 *(0.82)* | 1.06 | **5.64** | 0.80 | 10.46 | 1.51 | +4.8 | Barnes |
| EVE | 0.88 *(0.86)* | 1.05 | **5.06** | 0.82 | 10.37 | 1.67 | -4.3 |  |
| CRY | 0.86 *(0.87)* | 1.33 | **5.04** | 0.45 | 10.64 | 1.22 | +0.7 |  |
| ★ TOT | 0.87 *(0.88)* | 0.81 | **4.79** | 1.07 | 10.56 | 2.32 | -4.8 | Kudus |
| COV | 0.74 *(0.72)* | 1.16 | **4.73** | 0.73 | 9.17 | 1.42 | -0.6 |  |
| IPS | 0.79 *(0.76)* | 1.23 | **4.66** | 0.66 | 9.19 | 1.42 | -1.8 |  |
| FUL | 0.82 *(0.85)* | 1.15 | **4.35** | 0.71 | 9.24 | 1.36 | -7.1 |  |
| ★ HUL | 0.78 *(0.72)* | 1.05 | **4.02** | 0.73 | 9.37 | 1.62 | +4.2 | Tzolakis |

## The same fixtures, priced

Expected goals **for** the club, and its clean-sheet probability, fixture by fixture. FDR in brackets for comparison — note where they disagree.

| Club | GW18 | GW19 | GW20 | GW21 | GW22 | GW23 | GW24 | GW25 |
|---|---|---|---|---|---|---|---|---|
| ★ LIV | AVL(A) 1.6/22% (3) | COV(H) 2.4/41% (2) | SUN(A) 1.6/24% (3) | CRY(H) 2.7/36% (2) | MUN(A) 2.0/18% (3) | EVE(H) 2.1/35% (3) | ARS(A) 1.2/16% (5) | COV(A) 1.9/33% (2) |
| ★ ARS | FUL(A) 1.9/37% (2) | IPS(H) 2.5/46% (2) | BRE(H) 2.1/34% (3) | HUL(A) 1.7/38% (3) | NEW(H) 2.2/43% (3) | MCI(A) 1.4/21% (5) | LIV(H) 1.8/31% (4) | IPS(A) 2.0/38% (2) |
| ★ BHA | TOT(A) 1.4/27% (3) | MUN(H) 2.7/25% (2) | BOU(H) 2.0/26% (3) | BRE(A) 1.7/19% (4) | MCI(H) 1.8/22% (4) | NEW(A) 1.8/28% (3) | HUL(H) 2.3/39% (3) | MUN(A) 2.1/18% (3) |
| ★ BOU | CRY(A) 2.0/26% (2) | AVL(H) 1.9/28% (3) | BHA(A) 1.3/13% (4) | IPS(H) 2.3/37% (2) | NFO(A) 1.4/18% (3) | FUL(H) 2.2/35% (2) | LEE(A) 1.2/20% (4) | AVL(A) 1.5/21% (3) |
| MUN | SUN(H) 2.0/21% (2) | BHA(A) 1.4/7% (4) | NEW(H) 2.1/24% (3) | AVL(A) 1.6/12% (3) | LIV(H) 1.7/13% (4) | BRE(A) 1.6/10% (4) | CHE(H) 2.0/19% (3) | BHA(H) 1.7/12% (4) |
| CHE | IPS(A) 1.7/26% (2) | NEW(H) 1.8/31% (3) | CRY(A) 1.8/23% (2) | SUN(H) 1.7/28% (2) | LEE(A) 1.0/18% (4) | NFO(H) 1.6/23% (2) | MUN(A) 1.7/14% (3) | NEW(A) 1.4/23% (3) |
| ★ BRE | COV(A) 1.7/28% (2) | CRY(H) 2.5/31% (2) | ARS(A) 1.1/13% (5) | BHA(H) 1.7/17% (4) | EVE(A) 1.6/22% (3) | MUN(H) 2.3/20% (2) | NFO(A) 1.4/16% (3) | CRY(A) 2.0/23% (2) |
| ★ NFO | NEW(A) 1.6/26% (3) | FUL(H) 2.1/36% (2) | HUL(H) 2.0/37% (3) | MCI(A) 1.2/14% (5) | BOU(H) 1.7/25% (3) | CHE(A) 1.5/21% (4) | BRE(H) 1.9/25% (3) | FUL(A) 1.7/27% (2) |
| ★ MCI | EVE(A) 1.8/28% (3) | TOT(H) 1.7/37% (3) | LEE(A) 1.3/23% (4) | NFO(H) 2.0/29% (2) | BHA(A) 1.5/16% (4) | ARS(H) 1.5/25% (4) | FUL(A) 2.0/31% (2) | TOT(A) 1.4/29% (3) |
| ★ AVL | LIV(H) 1.5/20% (4) | BOU(A) 1.3/15% (3) | EVE(A) 1.4/22% (3) | MUN(H) 2.1/21% (2) | FUL(A) 1.6/25% (2) | IPS(H) 2.1/34% (2) | SUN(A) 1.4/20% (3) | BOU(H) 1.6/22% (3) |
| SUN | MUN(A) 1.6/14% (3) | HUL(H) 1.7/34% (3) | LIV(H) 1.4/19% (4) | CHE(A) 1.3/18% (4) | COV(H) 1.9/36% (2) | TOT(A) 1.0/22% (3) | AVL(H) 1.6/25% (3) | HUL(A) 1.3/26% (3) |
| ★ LEE | HUL(A) 1.5/36% (3) | EVE(H) 1.8/40% (3) | MCI(H) 1.5/27% (4) | TOT(A) 1.1/32% (3) | CHE(H) 1.7/36% (3) | COV(A) 1.6/38% (2) | BOU(H) 1.6/32% (3) | EVE(A) 1.5/32% (3) |
| ★ NEW | NFO(H) 1.4/21% (2) | CHE(A) 1.2/16% (4) | MUN(A) 1.4/12% (3) | FUL(H) 1.7/31% (2) | ARS(A) 0.8/11% (5) | BHA(H) 1.3/16% (4) | EVE(A) 1.2/20% (3) | CHE(H) 1.5/24% (3) |
| EVE | MCI(H) 1.3/16% (4) | LEE(A) 0.9/16% (4) | AVL(H) 1.5/24% (3) | COV(A) 1.4/26% (2) | BRE(H) 1.5/20% (3) | LIV(A) 1.1/12% (4) | NEW(H) 1.6/29% (3) | LEE(H) 1.1/23% (3) |
| CRY | BOU(H) 1.4/13% (3) | BRE(A) 1.2/8% (4) | CHE(H) 1.5/16% (3) | LIV(A) 1.0/7% (4) | TOT(H) 1.2/21% (3) | HUL(A) 1.2/17% (3) | COV(H) 1.7/26% (2) | BRE(H) 1.5/14% (3) |
| ★ TOT | BHA(H) 1.3/25% (4) | MCI(A) 1.0/18% (5) | FUL(A) 1.4/32% (2) | LEE(H) 1.1/32% (3) | CRY(A) 1.6/31% (2) | SUN(H) 1.5/36% (2) | IPS(A) 1.5/34% (2) | MCI(H) 1.2/25% (4) |
| COV | BRE(H) 1.3/17% (3) | LIV(A) 0.9/9% (4) | IPS(A) 1.2/21% (2) | EVE(H) 1.3/25% (3) | SUN(A) 1.0/16% (3) | LEE(H) 1.0/20% (3) | CRY(A) 1.3/18% (2) | LIV(H) 1.1/15% (4) |
| IPS | CHE(H) 1.3/19% (3) | ARS(A) 0.8/8% (5) | COV(H) 1.6/29% (2) | BOU(A) 1.0/10% (3) | HUL(H) 1.4/27% (3) | AVL(A) 1.1/12% (3) | TOT(H) 1.1/23% (3) | ARS(H) 1.0/13% (4) |
| FUL | ARS(H) 1.0/15% (4) | NFO(A) 1.0/12% (3) | TOT(H) 1.1/26% (3) | NEW(A) 1.2/19% (3) | AVL(H) 1.4/21% (3) | BOU(A) 1.0/11% (3) | MCI(H) 1.2/14% (4) | NFO(H) 1.3/18% (2) |
| ★ HUL | LEE(H) 1.0/23% (3) | SUN(A) 1.1/19% (3) | NFO(A) 1.0/14% (3) | ARS(H) 1.0/17% (4) | IPS(A) 1.3/24% (2) | CRY(H) 1.8/29% (2) | BHA(A) 0.9/10% (4) | SUN(H) 1.3/26% (2) |
