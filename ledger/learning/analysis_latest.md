# Learning-book analysis (2026-12-22 21:43 EST)

Paper only. All nets are after the 3% fee and 2% stop slippage. Judge on CLEAN rows (no >10 min scanner gap while open). Flag rule: clean n>=30, median>0 AND average>0. ROBUST = both chronological halves also median>0. Bucket edges were chosen before looking; with ~100 buckets tested, expect a few false positives, so a flag is a candidate for a separate paper variant, never a live change.

Data: 2889 closed scanner rows (939 clean, 46 artifacts excluded), 7876 exit-policy results (1935 clean), 207 closed learning trades (53 clean), 1008 scanner runs.

## 1. Exit policies (clean)

| policy | lane | clean: n / win% / avg / median | stress med (-2%) | all rows: n / median | rugs |
|---|---|---|---|---|---|
| BE15_TR25 | A | n= 79 win   3.8% avg  -62.98% med  -64.73% | -66.73 | 552 / -87.09% | 193 |
| BE15_TR25 | B | n= 98 win   5.1% avg  -62.06% med  -56.64% | -58.64 | 415 / -101.58% | 157 |
| HALF20_RUN | A | n= 87 win   5.7% avg  -56.83% med  -49.16% | -51.16 | 551 / -62.35% | 201 |
| HALF20_RUN | B | n=107 win   4.7% avg  -56.97% med  -48.43% | -50.43 | 421 / -100.21% | 167 |
| HOLD15 | A | n=175 win  50.3% avg   -8.30% med   +0.02% | -1.98 | 565 / -10.63% | 148 |
| HOLD15 | B | n=160 win  61.2% avg   -1.62% med   +2.31% | 0.31 | 423 / -72.14% | 115 |
| HOLD60 | A | n= 21 win   0.0% avg -103.00% med -103.00% | -105.0 | 514 / -99.35% | 193 |
| HOLD60 | B | n= 20 win   0.0% avg -103.00% med -103.00% | -105.0 | 358 / -101.94% | 150 |
| LADDER_A | A | n=172 win  33.1% avg  -27.80% med   -3.85% | -5.86 | 585 / -45.80% | 178 |
| LADDER_A | B | n=160 win  31.9% avg  -37.47% med  -29.34% | -31.34 | 450 / -83.42% | 149 |
| LADDER_A(scanner) | A | n=437 win  22.4% avg  -30.05% med  -12.63% | -14.63 | 1023 / -34.23% | 379 |
| LADDER_B(scanner) | B | n=268 win  12.7% avg  -61.87% med  -89.00% | -91.0 | 797 / -103.00% | 465 |
| LADDER_R(scanner) | R | n=234 win   2.1% avg  -75.91% med -100.81% | -102.81 | 1056 / -75.78% | 333 |
| QT20_S12 | A | n=140 win  40.0% avg  -28.53% med  -20.45% | -22.45 | 567 / -34.06% | 176 |
| QT20_S12 | B | n=198 win  47.5% avg  -22.96% med  -17.31% | -19.31 | 450 / -64.82% | 139 |
| TP30_S15_T30 | A | n=125 win  38.4% avg  -29.75% med  -24.89% | -26.89 | 564 / -40.96% | 175 |
| TP30_S15_T30 | B | n=172 win  43.0% avg  -25.06% med  -22.59% | -24.59 | 437 / -86.49% | 136 |
| TP50_S25 | A | n= 96 win  29.2% avg  -39.05% med  -48.80% | -50.8 | 562 / -76.97% | 191 |
| TP50_S25 | B | n=125 win  32.8% avg  -34.31% med  -44.68% | -46.68 | 429 / -101.03% | 154 |

## 2. Learning-book strategies (clean closed)

- A-FULLPASS: n= 11 win  36.4% avg   -9.74% med   -3.21%
- A-FULLPASS-F: n=  5 win  20.0% avg   -1.49% med   -3.21%
- A-FULLPASS-V4: n=  1 win 100.0% avg  +27.00% med  +27.00%
- A-NEARMISS: n= 14 win  14.3% avg  -27.45% med  -26.79%
- A-NEARMISS-F: n=  6 win   0.0% avg  -46.79% med  -53.05%
- A-NEARMISS-V4: n=  9 win  33.3% avg  -14.78% med  -26.82%
- B-SHADOW: n=  7 win   0.0% avg  -56.55% med  -49.88%

## 3. Flagged bucket + policy combos (clean n>=30, median>0 and avg>0)

- **QT20_S12 lane B | liq=30-60k & liq_mcap=>=.50**: n= 32 win  87.5% avg   +2.01% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=83 med +17.00%
- **QT20_S12 lane B | liq=30-60k & dex=pumpswap**: n= 35 win  82.9% avg   +0.76% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=91 med +17.00%
- **QT20_S12 lane B | vol5m=<25k & age_h=<1h**: n= 39 win  64.1% avg   +2.41% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=61 med -18.46%
- **QT20_S12 lane B | vol5m=<25k & filter_pass=F_block**: n= 36 win  66.7% avg   +1.63% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=63 med +17.00%
- **HOLD15 lane B | age_h=<1h & clone=not_clone**: n= 36 win  63.9% avg  +14.87% med  +10.72%; halves median (11.78, 10.72); ROBUST; all rows n=102 med -67.42%
- **HOLD15 lane B | source=gt_trend & clone=not_clone**: n= 38 win  63.2% avg   +3.48% med   +7.96%; halves median (33.85, 5.66); ROBUST; all rows n=99 med -83.23%
- **HOLD15 lane B | clone=not_clone & filter_pass=F_block**: n= 32 win  68.8% avg   +2.66% med   +6.58%; halves median (6.88, 6.58); ROBUST; all rows n=72 med -102.30%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & dex=pumpswap**: n= 32 win  65.6% avg  +13.99% med   +5.96%; halves median (3.29, 9.44); ROBUST; all rows n=75 med -6.30%
- **HOLD15 lane B | vol5m_share_1h=.20-.35 & age_h=<1h**: n= 30 win  66.7% avg  +14.46% med   +5.96%; halves median (4.43, 7.5); ROBUST; all rows n=52 med -32.59%
- **HOLD15 lane B | clone=not_clone**: n= 56 win  58.9% avg   +3.61% med   +5.56%; halves median (2.62, 7.55); ROBUST; all rows n=156 med -76.40%
- **HOLD15 lane B | dex=pumpswap & clone=not_clone**: n= 56 win  58.9% avg   +3.61% med   +5.56%; halves median (2.62, 7.55); ROBUST; all rows n=148 med -84.53%
- **HOLD15 lane B | clone=not_clone & repeat_veto=no_tag**: n= 56 win  58.9% avg   +3.61% med   +5.56%; halves median (2.62, 7.55); ROBUST; all rows n=156 med -76.40%
- **HOLD15 lane B | p1h_pct=50-100**: n= 36 win  58.3% avg   +5.06% med   +4.98%; halves median (1.04, 6.25); ROBUST; all rows n=75 med -35.33%
- **HOLD15 lane B | p1h_pct=50-100 & dex=pumpswap**: n= 36 win  58.3% avg   +5.06% med   +4.98%; halves median (1.04, 6.25); ROBUST; all rows n=72 med -32.95%
- **HOLD15 lane B | p1h_pct=50-100 & repeat_veto=no_tag**: n= 36 win  58.3% avg   +5.06% med   +4.98%; halves median (1.04, 6.25); ROBUST; all rows n=75 med -35.33%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & filter_pass=F_block**: n= 33 win  63.6% avg  +14.52% med   +4.43%; halves median (3.29, 7.61); ROBUST; all rows n=60 med -2.38%
- **HOLD15 lane B | vol5m_share_1h=.20-.35**: n= 32 win  62.5% avg  +12.30% med   +4.07%; halves median (4.07, 5.29); ROBUST; all rows n=58 med -29.23%
- **HOLD15 lane B | vol5m_share_1h=.20-.35 & dex=pumpswap**: n= 32 win  62.5% avg  +12.30% med   +4.07%; halves median (4.07, 5.29); ROBUST; all rows n=58 med -29.23%
- **HOLD15 lane B | vol5m_share_1h=.20-.35 & repeat_veto=no_tag**: n= 32 win  62.5% avg  +12.30% med   +4.07%; halves median (4.07, 5.29); ROBUST; all rows n=58 med -29.23%
- **HOLD15 lane B | liq_mcap=>=.50 & age_h=<1h**: n= 53 win  75.5% avg   +4.75% med   +3.98%; halves median (3.28, 5.27); ROBUST; all rows n=115 med -4.31%
- **HOLD15 lane B | vol5m_share_1h=.10-.20 & age_h=<1h**: n= 35 win  71.4% avg   +3.76% med   +3.98%; halves median (2.46, 5.89); ROBUST; all rows n=122 med -100.88%
- **HOLD15 lane A | liq_mcap=>=.50 & age_h=<1h**: n= 45 win  77.8% avg   +9.92% med   +3.74%; halves median (3.17, 4.91); ROBUST; all rows n=87 med -3.00%
- **HOLD15 lane B | age_h=<1h & dex=pumpswap**: n= 95 win  63.2% avg   +5.33% med   +3.74%; halves median (2.88, 4.45); ROBUST; all rows n=241 med -88.47%
- **HOLD15 lane B | age_h=<1h**: n= 96 win  62.5% avg   +4.20% med   +3.73%; halves median (2.67, 4.45); ROBUST; all rows n=248 med -84.53%
- **HOLD15 lane B | age_h=<1h & source=gt_trend**: n= 76 win  65.8% avg   +3.59% med   +3.73%; halves median (3.17, 4.45); ROBUST; all rows n=191 med -98.87%
- **HOLD15 lane B | age_h=<1h & repeat_veto=no_tag**: n= 96 win  62.5% avg   +4.20% med   +3.73%; halves median (2.67, 4.45); ROBUST; all rows n=248 med -84.53%
- **HOLD15 lane B | age_h=<1h & filter_pass=F_block**: n= 79 win  64.6% avg   +3.14% med   +3.71%; halves median (2.88, 4.45); ROBUST; all rows n=188 med -92.39%
- **HOLD15 lane A | age_h=<1h & filter_pass=F_block**: n= 68 win  63.2% avg   +0.11% med   +3.08%; halves median (2.54, 3.86); ROBUST; all rows n=144 med -47.64%
- **HOLD15 lane B | liq_mcap=>=.50 & vol5m_share_1h=.10-.20**: n= 41 win  68.3% avg   +0.43% med   +2.63%; halves median (2.54, 3.74); ROBUST; all rows n=106 med -99.49%
- **HOLD15 lane B | vol1h_liq=>=20 & age_h=<1h**: n= 35 win  62.9% avg   +4.96% med   +2.46%; halves median (2.46, 2.24); ROBUST; all rows n=82 med -101.33%
- **HOLD15 lane B | hour_et=12-18**: n= 60 win  61.7% avg   +5.32% med   +1.97%; halves median (2.14, 1.23); ROBUST; all rows n=127 med -1.86%
- **HOLD15 lane B | mcap=<50k & liq_mcap=>=.50**: n= 39 win  64.1% avg   +9.57% med   +1.32%; halves median (1.85, 0.37); ROBUST; all rows n=82 med +0.97%
- **HOLD15 lane B | mcap=<50k & dex=pumpswap**: n= 41 win  63.4% avg  +18.44% med   +1.32%; halves median (4.75, 0.23); ROBUST; all rows n=88 med +0.56%
- **HOLD15 lane B | mcap=<50k & source=gt_trend**: n= 41 win  63.4% avg  +18.16% med   +1.32%; halves median (4.75, 0.23); ROBUST; all rows n=86 med +0.56%
- **HOLD15 lane B | mcap=<50k**: n= 42 win  61.9% avg  +15.55% med   +0.97%; halves median (1.85, 0.23); ROBUST; all rows n=91 med +0.23%
- **HOLD15 lane B | mcap=<50k & repeat_veto=no_tag**: n= 42 win  61.9% avg  +15.55% med   +0.97%; halves median (1.85, 0.23); ROBUST; all rows n=91 med +0.23%
- **HOLD15 lane B | liq_mcap=>=.50 & p1h_pct=0-25**: n= 40 win  70.0% avg   +0.73% med   +0.65%; halves median (1.74, 0.19); ROBUST; all rows n=113 med -2.03%
- **HOLD15 lane B | mcap=<50k & filter_pass=F_block**: n= 41 win  61.0% avg   +6.27% med   +0.62%; halves median (1.83, 0.23); ROBUST; all rows n=85 med +0.51%
- **HOLD15 lane A | mcap=<50k**: n= 30 win  63.3% avg  +16.01% med   +0.56%; halves median (1.85, 0.23); ROBUST; all rows n=53 med +1.32%
- **HOLD15 lane A | mcap=<50k & dex=pumpswap**: n= 30 win  63.3% avg  +16.01% med   +0.56%; halves median (1.85, 0.23); ROBUST; all rows n=53 med +1.32%
- **HOLD15 lane A | mcap=<50k & filter_pass=F_block**: n= 30 win  63.3% avg  +16.01% med   +0.56%; halves median (1.85, 0.23); ROBUST; all rows n=52 med +1.57%
- **HOLD15 lane A | mcap=<50k & repeat_veto=no_tag**: n= 30 win  63.3% avg  +16.01% med   +0.56%; halves median (1.85, 0.23); ROBUST; all rows n=53 med +1.32%
- **HOLD15 lane B | p1h_pct=0-25 & clone=clone**: n= 37 win  67.6% avg   +1.42% med   +0.51%; halves median (1.17, 0.48); ROBUST; all rows n=95 med -0.78%
- **HOLD15 lane B | liq=30-60k & liq_mcap=>=.50**: n= 31 win  58.1% avg   +7.47% med   +0.23%; halves median (8.34, 0.19); ROBUST; all rows n=68 med +0.56%
- **HOLD15 lane B | liq=30-60k & dex=pumpswap**: n= 32 win  56.2% avg   +9.55% med   +0.19%; halves median (3.78, 0.19); ROBUST; all rows n=73 med +0.51%
- **HOLD15 lane B | liq=30-60k & filter_pass=F_block**: n= 32 win  56.2% avg   +7.21% med   +0.19%; halves median (3.78, 0.19); ROBUST; all rows n=73 med +0.51%
- **HOLD15 lane B | liq=30-60k**: n= 33 win  54.5% avg   +6.14% med   +0.15%; halves median (3.78, 0.15); ROBUST; all rows n=76 med +0.19%
- **HOLD15 lane B | liq=30-60k & source=gt_trend**: n= 33 win  54.5% avg   +6.14% med   +0.15%; halves median (3.78, 0.15); ROBUST; all rows n=76 med +0.19%
- **HOLD15 lane B | liq=30-60k & repeat_veto=no_tag**: n= 33 win  54.5% avg   +6.14% med   +0.15%; halves median (3.78, 0.15); ROBUST; all rows n=76 med +0.19%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & source=gt_trend**: n= 34 win  55.9% avg   +9.37% med   +2.97%; halves median (-0.8, 7.5); not robust (one half <= 0); all rows n=86 med -3.42%
- **HOLD15 lane A | vol5m_share_1h=.20-.35**: n= 39 win  53.8% avg  +10.87% med   +2.88%; halves median (-0.8, 5.29); not robust (one half <= 0); all rows n=100 med -3.54%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & repeat_veto=no_tag**: n= 39 win  53.8% avg  +10.87% med   +2.88%; halves median (-0.8, 5.29); not robust (one half <= 0); all rows n=100 med -3.54%
- **HOLD15 lane B | mcap=<50k & clone=clone**: n= 33 win  54.5% avg   +4.47% med   +0.15%; halves median (-0.53, 0.15); not robust (one half <= 0); all rows n=75 med +0.15%

## 4. Best candidates (clean n>=30, ranked by median; single features and pairs)

By median (beware: a near-zero median with a very negative average = many flat trades plus a rug tail):
- TP30_S15_T30 lane B | mcap=<50k: n= 36 win  66.7% avg   -7.55% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq=30-60k: n= 30 win  70.0% avg   -4.27% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50: n= 49 win  65.3% avg  -19.44% med  +27.00%; halves median (27.0, -103.0)
- TP30_S15_T30 lane B | vol5m_share_1h=.20-.35: n= 35 win  60.0% avg   -8.94% med  +27.00%; halves median (27.0, -1.43)
- TP30_S15_T30 lane B | p1h_pct=>=200: n= 53 win  52.8% avg  -13.90% med  +27.00%; halves median (-21.62, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & age_h=<1h: n= 33 win  66.7% avg   -8.99% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & dex=pumpswap: n= 34 win  70.6% avg   -4.15% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & source=gt_trend: n= 33 win  69.7% avg   -5.36% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & filter_pass=F_block: n= 33 win  66.7% avg   -9.03% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & repeat_veto=no_tag: n= 36 win  66.7% avg   -7.55% med  +27.00%; halves median (27.0, 27.0)

By average (what the bankroll actually earns):
- HOLD15 lane B | mcap=<50k & dex=pumpswap: n= 41 win  63.4% avg  +18.44% med   +1.32%; halves median (4.75, 0.23)
- HOLD15 lane B | mcap=<50k & source=gt_trend: n= 41 win  63.4% avg  +18.16% med   +1.32%; halves median (4.75, 0.23)
- HOLD15 lane B | liq_mcap=.20-.50 & age_h=<1h: n= 31 win  48.4% avg  +16.51% med   -0.21%; halves median (-24.52, 14.18)
- HOLD15 lane A | mcap=<50k: n= 30 win  63.3% avg  +16.01% med   +0.56%; halves median (1.85, 0.23)
- HOLD15 lane A | mcap=<50k & dex=pumpswap: n= 30 win  63.3% avg  +16.01% med   +0.56%; halves median (1.85, 0.23)
- HOLD15 lane A | mcap=<50k & filter_pass=F_block: n= 30 win  63.3% avg  +16.01% med   +0.56%; halves median (1.85, 0.23)
- HOLD15 lane A | mcap=<50k & repeat_veto=no_tag: n= 30 win  63.3% avg  +16.01% med   +0.56%; halves median (1.85, 0.23)
- HOLD15 lane B | mcap=<50k: n= 42 win  61.9% avg  +15.55% med   +0.97%; halves median (1.85, 0.23)
- HOLD15 lane B | mcap=<50k & repeat_veto=no_tag: n= 42 win  61.9% avg  +15.55% med   +0.97%; halves median (1.85, 0.23)
- HOLD15 lane B | vol5m=<25k: n= 30 win  50.0% avg  +15.21% med   -0.03%; halves median (-1.86, 5.49)

## 5. Single-feature buckets for the lane A ladder (clean, n>=10)

- mcap: >=5M: n=69 med -3.1% avg -4.3%; 1-5M: n=41 med -6.2% avg -12.7%; 250k-1M: n=54 med -25.2% avg -27.8%; <50k: n=53 med -25.5% avg -34.0%; 50-100k: n=146 med -30.4% avg -40.9%; 100-250k: n=74 med -32.0% avg -41.2%
- liq: >=150k: n=121 med -3.1% avg -10.3%; 60-150k: n=143 med -7.1% avg -34.1%; 30-60k: n=65 med -26.2% avg -36.5%; 20-30k: n=47 med -39.8% avg -37.3%; <20k: n=61 med -48.5% avg -47.2%
- liq_mcap: >=.50: n=156 med -2.1% avg -36.2%; <.05: n=32 med -3.7% avg -5.8%; .05-.10: n=42 med -6.2% avg -14.6%; .10-.20: n=90 med -23.2% avg -28.6%; .20-.50: n=117 med -31.1% avg -35.2%
- vol5m: >=250k: n=113 med -0.8% avg -32.1%; 25-50k: n=170 med -9.0% avg -20.6%; 50-100k: n=86 med -11.8% avg -25.2%; 100-250k: n=68 med -47.0% avg -56.4%
- vol1h_liq: <2: n=104 med -3.3% avg -6.5%; >=20: n=125 med -8.8% avg -41.5%; 5-10: n=72 med -29.1% avg -34.0%; 10-20: n=80 med -29.7% avg -38.0%; 2-5: n=56 med -29.8% avg -31.7%
- vol5m_share_1h: <.10: n=119 med -4.2% avg -26.7%; .10-.20: n=135 med -7.3% avg -32.8%; .20-.35: n=77 med -16.2% avg -32.9%; >=.35: n=106 med -26.1% avg -28.3%
- p1h_pct: 0-25: n=142 med -3.0% avg -20.4%; <0: n=70 med -4.3% avg -12.6%; 50-100: n=83 med -26.8% avg -35.7%; 25-50: n=54 med -30.0% avg -40.4%; 100-200: n=88 med -35.0% avg -47.9%
- age_h: >=7d: n=98 med -3.3% avg -4.6%; 2-6h: n=40 med -6.1% avg -31.7%; 1-7d: n=12 med -14.2% avg -21.2%; 6-24h: n=32 med -18.4% avg -25.6%; 1-2h: n=70 med -25.7% avg -38.5%; <1h: n=185 med -37.5% avg -41.3%
- hour_et: 06-12: n=111 med -8.4% avg -20.5%; 12-18: n=117 med -8.8% avg -29.1%; 00-06: n=83 med -14.0% avg -37.1%; 18-24: n=126 med -26.1% avg -34.7%
- dex: meteora: n=16 med -3.0% avg -3.8%; raydium-clmm: n=32 med -3.2% avg -3.4%; raydium: n=18 med -6.1% avg -6.6%; pumpswap: n=365 med -26.1% avg -34.7%
- source: gt_vol24: n=48 med -3.0% avg -26.5%; gt_trend: n=320 med -7.3% avg -30.3%; ds_profiles: n=59 med -37.7% avg -30.5%
- clone: not_clone: n=203 med -8.8% avg -25.0%; clone: n=234 med -16.0% avg -34.4%
- filter_pass: F_pass: n=158 med -6.9% avg -18.1%; F_block: n=279 med -21.8% avg -36.8%
- repeat_veto: repeat: n=91 med -8.7% avg -25.1%; no_tag: n=346 med -13.3% avg -31.4%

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

## 7. Notes for the 9 PM review

- Make at most one change. Prefer: (a) add a separately tracked paper variant for a ROBUST flagged combo; (b) otherwise leave entries alone and watch exits.csv fill in.
- Exit-policy comparisons are only valid within exits.csv (same entries, same path). The scanner ladders in section 1 are a different, larger sample.
- Gate for anything real is unchanged: 30+ clean closed, positive avg AND median, plus explicit human sign-off.
