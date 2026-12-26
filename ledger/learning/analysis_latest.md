# Learning-book analysis (2026-12-25 22:27 EST)

Paper only. All nets are after the 3% fee and 2% stop slippage. Judge on CLEAN rows (no >10 min scanner gap while open). Flag rule: clean n>=30, median>0 AND average>0. ROBUST = both chronological halves also median>0. Bucket edges were chosen before looking; with ~100 buckets tested, expect a few false positives, so a flag is a candidate for a separate paper variant, never a live change.

Data: 3138 closed scanner rows (992 clean, 60 artifacts excluded), 8749 exit-policy results (2152 clean), 214 closed learning trades (56 clean), 1071 scanner runs.

## 1. Exit policies (clean)

| policy | lane | clean: n / win% / avg / median | stress med (-2%) | all rows: n / median | rugs |
|---|---|---|---|---|---|
| BE15_TR25 | A | n= 91 win   3.3% avg  -61.74% med  -58.75% | -60.75 | 618 / -88.03% | 211 |
| BE15_TR25 | B | n=108 win   4.6% avg  -61.42% med  -53.90% | -55.9 | 457 / -101.50% | 170 |
| HALF20_RUN | A | n=101 win   5.9% avg  -55.03% med  -44.68% | -46.68 | 617 / -58.75% | 220 |
| HALF20_RUN | B | n=118 win   4.2% avg  -55.28% med  -45.10% | -47.1 | 463 / -100.06% | 181 |
| HOLD15 | A | n=193 win  50.3% avg   -8.13% med   +0.02% | -1.98 | 627 / -20.18% | 164 |
| HOLD15 | B | n=174 win  60.3% avg   -2.34% med   +1.94% | -0.06 | 465 / -74.76% | 127 |
| HOLD60 | A | n= 21 win   0.0% avg -103.00% med -103.00% | -105.0 | 571 / -100.04% | 211 |
| HOLD60 | B | n= 20 win   0.0% avg -103.00% med -103.00% | -105.0 | 393 / -101.84% | 163 |
| LADDER_A | A | n=192 win  32.3% avg  -28.31% med   -4.17% | -6.17 | 652 / -46.80% | 196 |
| LADDER_A | B | n=175 win  31.4% avg  -37.39% med  -29.58% | -31.58 | 494 / -82.56% | 162 |
| LADDER_A(scanner) | A | n=459 win  22.4% avg  -30.49% med  -13.99% | -15.99 | 1102 / -39.39% | 418 |
| LADDER_B(scanner) | B | n=276 win  12.3% avg  -61.91% med  -88.53% | -90.53 | 859 / -103.00% | 506 |
| LADDER_R(scanner) | R | n=257 win   1.9% avg  -76.47% med -100.90% | -102.9 | 1164 / -77.22% | 369 |
| QT20_S12 | A | n=161 win  39.1% avg  -27.74% med  -20.48% | -22.48 | 635 / -35.49% | 194 |
| QT20_S12 | B | n=219 win  48.4% avg  -21.48% med  -17.21% | -19.21 | 496 / -59.46% | 152 |
| TP30_S15_T30 | A | n=142 win  37.3% avg  -29.27% med  -25.02% | -27.02 | 632 / -43.26% | 193 |
| TP30_S15_T30 | B | n=189 win  42.9% avg  -23.99% med  -22.75% | -24.75 | 481 / -83.21% | 149 |
| TP50_S25 | A | n=109 win  27.5% avg  -39.37% med  -46.17% | -48.17 | 629 / -78.15% | 209 |
| TP50_S25 | B | n=139 win  32.4% avg  -33.61% med  -42.35% | -44.35 | 472 / -100.92% | 167 |

## 2. Learning-book strategies (clean closed)

- A-FULLPASS: n= 11 win  36.4% avg   -9.74% med   -3.21%
- A-FULLPASS-F: n=  5 win  20.0% avg   -1.49% med   -3.21%
- A-FULLPASS-V4: n=  2 win  50.0% avg   +2.42% med   +2.42%
- A-NEARMISS: n= 14 win  14.3% avg  -27.45% med  -26.79%
- A-NEARMISS-F: n=  6 win   0.0% avg  -46.79% med  -53.05%
- A-NEARMISS-V4: n= 11 win  45.5% avg   -7.19% med  -25.16%
- B-SHADOW: n=  7 win   0.0% avg  -56.55% med  -49.88%

## 3. Flagged bucket + policy combos (clean n>=30, median>0 and avg>0)

- **TP30_S15_T30 lane B | vol5m=<25k & age_h=<1h**: n= 33 win  54.5% avg   +0.28% med  +27.00%; halves median (27.0, 27.0); ROBUST; all rows n=59 med -22.75%
- **QT20_S12 lane B | liq=30-60k & liq_mcap=>=.50**: n= 35 win  88.6% avg   +3.30% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=94 med +17.00%
- **QT20_S12 lane B | liq=30-60k & age_h=<1h**: n= 31 win  90.3% avg   +5.40% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=41 med +17.00%
- **QT20_S12 lane B | liq=30-60k & dex=pumpswap**: n= 38 win  84.2% avg   +2.04% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=102 med +17.00%
- **QT20_S12 lane B | vol5m=<25k & age_h=<1h**: n= 44 win  63.6% avg   +1.72% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=67 med -18.46%
- **QT20_S12 lane B | vol5m=<25k & filter_pass=F_block**: n= 43 win  67.4% avg   +1.83% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=73 med +17.00%
- **QT20_S12 lane B | vol1h_liq=2-5 & filter_pass=F_block**: n= 31 win  90.3% avg   +9.14% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=43 med +17.00%
- **QT20_S12 lane B | vol5m_share_1h=.10-.20 & p1h_pct=>=200**: n= 31 win  77.4% avg   +5.00% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=54 med +17.00%
- **HOLD15 lane B | age_h=<1h & clone=not_clone**: n= 39 win  61.5% avg  +15.11% med   +8.51%; halves median (1.32, 10.72); ROBUST; all rows n=109 med -72.14%
- **HOLD15 lane B | source=gt_trend & clone=not_clone**: n= 40 win  62.5% avg   +5.17% med   +7.96%; halves median (25.46, 6.58); ROBUST; all rows n=105 med -81.73%
- **HOLD15 lane B | clone=not_clone & filter_pass=F_block**: n= 32 win  68.8% avg   +2.66% med   +6.58%; halves median (6.88, 6.58); ROBUST; all rows n=74 med -103.00%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & dex=pumpswap**: n= 32 win  65.6% avg  +13.99% med   +5.96%; halves median (3.29, 9.44); ROBUST; all rows n=81 med -8.90%
- **HOLD15 lane B | vol5m_share_1h=.20-.35 & age_h=<1h**: n= 30 win  66.7% avg  +14.46% med   +5.96%; halves median (4.43, 7.5); ROBUST; all rows n=55 med -37.07%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & filter_pass=F_block**: n= 33 win  63.6% avg  +14.52% med   +4.43%; halves median (3.29, 7.61); ROBUST; all rows n=66 med -3.15%
- **HOLD15 lane B | p1h_pct=50-100**: n= 38 win  55.3% avg   +0.77% med   +4.19%; halves median (2.88, 4.91); ROBUST; all rows n=84 med -46.97%
- **HOLD15 lane B | p1h_pct=50-100 & dex=pumpswap**: n= 38 win  55.3% avg   +0.77% med   +4.19%; halves median (2.88, 4.91); ROBUST; all rows n=81 med -46.47%
- **HOLD15 lane B | p1h_pct=50-100 & repeat_veto=no_tag**: n= 38 win  55.3% avg   +0.77% med   +4.19%; halves median (2.88, 4.91); ROBUST; all rows n=84 med -46.97%
- **HOLD15 lane B | clone=not_clone**: n= 60 win  56.7% avg   +3.40% med   +4.14%; halves median (4.14, 3.75); ROBUST; all rows n=166 med -76.40%
- **HOLD15 lane B | dex=pumpswap & clone=not_clone**: n= 60 win  56.7% avg   +3.40% med   +4.14%; halves median (4.14, 3.75); ROBUST; all rows n=158 med -83.02%
- **HOLD15 lane B | clone=not_clone & repeat_veto=no_tag**: n= 60 win  56.7% avg   +3.40% med   +4.14%; halves median (4.14, 3.75); ROBUST; all rows n=166 med -76.40%
- **HOLD15 lane B | vol5m_share_1h=.20-.35**: n= 32 win  62.5% avg  +12.30% med   +4.07%; halves median (4.07, 5.29); ROBUST; all rows n=61 med -36.29%
- **HOLD15 lane B | vol5m_share_1h=.20-.35 & dex=pumpswap**: n= 32 win  62.5% avg  +12.30% med   +4.07%; halves median (4.07, 5.29); ROBUST; all rows n=61 med -36.29%
- **HOLD15 lane B | vol5m_share_1h=.20-.35 & repeat_veto=no_tag**: n= 32 win  62.5% avg  +12.30% med   +4.07%; halves median (4.07, 5.29); ROBUST; all rows n=61 med -36.29%
- **HOLD15 lane B | liq_mcap=>=.50 & age_h=<1h**: n= 53 win  75.5% avg   +4.75% med   +3.98%; halves median (3.28, 5.27); ROBUST; all rows n=118 med -32.59%
- **HOLD15 lane B | vol5m_share_1h=.10-.20 & age_h=<1h**: n= 38 win  68.4% avg   +3.38% med   +3.86%; halves median (2.46, 6.52); ROBUST; all rows n=128 med -100.88%
- **HOLD15 lane A | liq_mcap=>=.50 & age_h=<1h**: n= 45 win  77.8% avg   +9.92% med   +3.74%; halves median (3.17, 4.91); ROBUST; all rows n=90 med -6.04%
- **HOLD15 lane B | age_h=<1h & source=gt_trend**: n= 78 win  65.4% avg   +4.27% med   +3.73%; halves median (2.88, 4.91); ROBUST; all rows n=199 med -99.27%
- **HOLD15 lane B | age_h=<1h & dex=pumpswap**: n=101 win  61.4% avg   +4.07% med   +3.71%; halves median (2.67, 4.91); ROBUST; all rows n=254 med -89.98%
- **HOLD15 lane B | age_h=<1h**: n=102 win  60.8% avg   +3.02% med   +3.59%; halves median (2.46, 4.91); ROBUST; all rows n=263 med -85.58%
- **HOLD15 lane B | age_h=<1h & filter_pass=F_block**: n= 82 win  63.4% avg   +1.20% med   +3.59%; halves median (2.46, 4.91); ROBUST; all rows n=197 med -93.30%
- **HOLD15 lane B | age_h=<1h & repeat_veto=no_tag**: n=102 win  60.8% avg   +3.02% med   +3.59%; halves median (2.46, 4.91); ROBUST; all rows n=263 med -85.58%
- **HOLD15 lane B | liq_mcap=>=.50 & vol5m_share_1h=.10-.20**: n= 42 win  69.0% avg   +0.43% med   +2.54%; halves median (2.46, 3.74); ROBUST; all rows n=110 med -99.49%
- **HOLD15 lane B | vol1h_liq=>=20 & age_h=<1h**: n= 35 win  62.9% avg   +4.96% med   +2.46%; halves median (2.46, 2.24); ROBUST; all rows n=85 med -103.00%
- **HOLD15 lane B | hour_et=12-18**: n= 64 win  62.5% avg   +3.73% med   +1.96%; halves median (1.83, 1.96); ROBUST; all rows n=138 med -2.92%
- **HOLD15 lane B | mcap=<50k & liq_mcap=>=.50**: n= 43 win  65.1% avg   +9.31% med   +0.70%; halves median (1.85, 0.37); ROBUST; all rows n=91 med +0.70%
- **HOLD15 lane B | mcap=<50k & dex=pumpswap**: n= 45 win  64.4% avg  +17.40% med   +0.70%; halves median (1.83, 0.51); ROBUST; all rows n=97 med +0.62%
- **HOLD15 lane B | mcap=<50k & source=gt_trend**: n= 45 win  64.4% avg  +17.15% med   +0.70%; halves median (1.83, 0.51); ROBUST; all rows n=95 med +0.62%
- **HOLD15 lane B | liq_mcap=>=.50 & p1h_pct=0-25**: n= 45 win  71.1% avg   +0.72% med   +0.67%; halves median (2.05, 0.23); ROBUST; all rows n=127 med -1.93%
- **HOLD15 lane B | mcap=<50k**: n= 46 win  63.0% avg  +14.79% med   +0.66%; halves median (1.82, 0.51); ROBUST; all rows n=100 med +0.51%
- **HOLD15 lane B | mcap=<50k & repeat_veto=no_tag**: n= 46 win  63.0% avg  +14.79% med   +0.66%; halves median (1.82, 0.51); ROBUST; all rows n=100 med +0.51%
- **HOLD15 lane A | mcap=<50k & liq_mcap=>=.50**: n= 31 win  67.7% avg  +19.21% med   +0.62%; halves median (1.85, 0.37); ROBUST; all rows n=58 med +1.01%
- **HOLD15 lane B | mcap=<50k & filter_pass=F_block**: n= 45 win  62.2% avg   +6.32% med   +0.62%; halves median (1.57, 0.51); ROBUST; all rows n=94 med +0.56%
- **HOLD15 lane A | mcap=<50k & source=gt_trend**: n= 32 win  65.6% avg  +17.84% med   +0.56%; halves median (1.83, 0.37); ROBUST; all rows n=59 med +0.70%
- **HOLD15 lane B | p1h_pct=0-25 & clone=clone**: n= 42 win  69.0% avg   +1.33% med   +0.56%; halves median (1.66, 0.51); ROBUST; all rows n=109 med -0.78%
- **HOLD15 lane A | mcap=<50k**: n= 33 win  63.6% avg  +14.53% med   +0.51%; halves median (1.83, 0.36); ROBUST; all rows n=61 med +0.62%
- **HOLD15 lane A | mcap=<50k & dex=pumpswap**: n= 33 win  63.6% avg  +14.53% med   +0.51%; halves median (1.83, 0.36); ROBUST; all rows n=61 med +0.62%
- **HOLD15 lane A | mcap=<50k & filter_pass=F_block**: n= 33 win  63.6% avg  +14.53% med   +0.51%; halves median (1.83, 0.36); ROBUST; all rows n=60 med +0.66%
- **HOLD15 lane A | mcap=<50k & repeat_veto=no_tag**: n= 33 win  63.6% avg  +14.53% med   +0.51%; halves median (1.83, 0.36); ROBUST; all rows n=61 med +0.62%
- **HOLD15 lane B | mcap=<50k & liq=30-60k**: n= 31 win  61.3% avg   +7.63% med   +0.51%; halves median (0.51, 0.33); ROBUST; all rows n=66 med +0.66%
- **HOLD15 lane B | liq=30-60k & liq_mcap=>=.50**: n= 35 win  60.0% avg   +7.39% med   +0.51%; halves median (0.51, 0.33); ROBUST; all rows n=77 med +0.62%
- **HOLD15 lane B | liq=30-60k & dex=pumpswap**: n= 36 win  58.3% avg   +9.24% med   +0.37%; halves median (0.37, 0.33); ROBUST; all rows n=82 med +0.56%
- **HOLD15 lane B | liq=30-60k & filter_pass=F_block**: n= 36 win  58.3% avg   +7.16% med   +0.37%; halves median (0.37, 0.33); ROBUST; all rows n=82 med +0.56%
- **HOLD15 lane B | mcap=<50k & clone=clone**: n= 37 win  56.8% avg   +4.72% med   +0.23%; halves median (0.37, 0.15); ROBUST; all rows n=84 med +0.37%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & source=gt_trend**: n= 34 win  55.9% avg   +9.37% med   +2.97%; halves median (-0.8, 7.5); not robust (one half <= 0); all rows n=93 med -3.59%
- **HOLD15 lane A | vol5m_share_1h=.20-.35**: n= 39 win  53.8% avg  +10.87% med   +2.88%; halves median (-0.8, 5.29); not robust (one half <= 0); all rows n=108 med -4.17%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & repeat_veto=no_tag**: n= 39 win  53.8% avg  +10.87% med   +2.88%; halves median (-0.8, 5.29); not robust (one half <= 0); all rows n=108 med -4.17%
- **HOLD15 lane B | liq=30-60k**: n= 37 win  56.8% avg   +6.21% med   +0.23%; halves median (-0.14, 0.23); not robust (one half <= 0); all rows n=85 med +0.51%
- **HOLD15 lane B | liq=30-60k & source=gt_trend**: n= 37 win  56.8% avg   +6.21% med   +0.23%; halves median (-0.14, 0.23); not robust (one half <= 0); all rows n=85 med +0.51%
- **HOLD15 lane B | liq=30-60k & repeat_veto=no_tag**: n= 37 win  56.8% avg   +6.21% med   +0.23%; halves median (-0.14, 0.23); not robust (one half <= 0); all rows n=85 med +0.51%
- **HOLD15 lane B | liq=30-60k & clone=clone**: n= 30 win  53.3% avg   +3.85% med   +0.08%; halves median (-0.78, 0.15); not robust (one half <= 0); all rows n=72 med +0.51%

## 4. Best candidates (clean n>=30, ranked by median; single features and pairs)

By median (beware: a near-zero median with a very negative average = many flat trades plus a rug tail):
- TP30_S15_T30 lane B | mcap=<50k: n= 37 win  67.6% avg   -6.62% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq=30-60k: n= 31 win  71.0% avg   -3.26% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50: n= 50 win  66.0% avg  -18.51% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | vol1h_liq=2-5: n= 32 win  59.4% avg   -4.32% med  +27.00%; halves median (3.26, 27.0)
- TP30_S15_T30 lane B | vol5m_share_1h=.20-.35: n= 37 win  59.5% avg   -9.27% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & age_h=<1h: n= 33 win  66.7% avg   -8.99% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & dex=pumpswap: n= 35 win  71.4% avg   -3.26% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & source=gt_trend: n= 34 win  70.6% avg   -4.41% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & filter_pass=F_block: n= 34 win  67.6% avg   -7.97% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & repeat_veto=no_tag: n= 37 win  67.6% avg   -6.62% med  +27.00%; halves median (27.0, 27.0)

By average (what the bankroll actually earns):
- HOLD15 lane A | mcap=<50k & liq_mcap=>=.50: n= 31 win  67.7% avg  +19.21% med   +0.62%; halves median (1.85, 0.37)
- HOLD15 lane A | mcap=<50k & source=gt_trend: n= 32 win  65.6% avg  +17.84% med   +0.56%; halves median (1.83, 0.37)
- HOLD15 lane B | mcap=<50k & dex=pumpswap: n= 45 win  64.4% avg  +17.40% med   +0.70%; halves median (1.83, 0.51)
- HOLD15 lane B | mcap=<50k & source=gt_trend: n= 45 win  64.4% avg  +17.15% med   +0.70%; halves median (1.83, 0.51)
- HOLD15 lane B | age_h=<1h & clone=not_clone: n= 39 win  61.5% avg  +15.11% med   +8.51%; halves median (1.32, 10.72)
- HOLD15 lane B | mcap=<50k: n= 46 win  63.0% avg  +14.79% med   +0.66%; halves median (1.82, 0.51)
- HOLD15 lane B | mcap=<50k & repeat_veto=no_tag: n= 46 win  63.0% avg  +14.79% med   +0.66%; halves median (1.82, 0.51)
- HOLD15 lane A | mcap=<50k: n= 33 win  63.6% avg  +14.53% med   +0.51%; halves median (1.83, 0.36)
- HOLD15 lane A | mcap=<50k & dex=pumpswap: n= 33 win  63.6% avg  +14.53% med   +0.51%; halves median (1.83, 0.36)
- HOLD15 lane A | mcap=<50k & filter_pass=F_block: n= 33 win  63.6% avg  +14.53% med   +0.51%; halves median (1.83, 0.36)

## 5. Single-feature buckets for the lane A ladder (clean, n>=10)

- mcap: >=5M: n=70 med -3.2% avg -4.6%; 1-5M: n=44 med -6.2% avg -13.0%; <50k: n=57 med -15.2% avg -33.4%; 250k-1M: n=54 med -25.2% avg -27.8%; 50-100k: n=154 med -31.1% avg -41.7%; 100-250k: n=80 med -33.5% avg -40.8%
- liq: >=150k: n=125 med -3.1% avg -10.3%; 60-150k: n=149 med -8.8% avg -35.1%; 30-60k: n=70 med -25.9% avg -34.5%; 20-30k: n=50 med -37.2% avg -37.3%; <20k: n=65 med -52.7% avg -49.2%
- liq_mcap: >=.50: n=166 med -2.0% avg -35.3%; <.05: n=33 med -4.0% avg -6.5%; .05-.10: n=44 med -6.6% avg -15.1%; .10-.20: n=93 med -25.2% avg -28.9%; .20-.50: n=123 med -34.2% avg -37.2%
- vol5m: >=250k: n=116 med -0.7% avg -32.1%; 25-50k: n=179 med -9.2% avg -21.7%; 50-100k: n=92 med -15.6% avg -25.8%; 100-250k: n=72 med -47.0% avg -55.6%
- vol1h_liq: <2: n=105 med -3.3% avg -6.5%; >=20: n=130 med -12.0% avg -41.2%; 5-10: n=83 med -27.6% avg -33.6%; 2-5: n=57 med -30.0% avg -31.7%; 10-20: n=84 med -30.5% avg -39.9%
- vol5m_share_1h: <.10: n=128 med -3.7% avg -26.0%; .10-.20: n=143 med -14.0% avg -34.1%; .20-.35: n=78 med -19.5% avg -33.8%; >=.35: n=110 med -26.6% avg -28.7%
- p1h_pct: 0-25: n=151 med -2.9% avg -19.9%; <0: n=71 med -4.4% avg -13.9%; 50-100: n=87 med -29.2% avg -36.4%; 25-50: n=56 med -30.0% avg -41.1%; 100-200: n=94 med -36.6% avg -48.2%
- age_h: 2-6h: n=46 med -2.5% avg -27.9%; >=7d: n=99 med -3.3% avg -4.5%; 1-7d: n=13 med -14.2% avg -21.9%; 6-24h: n=35 med -22.8% avg -27.3%; 1-2h: n=75 med -26.2% avg -37.9%; <1h: n=191 med -39.8% avg -42.8%
- hour_et: 06-12: n=113 med -8.4% avg -20.5%; 12-18: n=127 med -15.0% avg -30.5%; 00-06: n=88 med -15.4% avg -38.2%; 18-24: n=131 med -26.1% avg -34.0%
- dex: meteora: n=16 med -3.0% avg -3.8%; raydium-clmm: n=32 med -3.2% avg -3.4%; raydium: n=19 med -5.6% avg -6.5%; pumpswap: n=386 med -26.3% avg -35.0%
- source: gt_vol24: n=48 med -3.0% avg -26.5%; gt_trend: n=338 med -8.0% avg -30.5%; ds_profiles: n=61 med -37.8% avg -31.9%
- clone: not_clone: n=207 med -9.2% avg -25.2%; clone: n=252 med -16.1% avg -34.8%
- filter_pass: F_pass: n=161 med -7.1% avg -18.5%; F_block: n=298 med -22.3% avg -37.0%
- repeat_veto: repeat: n=91 med -8.7% avg -25.1%; no_tag: n=368 med -14.6% avg -31.8%

## 6. Artifacts excluded

- NM1795015235-9hjBLB-A DCTY A-nearmiss net 5190.3% peak 21738.35% max_hold_24h
- NM1795122334-B34nXK-B FIONA B-shadow net 501.9% peak 2553.44% trail_stop
- NM1795122334-B34nXK-R FIONA R-band net 678.86% peak 2553.44% trail_stop
- NM1795490685-3cL47o-A GROKIA A-nearmiss net 225.31% peak 3384.21% trail_stop
- NM1795490685-3cL47o-B GROKIA B-shadow net 225.31% peak 3384.21% trail_stop
- NM1795490685-3cL47o-R GROKIA R-band net 310.07% peak 3384.21% trail_stop
- NM1796857530-3TGn9f-R Starknet R-band net 27.0% peak 602773873.27% liq_drained_rug
- NM1797558659-12yqok-A Ollie FULL-PASS net 13.0% peak 940040.42% liq_drained_rug
- NM1797558659-12yqok-B Ollie B-shadow net 13.0% peak 940040.42% liq_drained_rug
- NM1797663335-BUKBbT-R three R-band net 27.0% peak 85026.38% liq_drained_rug
- NM1797909635-C4tJ8Q-B BLOXFORGE B-shadow net 13.0% peak 1735001.55% liq_drained_rug
- NM1797935433-8FYLuE-A 比特币 FULL-PASS net 13.0% peak 972595.63% liq_drained_rug
- NM1797935433-8FYLuE-B 比特币 B-shadow net 13.0% peak 972595.63% liq_drained_rug
- NM1795122334-B34nXK-B FIONA B-shadow net 501.9% peak 2553.44% trail_stop
- NM1795490685-3cL47o-A GROKIA A-nearmiss net 2755.67% peak 2758.67% max_hold_120m
- NM1795490685-3cL47o-A GROKIA A-nearmiss net 1386.34% peak 2758.67% max_hold_240m
- NM1795490685-3cL47o-A GROKIA A-nearmiss net 2755.67% peak 2758.67% max_hold_15m
- NM1795490685-3cL47o-A GROKIA A-nearmiss net 2755.67% peak 2758.67% max_hold_60m
- NM1795490685-3cL47o-B GROKIA B-shadow net 2755.67% peak 2758.67% max_hold_120m
- NM1795490685-3cL47o-B GROKIA B-shadow net 1386.34% peak 2758.67% max_hold_240m
- NM1795490685-3cL47o-B GROKIA B-shadow net 2755.67% peak 2758.67% max_hold_15m
- NM1795490685-3cL47o-B GROKIA B-shadow net 2755.67% peak 2758.67% max_hold_60m
- NM1795490685-3cL47o-A GROKIA A-nearmiss net 225.31% peak 3384.21% trail_stop
- NM1795490685-3cL47o-B GROKIA B-shadow net 225.31% peak 3384.21% trail_stop
- NM1796773535-v6VrXG-A bullieve A-nearmiss net 1155.28% peak 1158.28% max_hold_15m
- NM1796773535-v6VrXG-A bullieve A-nearmiss net 1155.28% peak 1158.28% max_hold_60m
- NM1796773535-v6VrXG-B bullieve B-shadow net 1155.28% peak 1158.28% max_hold_15m
- NM1796773535-v6VrXG-B bullieve B-shadow net 1155.28% peak 1158.28% max_hold_60m
- NM1797232835-4di4YU-A GLOOSH A-nearmiss net 1019.53% peak 1022.53% max_hold_120m
- NM1797232835-4di4YU-A GLOOSH A-nearmiss net 1019.53% peak 1022.53% max_hold_15m
- NM1797232835-4di4YU-A GLOOSH A-nearmiss net 1019.53% peak 1022.53% max_hold_60m
- NM1797558659-12yqok-A Ollie FULL-PASS net 17.0% peak 940040.42% take_profit
- NM1797558659-12yqok-A Ollie FULL-PASS net 27.0% peak 940040.42% take_profit
- NM1797558659-12yqok-A Ollie FULL-PASS net 47.0% peak 940040.42% take_profit
- NM1797558659-12yqok-B Ollie B-shadow net 17.0% peak 940040.42% take_profit
- NM1797558659-12yqok-B Ollie B-shadow net 27.0% peak 940040.42% take_profit
- NM1797558659-12yqok-B Ollie B-shadow net 47.0% peak 940040.42% take_profit
- NM1797909635-C4tJ8Q-B BLOXFORGE B-shadow net 17.0% peak 1735001.55% take_profit
- NM1797909635-C4tJ8Q-B BLOXFORGE B-shadow net 27.0% peak 1735001.55% take_profit
- NM1797909635-C4tJ8Q-B BLOXFORGE B-shadow net 47.0% peak 1735001.55% take_profit
- NM1797935433-8FYLuE-A 比特币 FULL-PASS net 17.0% peak 972595.63% take_profit
- NM1797935433-8FYLuE-A 比特币 FULL-PASS net 27.0% peak 972595.63% take_profit
- NM1797935433-8FYLuE-A 比特币 FULL-PASS net 47.0% peak 972595.63% take_profit
- NM1797935433-8FYLuE-B 比特币 B-shadow net 17.0% peak 972595.63% take_profit
- NM1797935433-8FYLuE-B 比特币 B-shadow net 27.0% peak 972595.63% take_profit
- NM1797935433-8FYLuE-B 比特币 B-shadow net 47.0% peak 972595.63% take_profit
- NM1798209334-3LvHJB-A JELLYT FULL-PASS net 17.0% peak 9209.59% take_profit
- NM1798209334-3LvHJB-A JELLYT FULL-PASS net 27.0% peak 9209.59% take_profit
- NM1798209334-3LvHJB-A JELLYT FULL-PASS net 47.0% peak 9209.59% take_profit
- NM1798209334-3LvHJB-A JELLYT FULL-PASS net 9206.59% peak 9209.59% max_hold_120m
- NM1798209334-3LvHJB-A JELLYT FULL-PASS net 4611.8% peak 9209.59% max_hold_240m
- NM1798209334-3LvHJB-A JELLYT FULL-PASS net 9206.59% peak 9209.59% max_hold_15m
- NM1798209334-3LvHJB-A JELLYT FULL-PASS net 9206.59% peak 9209.59% max_hold_60m
- NM1798209334-3LvHJB-B JELLYT B-shadow net 17.0% peak 9209.59% take_profit
- NM1798209334-3LvHJB-B JELLYT B-shadow net 27.0% peak 9209.59% take_profit
- NM1798209334-3LvHJB-B JELLYT B-shadow net 47.0% peak 9209.59% take_profit
- NM1798209334-3LvHJB-B JELLYT B-shadow net 9206.59% peak 9209.59% max_hold_120m
- NM1798209334-3LvHJB-B JELLYT B-shadow net 4611.8% peak 9209.59% max_hold_240m
- NM1798209334-3LvHJB-B JELLYT B-shadow net 9206.59% peak 9209.59% max_hold_15m
- NM1798209334-3LvHJB-B JELLYT B-shadow net 9206.59% peak 9209.59% max_hold_60m

## 7. Notes for the 9 PM review

- Make at most one change. Prefer: (a) add a separately tracked paper variant for a ROBUST flagged combo; (b) otherwise leave entries alone and watch exits.csv fill in.
- Exit-policy comparisons are only valid within exits.csv (same entries, same path). The scanner ladders in section 1 are a different, larger sample.
- Gate for anything real is unchanged: 30+ clean closed, positive avg AND median, plus explicit human sign-off.
