# Learning-book analysis (2026-12-21 22:18 EST)

Paper only. All nets are after the 3% fee and 2% stop slippage. Judge on CLEAN rows (no >10 min scanner gap while open). Flag rule: clean n>=30, median>0 AND average>0. ROBUST = both chronological halves also median>0. Bucket edges were chosen before looking; with ~100 buckets tested, expect a few false positives, so a flag is a candidate for a separate paper variant, never a live change.

Data: 2811 closed scanner rows (916 clean, 34 artifacts excluded), 7553 exit-policy results (1860 clean), 205 closed learning trades (52 clean), 989 scanner runs.

## 1. Exit policies (clean)

| policy | lane | clean: n / win% / avg / median | stress med (-2%) | all rows: n / median | rugs |
|---|---|---|---|---|---|
| BE15_TR25 | A | n= 76 win   3.9% avg  -62.23% med  -64.68% | -66.68 | 529 / -85.16% | 185 |
| BE15_TR25 | B | n= 94 win   5.3% avg  -62.65% med  -61.69% | -63.69 | 398 / -101.60% | 153 |
| HALF20_RUN | A | n= 82 win   6.1% avg  -56.77% med  -50.94% | -52.94 | 528 / -60.55% | 194 |
| HALF20_RUN | B | n=102 win   4.9% avg  -57.65% med  -49.97% | -51.97 | 404 / -100.29% | 163 |
| HOLD15 | A | n=170 win  51.2% avg   -7.93% med   +0.23% | -1.77 | 545 / -9.79% | 143 |
| HOLD15 | B | n=155 win  61.3% avg   -1.32% med   +2.35% | 0.35 | 408 / -76.27% | 113 |
| HOLD60 | A | n= 20 win   0.0% avg -103.00% med -103.00% | -105.0 | 493 / -99.03% | 185 |
| HOLD60 | B | n= 20 win   0.0% avg -103.00% med -103.00% | -105.0 | 342 / -102.01% | 146 |
| LADDER_A | A | n=165 win  33.9% avg  -27.47% med   -3.77% | -5.77 | 562 / -45.78% | 169 |
| LADDER_A | B | n=153 win  31.4% avg  -38.00% med  -29.85% | -31.85 | 433 / -83.63% | 144 |
| LADDER_A(scanner) | A | n=427 win  22.7% avg  -29.45% med  -10.72% | -12.72 | 998 / -33.87% | 366 |
| LADDER_B(scanner) | B | n=259 win  13.1% avg  -60.94% med  -88.32% | -90.32 | 771 / -103.00% | 447 |
| LADDER_R(scanner) | R | n=230 win   2.2% avg  -75.86% med -100.81% | -102.81 | 1032 / -73.00% | 325 |
| QT20_S12 | A | n=133 win  42.1% avg  -27.58% med  -20.41% | -22.41 | 544 / -33.69% | 170 |
| QT20_S12 | B | n=191 win  48.2% avg  -22.88% med  -17.30% | -19.3 | 432 / -67.34% | 135 |
| TP30_S15_T30 | A | n=120 win  40.0% avg  -28.57% med  -24.02% | -26.02 | 541 / -40.44% | 168 |
| TP30_S15_T30 | B | n=165 win  43.6% avg  -25.14% med  -22.06% | -24.06 | 419 / -87.63% | 132 |
| TP50_S25 | A | n= 93 win  30.1% avg  -37.67% med  -48.43% | -50.43 | 539 / -75.32% | 183 |
| TP50_S25 | B | n=121 win  33.9% avg  -33.70% med  -46.03% | -48.03 | 412 / -101.08% | 150 |

## 2. Learning-book strategies (clean closed)

- A-FULLPASS: n= 11 win  36.4% avg   -9.74% med   -3.21%
- A-FULLPASS-F: n=  5 win  20.0% avg   -1.49% med   -3.21%
- A-FULLPASS-V4: n=  1 win 100.0% avg  +27.00% med  +27.00%
- A-NEARMISS: n= 14 win  14.3% avg  -27.45% med  -26.79%
- A-NEARMISS-F: n=  6 win   0.0% avg  -46.79% med  -53.05%
- A-NEARMISS-V4: n=  8 win  37.5% avg  -11.61% med  -25.99%
- B-SHADOW: n=  7 win   0.0% avg  -56.55% med  -49.88%

## 3. Flagged bucket + policy combos (clean n>=30, median>0 and avg>0)

- **QT20_S12 lane B | liq=30-60k & liq_mcap=>=.50**: n= 31 win  87.1% avg   +1.53% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=78 med +17.00%
- **QT20_S12 lane B | liq=30-60k & dex=pumpswap**: n= 34 win  82.4% avg   +0.28% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=86 med +17.00%
- **QT20_S12 lane B | vol5m=<25k & age_h=<1h**: n= 37 win  62.2% avg   +1.62% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=59 med -19.54%
- **QT20_S12 lane B | vol5m=<25k & filter_pass=F_block**: n= 32 win  68.8% avg   +2.16% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=56 med -0.16%
- **HOLD15 lane B | age_h=<1h & clone=not_clone**: n= 35 win  65.7% avg  +16.33% med  +12.94%; halves median (26.56, 10.72); ROBUST; all rows n=99 med -62.70%
- **HOLD15 lane B | source=gt_trend & clone=not_clone**: n= 37 win  64.9% avg   +4.56% med   +8.30%; halves median (25.46, 7.5); ROBUST; all rows n=95 med -87.31%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & dex=pumpswap**: n= 31 win  67.7% avg  +14.64% med   +7.50%; halves median (2.88, 12.31); ROBUST; all rows n=71 med -6.30%
- **HOLD15 lane B | clone=not_clone & filter_pass=F_block**: n= 32 win  68.8% avg   +2.66% med   +6.58%; halves median (6.88, 6.58); ROBUST; all rows n=70 med -102.30%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & filter_pass=F_block**: n= 32 win  65.6% avg  +15.17% med   +5.96%; halves median (3.29, 9.44); ROBUST; all rows n=56 med -1.52%
- **HOLD15 lane B | clone=not_clone**: n= 55 win  60.0% avg   +4.34% med   +5.66%; halves median (2.81, 7.55); ROBUST; all rows n=150 med -76.40%
- **HOLD15 lane B | dex=pumpswap & clone=not_clone**: n= 55 win  60.0% avg   +4.34% med   +5.66%; halves median (2.81, 7.55); ROBUST; all rows n=143 med -83.23%
- **HOLD15 lane B | clone=not_clone & repeat_veto=no_tag**: n= 55 win  60.0% avg   +4.34% med   +5.66%; halves median (2.81, 7.55); ROBUST; all rows n=150 med -76.40%
- **HOLD15 lane B | vol5m_share_1h=.20-.35**: n= 31 win  64.5% avg  +13.87% med   +4.43%; halves median (3.71, 7.55); ROBUST; all rows n=56 med -19.68%
- **HOLD15 lane B | vol5m_share_1h=.20-.35 & dex=pumpswap**: n= 31 win  64.5% avg  +13.87% med   +4.43%; halves median (3.71, 7.55); ROBUST; all rows n=56 med -19.68%
- **HOLD15 lane B | vol5m_share_1h=.20-.35 & repeat_veto=no_tag**: n= 31 win  64.5% avg  +13.87% med   +4.43%; halves median (3.71, 7.55); ROBUST; all rows n=56 med -19.68%
- **HOLD15 lane B | liq_mcap=>=.50 & age_h=<1h**: n= 53 win  75.5% avg   +4.75% med   +3.98%; halves median (3.28, 5.27); ROBUST; all rows n=115 med -4.31%
- **HOLD15 lane B | vol5m_share_1h=.10-.20 & age_h=<1h**: n= 35 win  71.4% avg   +3.76% med   +3.98%; halves median (2.46, 5.89); ROBUST; all rows n=122 med -100.88%
- **HOLD15 lane B | age_h=<1h & dex=pumpswap**: n= 94 win  63.8% avg   +5.77% med   +3.86%; halves median (2.88, 4.91); ROBUST; all rows n=237 med -85.82%
- **HOLD15 lane A | liq_mcap=>=.50 & age_h=<1h**: n= 45 win  77.8% avg   +9.92% med   +3.74%; halves median (3.17, 4.91); ROBUST; all rows n=87 med -3.00%
- **HOLD15 lane B | age_h=<1h**: n= 95 win  63.2% avg   +4.63% med   +3.74%; halves median (2.46, 5.09); ROBUST; all rows n=244 med -80.63%
- **HOLD15 lane B | age_h=<1h & source=gt_trend**: n= 75 win  66.7% avg   +4.12% med   +3.74%; halves median (3.47, 4.45); ROBUST; all rows n=188 med -99.07%
- **HOLD15 lane B | age_h=<1h & repeat_veto=no_tag**: n= 95 win  63.2% avg   +4.63% med   +3.74%; halves median (2.46, 5.09); ROBUST; all rows n=244 med -80.63%
- **HOLD15 lane B | age_h=<1h & filter_pass=F_block**: n= 79 win  64.6% avg   +3.14% med   +3.71%; halves median (2.88, 4.45); ROBUST; all rows n=186 med -89.98%
- **HOLD15 lane A | age_h=<1h & filter_pass=F_block**: n= 68 win  63.2% avg   +0.11% med   +3.08%; halves median (2.54, 3.86); ROBUST; all rows n=144 med -47.64%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & source=gt_trend**: n= 33 win  57.6% avg   +9.85% med   +3.07%; halves median (1.04, 7.5); ROBUST; all rows n=83 med -3.39%
- **HOLD15 lane B | liq_mcap=>=.50 & vol5m_share_1h=.10-.20**: n= 40 win  67.5% avg   +0.30% med   +2.54%; halves median (2.54, 2.79); ROBUST; all rows n=104 med -101.24%
- **HOLD15 lane B | vol1h_liq=>=20 & age_h=<1h**: n= 35 win  62.9% avg   +4.96% med   +2.46%; halves median (2.46, 2.24); ROBUST; all rows n=81 med -101.60%
- **HOLD15 lane A | liq_mcap=>=.50 & clone=clone**: n= 71 win  73.2% avg   +0.23% med   +2.35%; halves median (2.67, 1.27); ROBUST; all rows n=190 med -100.90%
- **HOLD15 lane B | hour_et=12-18**: n= 58 win  63.8% avg   +6.64% med   +2.14%; halves median (2.28, 1.94); ROBUST; all rows n=119 med -0.21%
- **HOLD15 lane B | mcap=<50k & liq_mcap=>=.50**: n= 37 win  62.2% avg   +9.93% med   +1.32%; halves median (4.75, 0.23); ROBUST; all rows n=78 med +0.56%
- **HOLD15 lane B | mcap=<50k & dex=pumpswap**: n= 39 win  61.5% avg  +19.24% med   +1.32%; halves median (7.65, 0.37); ROBUST; all rows n=84 med +0.37%
- **HOLD15 lane B | mcap=<50k & source=gt_trend**: n= 39 win  61.5% avg  +18.95% med   +1.32%; halves median (7.65, 0.37); ROBUST; all rows n=82 med +0.37%
- **HOLD15 lane B | mcap=<50k**: n= 40 win  60.0% avg  +16.18% med   +0.97%; halves median (4.74, 0.37); ROBUST; all rows n=87 med +0.02%
- **HOLD15 lane B | mcap=<50k & repeat_veto=no_tag**: n= 40 win  60.0% avg  +16.18% med   +0.97%; halves median (4.74, 0.37); ROBUST; all rows n=87 med +0.02%
- **HOLD15 lane A | liq_mcap=>=.50 & p1h_pct=0-25**: n= 40 win  70.0% avg   +0.88% med   +0.65%; halves median (2.05, 0.29); ROBUST; all rows n=139 med -100.69%
- **HOLD15 lane B | liq_mcap=>=.50 & p1h_pct=0-25**: n= 38 win  68.4% avg   +0.62% med   +0.65%; halves median (1.82, 0.23); ROBUST; all rows n=108 med -2.25%
- **HOLD15 lane B | mcap=<50k & filter_pass=F_block**: n= 39 win  59.0% avg   +6.45% med   +0.62%; halves median (1.82, 0.37); ROBUST; all rows n=81 med +0.23%
- **HOLD15 lane A | mcap=<50k**: n= 30 win  63.3% avg  +16.01% med   +0.56%; halves median (1.85, 0.23); ROBUST; all rows n=52 med +0.97%
- **HOLD15 lane A | mcap=<50k & dex=pumpswap**: n= 30 win  63.3% avg  +16.01% med   +0.56%; halves median (1.85, 0.23); ROBUST; all rows n=52 med +0.97%
- **HOLD15 lane A | mcap=<50k & filter_pass=F_block**: n= 30 win  63.3% avg  +16.01% med   +0.56%; halves median (1.85, 0.23); ROBUST; all rows n=51 med +1.32%
- **HOLD15 lane A | mcap=<50k & repeat_veto=no_tag**: n= 30 win  63.3% avg  +16.01% med   +0.56%; halves median (1.85, 0.23); ROBUST; all rows n=52 med +0.97%
- **HOLD15 lane B | p1h_pct=0-25 & clone=clone**: n= 35 win  65.7% avg   +1.34% med   +0.51%; halves median (1.66, 0.35); ROBUST; all rows n=91 med -1.83%
- **HOLD15 lane B | liq=30-60k & dex=pumpswap**: n= 30 win  53.3% avg  +10.00% med   +0.12%; halves median (8.34, 0.02); ROBUST; all rows n=69 med +0.23%
- **HOLD15 lane B | liq=30-60k & filter_pass=F_block**: n= 30 win  53.3% avg   +7.50% med   +0.12%; halves median (8.34, 0.02); ROBUST; all rows n=69 med +0.23%
- **HOLD15 lane B | p1h_pct=50-100**: n= 35 win  57.1% avg   +5.03% med   +4.91%; halves median (-0.8, 7.41); not robust (one half <= 0); all rows n=73 med -37.07%
- **HOLD15 lane B | p1h_pct=50-100 & dex=pumpswap**: n= 35 win  57.1% avg   +5.03% med   +4.91%; halves median (-0.8, 7.41); not robust (one half <= 0); all rows n=71 med -35.33%
- **HOLD15 lane B | p1h_pct=50-100 & repeat_veto=no_tag**: n= 35 win  57.1% avg   +5.03% med   +4.91%; halves median (-0.8, 7.41); not robust (one half <= 0); all rows n=73 med -37.07%
- **HOLD15 lane A | vol5m_share_1h=.20-.35**: n= 38 win  55.3% avg  +11.32% med   +2.97%; halves median (-0.8, 7.5); not robust (one half <= 0); all rows n=95 med -3.45%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & repeat_veto=no_tag**: n= 38 win  55.3% avg  +11.32% med   +2.97%; halves median (-0.8, 7.5); not robust (one half <= 0); all rows n=95 med -3.45%
- **HOLD15 lane B | liq=30-60k**: n= 31 win  51.6% avg   +6.36% med   +0.02%; halves median (8.34, -0.77); not robust (one half <= 0); all rows n=71 med +0.02%
- **HOLD15 lane B | mcap=<50k & clone=clone**: n= 31 win  51.6% avg   +4.58% med   +0.02%; halves median (-1.56, 0.12); not robust (one half <= 0); all rows n=71 med -1.56%
- **HOLD15 lane B | liq=30-60k & source=gt_trend**: n= 31 win  51.6% avg   +6.36% med   +0.02%; halves median (8.34, -0.77); not robust (one half <= 0); all rows n=71 med +0.02%
- **HOLD15 lane B | liq=30-60k & repeat_veto=no_tag**: n= 31 win  51.6% avg   +6.36% med   +0.02%; halves median (8.34, -0.77); not robust (one half <= 0); all rows n=71 med +0.02%

## 4. Best candidates (clean n>=30, ranked by median; single features and pairs)

By median (beware: a near-zero median with a very negative average = many flat trades plus a rug tail):
- TP30_S15_T30 lane B | mcap=<50k: n= 35 win  65.7% avg   -8.54% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50: n= 48 win  64.6% avg  -20.41% med  +27.00%; halves median (27.0, -103.0)
- TP30_S15_T30 lane B | vol5m_share_1h=.20-.35: n= 34 win  61.8% avg   -8.09% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | p1h_pct=>=200: n= 50 win  52.0% avg  -15.06% med  +27.00%; halves median (-20.82, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & age_h=<1h: n= 32 win  65.6% avg  -10.12% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & dex=pumpswap: n= 33 win  69.7% avg   -5.09% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & source=gt_trend: n= 32 win  68.8% avg   -6.37% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & filter_pass=F_block: n= 32 win  65.6% avg  -10.16% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & repeat_veto=no_tag: n= 35 win  65.7% avg   -8.54% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & age_h=<1h: n= 36 win  72.2% avg  -10.23% med  +27.00%; halves median (27.0, 27.0)

By average (what the bankroll actually earns):
- HOLD15 lane B | mcap=<50k & dex=pumpswap: n= 39 win  61.5% avg  +19.24% med   +1.32%; halves median (7.65, 0.37)
- HOLD15 lane B | mcap=<50k & source=gt_trend: n= 39 win  61.5% avg  +18.95% med   +1.32%; halves median (7.65, 0.37)
- HOLD15 lane B | liq_mcap=.20-.50 & age_h=<1h: n= 31 win  48.4% avg  +16.51% med   -0.21%; halves median (-24.52, 14.18)
- HOLD15 lane B | age_h=<1h & clone=not_clone: n= 35 win  65.7% avg  +16.33% med  +12.94%; halves median (26.56, 10.72)
- HOLD15 lane B | mcap=<50k: n= 40 win  60.0% avg  +16.18% med   +0.97%; halves median (4.74, 0.37)
- HOLD15 lane B | mcap=<50k & repeat_veto=no_tag: n= 40 win  60.0% avg  +16.18% med   +0.97%; halves median (4.74, 0.37)
- HOLD15 lane A | mcap=<50k: n= 30 win  63.3% avg  +16.01% med   +0.56%; halves median (1.85, 0.23)
- HOLD15 lane A | mcap=<50k & dex=pumpswap: n= 30 win  63.3% avg  +16.01% med   +0.56%; halves median (1.85, 0.23)
- HOLD15 lane A | mcap=<50k & filter_pass=F_block: n= 30 win  63.3% avg  +16.01% med   +0.56%; halves median (1.85, 0.23)
- HOLD15 lane A | mcap=<50k & repeat_veto=no_tag: n= 30 win  63.3% avg  +16.01% med   +0.56%; halves median (1.85, 0.23)

## 5. Single-feature buckets for the lane A ladder (clean, n>=10)

- mcap: >=5M: n=69 med -3.1% avg -4.3%; 1-5M: n=40 med -6.2% avg -12.8%; 250k-1M: n=54 med -25.2% avg -27.8%; <50k: n=53 med -25.5% avg -34.0%; 50-100k: n=139 med -30.2% avg -40.0%; 100-250k: n=72 med -30.8% avg -40.3%
- liq: >=150k: n=120 med -3.1% avg -9.6%; 60-150k: n=139 med -7.1% avg -33.6%; 30-60k: n=63 med -29.6% avg -37.7%; 20-30k: n=46 med -36.9% avg -37.2%; <20k: n=59 med -48.4% avg -45.3%
- liq_mcap: >=.50: n=150 med -2.0% avg -35.6%; <.05: n=32 med -3.7% avg -5.8%; .05-.10: n=41 med -6.2% avg -14.8%; .10-.20: n=88 med -21.4% avg -27.6%; .20-.50: n=116 med -30.9% avg -34.6%
- vol5m: >=250k: n=112 med -0.9% avg -32.4%; 25-50k: n=166 med -9.0% avg -20.2%; 50-100k: n=84 med -9.8% avg -23.4%; 100-250k: n=65 med -47.0% avg -55.8%
- vol1h_liq: <2: n=104 med -3.3% avg -6.5%; >=20: n=123 med -8.8% avg -41.4%; 5-10: n=66 med -29.1% avg -32.3%; 10-20: n=79 med -29.6% avg -37.2%; 2-5: n=55 med -29.7% avg -31.5%
- vol5m_share_1h: <.10: n=114 med -4.3% avg -26.1%; .10-.20: n=134 med -7.2% avg -32.2%; .20-.35: n=75 med -16.2% avg -33.1%; >=.35: n=104 med -25.8% avg -26.9%
- p1h_pct: 0-25: n=138 med -3.0% avg -19.5%; <0: n=68 med -4.3% avg -12.3%; 50-100: n=81 med -26.8% avg -35.4%; 25-50: n=54 med -30.0% avg -40.4%; 100-200: n=86 med -34.1% avg -46.6%
- age_h: >=7d: n=98 med -3.3% avg -4.6%; 2-6h: n=40 med -6.1% avg -31.7%; 1-7d: n=12 med -14.2% avg -21.2%; 6-24h: n=27 med -22.8% avg -24.8%; 1-2h: n=68 med -25.7% avg -38.2%; <1h: n=182 med -36.1% avg -40.3%
- hour_et: 06-12: n=111 med -8.4% avg -20.5%; 00-06: n=79 med -9.2% avg -35.7%; 12-18: n=114 med -11.4% avg -28.9%; 18-24: n=123 med -26.1% avg -34.0%
- dex: meteora: n=16 med -3.0% avg -3.8%; raydium-clmm: n=32 med -3.2% avg -3.4%; raydium: n=18 med -6.1% avg -6.6%; pumpswap: n=355 med -25.8% avg -34.1%
- source: gt_vol24: n=48 med -3.0% avg -26.5%; gt_trend: n=310 med -7.2% avg -29.5%; ds_profiles: n=59 med -37.7% avg -30.5%
- clone: not_clone: n=201 med -8.4% avg -24.5%; clone: n=226 med -16.0% avg -33.8%
- filter_pass: F_pass: n=157 med -6.8% avg -18.0%; F_block: n=270 med -21.3% avg -36.1%
- repeat_veto: repeat: n=91 med -8.7% avg -25.1%; no_tag: n=336 med -11.7% avg -30.6%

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

## 7. Notes for the 9 PM review

- Make at most one change. Prefer: (a) add a separately tracked paper variant for a ROBUST flagged combo; (b) otherwise leave entries alone and watch exits.csv fill in.
- Exit-policy comparisons are only valid within exits.csv (same entries, same path). The scanner ladders in section 1 are a different, larger sample.
- Gate for anything real is unchanged: 30+ clean closed, positive avg AND median, plus explicit human sign-off.
