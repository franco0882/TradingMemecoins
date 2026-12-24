# Learning-book analysis (2026-12-23 20:40 EST)

Paper only. All nets are after the 3% fee and 2% stop slippage. Judge on CLEAN rows (no >10 min scanner gap while open). Flag rule: clean n>=30, median>0 AND average>0. ROBUST = both chronological halves also median>0. Bucket edges were chosen before looking; with ~100 buckets tested, expect a few false positives, so a flag is a candidate for a separate paper variant, never a live change.

Data: 2964 closed scanner rows (954 clean, 46 artifacts excluded), 8117 exit-policy results (1990 clean), 210 closed learning trades (54 clean), 1027 scanner runs.

## 1. Exit policies (clean)

| policy | lane | clean: n / win% / avg / median | stress med (-2%) | all rows: n / median | rugs |
|---|---|---|---|---|---|
| BE15_TR25 | A | n= 83 win   3.6% avg  -62.95% med  -64.73% | -66.73 | 571 / -86.42% | 196 |
| BE15_TR25 | B | n=101 win   5.0% avg  -62.35% med  -58.75% | -60.75 | 427 / -101.52% | 159 |
| HALF20_RUN | A | n= 91 win   5.5% avg  -56.43% med  -48.43% | -50.43 | 571 / -58.75% | 205 |
| HALF20_RUN | B | n=110 win   4.5% avg  -56.10% med  -46.70% | -48.7 | 434 / -100.03% | 170 |
| HOLD15 | A | n=176 win  50.0% avg   -8.83% med   -0.08% | -2.08 | 581 / -12.67% | 151 |
| HOLD15 | B | n=161 win  60.9% avg   -2.23% med   +2.28% | 0.28 | 433 / -74.76% | 117 |
| HOLD60 | A | n= 21 win   0.0% avg -103.00% med -103.00% | -105.0 | 530 / -99.58% | 196 |
| HOLD60 | B | n= 20 win   0.0% avg -103.00% med -103.00% | -105.0 | 368 / -101.85% | 152 |
| LADDER_A | A | n=176 win  32.4% avg  -28.59% med   -4.17% | -6.17 | 605 / -46.03% | 182 |
| LADDER_A | B | n=163 win  31.3% avg  -38.10% med  -29.85% | -31.85 | 462 / -82.56% | 152 |
| LADDER_A(scanner) | A | n=442 win  22.2% avg  -30.51% med  -13.98% | -15.98 | 1047 / -36.54% | 392 |
| LADDER_B(scanner) | B | n=271 win  12.5% avg  -61.98% med  -88.76% | -90.76 | 812 / -103.00% | 473 |
| LADDER_R(scanner) | R | n=241 win   2.1% avg  -76.02% med -100.90% | -102.9 | 1092 / -75.92% | 343 |
| QT20_S12 | A | n=146 win  39.7% avg  -28.26% med  -20.45% | -22.45 | 586 / -34.47% | 179 |
| QT20_S12 | B | n=204 win  48.5% avg  -21.98% med  -17.21% | -19.21 | 462 / -61.84% | 141 |
| TP30_S15_T30 | A | n=130 win  38.5% avg  -29.33% med  -25.02% | -27.02 | 583 / -40.44% | 178 |
| TP30_S15_T30 | B | n=177 win  43.5% avg  -24.23% med  -22.43% | -24.43 | 449 / -83.21% | 138 |
| TP50_S25 | A | n=101 win  28.7% avg  -39.13% med  -48.43% | -50.43 | 581 / -75.32% | 194 |
| TP50_S25 | B | n=130 win  33.1% avg  -33.92% med  -43.52% | -45.52 | 441 / -100.93% | 156 |

## 2. Learning-book strategies (clean closed)

- A-FULLPASS: n= 11 win  36.4% avg   -9.74% med   -3.21%
- A-FULLPASS-F: n=  5 win  20.0% avg   -1.49% med   -3.21%
- A-FULLPASS-V4: n=  1 win 100.0% avg  +27.00% med  +27.00%
- A-NEARMISS: n= 14 win  14.3% avg  -27.45% med  -26.79%
- A-NEARMISS-F: n=  6 win   0.0% avg  -46.79% med  -53.05%
- A-NEARMISS-V4: n= 10 win  40.0% avg  -10.61% med  -25.99%
- B-SHADOW: n=  7 win   0.0% avg  -56.55% med  -49.88%

## 3. Flagged bucket + policy combos (clean n>=30, median>0 and avg>0)

- **TP30_S15_T30 lane B | vol5m=<25k & age_h=<1h**: n= 30 win  56.7% avg   +1.72% med  +27.00%; halves median (27.0, 27.0); ROBUST; all rows n=55 med -22.45%
- **QT20_S12 lane B | liq=30-60k & liq_mcap=>=.50**: n= 32 win  87.5% avg   +2.01% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=86 med +17.00%
- **QT20_S12 lane B | liq=30-60k & dex=pumpswap**: n= 35 win  82.9% avg   +0.76% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=94 med +17.00%
- **QT20_S12 lane B | vol5m=<25k & age_h=<1h**: n= 40 win  65.0% avg   +2.77% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=62 med -18.33%
- **QT20_S12 lane B | vol5m=<25k & filter_pass=F_block**: n= 38 win  68.4% avg   +2.44% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=66 med +17.00%
- **HOLD15 lane B | age_h=<1h & clone=not_clone**: n= 36 win  63.9% avg  +14.87% med  +10.72%; halves median (11.78, 10.72); ROBUST; all rows n=103 med -72.14%
- **HOLD15 lane B | source=gt_trend & clone=not_clone**: n= 38 win  63.2% avg   +3.48% med   +7.96%; halves median (33.85, 5.66); ROBUST; all rows n=100 med -85.27%
- **HOLD15 lane B | clone=not_clone & filter_pass=F_block**: n= 32 win  68.8% avg   +2.66% med   +6.58%; halves median (6.88, 6.58); ROBUST; all rows n=72 med -102.30%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & dex=pumpswap**: n= 32 win  65.6% avg  +13.99% med   +5.96%; halves median (3.29, 9.44); ROBUST; all rows n=76 med -6.40%
- **HOLD15 lane B | vol5m_share_1h=.20-.35 & age_h=<1h**: n= 30 win  66.7% avg  +14.46% med   +5.96%; halves median (4.43, 7.5); ROBUST; all rows n=52 med -32.59%
- **HOLD15 lane B | clone=not_clone**: n= 56 win  58.9% avg   +3.61% med   +5.56%; halves median (2.62, 7.55); ROBUST; all rows n=157 med -78.03%
- **HOLD15 lane B | dex=pumpswap & clone=not_clone**: n= 56 win  58.9% avg   +3.61% med   +5.56%; halves median (2.62, 7.55); ROBUST; all rows n=149 med -85.82%
- **HOLD15 lane B | clone=not_clone & repeat_veto=no_tag**: n= 56 win  58.9% avg   +3.61% med   +5.56%; halves median (2.62, 7.55); ROBUST; all rows n=157 med -78.03%
- **HOLD15 lane B | p1h_pct=50-100**: n= 37 win  56.8% avg   +2.21% med   +4.91%; halves median (1.04, 5.99); ROBUST; all rows n=79 med -37.07%
- **HOLD15 lane B | p1h_pct=50-100 & dex=pumpswap**: n= 37 win  56.8% avg   +2.21% med   +4.91%; halves median (1.04, 5.99); ROBUST; all rows n=76 med -36.20%
- **HOLD15 lane B | p1h_pct=50-100 & repeat_veto=no_tag**: n= 37 win  56.8% avg   +2.21% med   +4.91%; halves median (1.04, 5.99); ROBUST; all rows n=79 med -37.07%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & filter_pass=F_block**: n= 33 win  63.6% avg  +14.52% med   +4.43%; halves median (3.29, 7.61); ROBUST; all rows n=62 med -2.38%
- **HOLD15 lane B | vol5m_share_1h=.20-.35**: n= 32 win  62.5% avg  +12.30% med   +4.07%; halves median (4.07, 5.29); ROBUST; all rows n=58 med -29.23%
- **HOLD15 lane B | vol5m_share_1h=.20-.35 & dex=pumpswap**: n= 32 win  62.5% avg  +12.30% med   +4.07%; halves median (4.07, 5.29); ROBUST; all rows n=58 med -29.23%
- **HOLD15 lane B | vol5m_share_1h=.20-.35 & repeat_veto=no_tag**: n= 32 win  62.5% avg  +12.30% med   +4.07%; halves median (4.07, 5.29); ROBUST; all rows n=58 med -29.23%
- **HOLD15 lane B | liq_mcap=>=.50 & age_h=<1h**: n= 53 win  75.5% avg   +4.75% med   +3.98%; halves median (3.28, 5.27); ROBUST; all rows n=115 med -4.31%
- **HOLD15 lane B | vol5m_share_1h=.10-.20 & age_h=<1h**: n= 36 win  69.4% avg   +0.87% med   +3.86%; halves median (2.54, 5.71); ROBUST; all rows n=123 med -100.84%
- **HOLD15 lane A | liq_mcap=>=.50 & age_h=<1h**: n= 45 win  77.8% avg   +9.92% med   +3.74%; halves median (3.17, 4.91); ROBUST; all rows n=87 med -3.00%
- **HOLD15 lane B | age_h=<1h & dex=pumpswap**: n= 96 win  62.5% avg   +4.23% med   +3.73%; halves median (2.67, 4.45); ROBUST; all rows n=243 med -91.49%
- **HOLD15 lane B | age_h=<1h & source=gt_trend**: n= 76 win  65.8% avg   +3.59% med   +3.73%; halves median (3.17, 4.45); ROBUST; all rows n=192 med -99.07%
- **HOLD15 lane B | age_h=<1h**: n= 97 win  61.9% avg   +3.12% med   +3.71%; halves median (2.67, 3.98); ROBUST; all rows n=251 med -85.82%
- **HOLD15 lane B | age_h=<1h & repeat_veto=no_tag**: n= 97 win  61.9% avg   +3.12% med   +3.71%; halves median (2.67, 3.98); ROBUST; all rows n=251 med -85.82%
- **HOLD15 lane B | age_h=<1h & filter_pass=F_block**: n= 80 win  63.8% avg   +1.85% med   +3.59%; halves median (2.67, 4.45); ROBUST; all rows n=190 med -92.39%
- **HOLD15 lane B | liq_mcap=>=.50 & vol5m_share_1h=.10-.20**: n= 41 win  68.3% avg   +0.43% med   +2.63%; halves median (2.54, 3.74); ROBUST; all rows n=106 med -99.49%
- **HOLD15 lane B | vol1h_liq=>=20 & age_h=<1h**: n= 35 win  62.9% avg   +4.96% med   +2.46%; halves median (2.46, 2.24); ROBUST; all rows n=82 med -101.33%
- **HOLD15 lane B | hour_et=12-18**: n= 61 win  60.7% avg   +3.59% med   +1.94%; halves median (2.14, 0.51); ROBUST; all rows n=130 med -2.28%
- **HOLD15 lane B | mcap=<50k & liq_mcap=>=.50**: n= 39 win  64.1% avg   +9.57% med   +1.32%; halves median (1.85, 0.37); ROBUST; all rows n=85 med +1.32%
- **HOLD15 lane B | mcap=<50k & dex=pumpswap**: n= 41 win  63.4% avg  +18.44% med   +1.32%; halves median (4.75, 0.23); ROBUST; all rows n=91 med +0.62%
- **HOLD15 lane B | mcap=<50k & source=gt_trend**: n= 41 win  63.4% avg  +18.16% med   +1.32%; halves median (4.75, 0.23); ROBUST; all rows n=89 med +0.62%
- **HOLD15 lane B | mcap=<50k**: n= 42 win  61.9% avg  +15.55% med   +0.97%; halves median (1.85, 0.23); ROBUST; all rows n=94 med +0.37%
- **HOLD15 lane B | mcap=<50k & repeat_veto=no_tag**: n= 42 win  61.9% avg  +15.55% med   +0.97%; halves median (1.85, 0.23); ROBUST; all rows n=94 med +0.37%
- **HOLD15 lane B | liq_mcap=>=.50 & p1h_pct=0-25**: n= 40 win  70.0% avg   +0.73% med   +0.65%; halves median (1.74, 0.19); ROBUST; all rows n=116 med -1.94%
- **HOLD15 lane B | mcap=<50k & filter_pass=F_block**: n= 41 win  61.0% avg   +6.27% med   +0.62%; halves median (1.83, 0.23); ROBUST; all rows n=88 med +0.56%
- **HOLD15 lane A | mcap=<50k**: n= 30 win  63.3% avg  +16.01% med   +0.56%; halves median (1.85, 0.23); ROBUST; all rows n=56 med +1.57%
- **HOLD15 lane A | mcap=<50k & dex=pumpswap**: n= 30 win  63.3% avg  +16.01% med   +0.56%; halves median (1.85, 0.23); ROBUST; all rows n=56 med +1.57%
- **HOLD15 lane A | mcap=<50k & filter_pass=F_block**: n= 30 win  63.3% avg  +16.01% med   +0.56%; halves median (1.85, 0.23); ROBUST; all rows n=55 med +1.82%
- **HOLD15 lane A | mcap=<50k & repeat_veto=no_tag**: n= 30 win  63.3% avg  +16.01% med   +0.56%; halves median (1.85, 0.23); ROBUST; all rows n=56 med +1.57%
- **HOLD15 lane B | p1h_pct=0-25 & clone=clone**: n= 37 win  67.6% avg   +1.42% med   +0.51%; halves median (1.17, 0.48); ROBUST; all rows n=98 med -0.38%
- **HOLD15 lane B | liq=30-60k & liq_mcap=>=.50**: n= 31 win  58.1% avg   +7.47% med   +0.23%; halves median (8.34, 0.19); ROBUST; all rows n=71 med +0.62%
- **HOLD15 lane B | liq=30-60k & dex=pumpswap**: n= 32 win  56.2% avg   +9.55% med   +0.19%; halves median (3.78, 0.19); ROBUST; all rows n=76 med +0.56%
- **HOLD15 lane B | liq=30-60k & filter_pass=F_block**: n= 32 win  56.2% avg   +7.21% med   +0.19%; halves median (3.78, 0.19); ROBUST; all rows n=76 med +0.56%
- **HOLD15 lane B | liq=30-60k**: n= 33 win  54.5% avg   +6.14% med   +0.15%; halves median (3.78, 0.15); ROBUST; all rows n=79 med +0.23%
- **HOLD15 lane B | liq=30-60k & source=gt_trend**: n= 33 win  54.5% avg   +6.14% med   +0.15%; halves median (3.78, 0.15); ROBUST; all rows n=79 med +0.23%
- **HOLD15 lane B | liq=30-60k & repeat_veto=no_tag**: n= 33 win  54.5% avg   +6.14% med   +0.15%; halves median (3.78, 0.15); ROBUST; all rows n=79 med +0.23%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & source=gt_trend**: n= 34 win  55.9% avg   +9.37% med   +2.97%; halves median (-0.8, 7.5); not robust (one half <= 0); all rows n=87 med -3.45%
- **HOLD15 lane A | vol5m_share_1h=.20-.35**: n= 39 win  53.8% avg  +10.87% med   +2.88%; halves median (-0.8, 5.29); not robust (one half <= 0); all rows n=102 med -3.54%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & repeat_veto=no_tag**: n= 39 win  53.8% avg  +10.87% med   +2.88%; halves median (-0.8, 5.29); not robust (one half <= 0); all rows n=102 med -3.54%
- **HOLD15 lane B | mcap=<50k & clone=clone**: n= 33 win  54.5% avg   +4.47% med   +0.15%; halves median (-0.53, 0.15); not robust (one half <= 0); all rows n=78 med +0.19%

## 4. Best candidates (clean n>=30, ranked by median; single features and pairs)

By median (beware: a near-zero median with a very negative average = many flat trades plus a rug tail):
- TP30_S15_T30 lane B | mcap=<50k: n= 36 win  66.7% avg   -7.55% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq=30-60k: n= 30 win  70.0% avg   -4.27% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50: n= 49 win  65.3% avg  -19.44% med  +27.00%; halves median (27.0, -103.0)
- TP30_S15_T30 lane B | vol1h_liq=2-5: n= 30 win  56.7% avg   -6.41% med  +27.00%; halves median (-20.48, 27.0)
- TP30_S15_T30 lane B | vol5m_share_1h=.20-.35: n= 35 win  60.0% avg   -8.94% med  +27.00%; halves median (27.0, -1.43)
- TP30_S15_T30 lane B | p1h_pct=>=200: n= 56 win  51.8% avg  -13.73% med  +27.00%; halves median (-21.62, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & age_h=<1h: n= 33 win  66.7% avg   -8.99% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & dex=pumpswap: n= 34 win  70.6% avg   -4.15% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & source=gt_trend: n= 33 win  69.7% avg   -5.36% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & filter_pass=F_block: n= 33 win  66.7% avg   -9.03% med  +27.00%; halves median (27.0, 27.0)

By average (what the bankroll actually earns):
- HOLD15 lane B | mcap=<50k & dex=pumpswap: n= 41 win  63.4% avg  +18.44% med   +1.32%; halves median (4.75, 0.23)
- HOLD15 lane B | mcap=<50k & source=gt_trend: n= 41 win  63.4% avg  +18.16% med   +1.32%; halves median (4.75, 0.23)
- HOLD15 lane A | mcap=<50k: n= 30 win  63.3% avg  +16.01% med   +0.56%; halves median (1.85, 0.23)
- HOLD15 lane A | mcap=<50k & dex=pumpswap: n= 30 win  63.3% avg  +16.01% med   +0.56%; halves median (1.85, 0.23)
- HOLD15 lane A | mcap=<50k & filter_pass=F_block: n= 30 win  63.3% avg  +16.01% med   +0.56%; halves median (1.85, 0.23)
- HOLD15 lane A | mcap=<50k & repeat_veto=no_tag: n= 30 win  63.3% avg  +16.01% med   +0.56%; halves median (1.85, 0.23)
- HOLD15 lane B | mcap=<50k: n= 42 win  61.9% avg  +15.55% med   +0.97%; halves median (1.85, 0.23)
- HOLD15 lane B | mcap=<50k & repeat_veto=no_tag: n= 42 win  61.9% avg  +15.55% med   +0.97%; halves median (1.85, 0.23)
- HOLD15 lane B | vol5m=<25k: n= 30 win  50.0% avg  +15.21% med   -0.03%; halves median (-1.86, 5.49)
- HOLD15 lane B | vol5m=<25k & dex=pumpswap: n= 30 win  50.0% avg  +15.21% med   -0.03%; halves median (-1.86, 5.49)

## 5. Single-feature buckets for the lane A ladder (clean, n>=10)

- mcap: >=5M: n=69 med -3.1% avg -4.3%; 1-5M: n=41 med -6.2% avg -12.7%; 250k-1M: n=54 med -25.2% avg -27.8%; <50k: n=53 med -25.5% avg -34.0%; 50-100k: n=149 med -30.7% avg -41.9%; 100-250k: n=76 med -33.5% avg -41.1%
- liq: >=150k: n=121 med -3.1% avg -10.3%; 60-150k: n=144 med -7.1% avg -34.6%; 30-60k: n=66 med -27.9% avg -36.6%; 20-30k: n=48 med -38.2% avg -37.3%; <20k: n=63 med -52.7% avg -48.5%
- liq_mcap: >=.50: n=157 med -2.2% avg -36.6%; <.05: n=32 med -3.7% avg -5.8%; .05-.10: n=42 med -6.2% avg -14.6%; .10-.20: n=92 med -25.0% avg -28.8%; .20-.50: n=119 med -31.4% avg -36.0%
- vol5m: >=250k: n=113 med -0.8% avg -32.1%; 25-50k: n=172 med -9.4% avg -21.6%; 50-100k: n=89 med -15.6% avg -26.1%; 100-250k: n=68 med -47.0% avg -56.4%
- vol1h_liq: <2: n=104 med -3.3% avg -6.5%; >=20: n=127 med -15.2% avg -41.5%; 2-5: n=56 med -29.8% avg -31.7%; 10-20: n=82 med -30.1% avg -39.2%; 5-10: n=73 med -30.6% avg -35.0%
- vol5m_share_1h: <.10: n=120 med -4.3% avg -27.3%; .10-.20: n=138 med -9.8% avg -33.3%; .20-.35: n=77 med -16.2% avg -32.9%; >=.35: n=107 med -26.5% avg -28.8%
- p1h_pct: 0-25: n=143 med -3.0% avg -21.0%; <0: n=70 med -4.3% avg -12.6%; 50-100: n=84 med -27.5% avg -36.4%; 25-50: n=54 med -30.0% avg -40.4%; 100-200: n=91 med -36.5% avg -47.9%
- age_h: >=7d: n=98 med -3.3% avg -4.6%; 2-6h: n=40 med -6.1% avg -31.7%; 1-7d: n=12 med -14.2% avg -21.2%; 6-24h: n=33 med -22.8% avg -28.0%; 1-2h: n=72 med -26.2% avg -38.5%; <1h: n=187 med -37.7% avg -41.8%
- hour_et: 06-12: n=111 med -8.4% avg -20.5%; 00-06: n=84 med -14.6% avg -37.9%; 12-18: n=121 med -15.0% avg -30.2%; 18-24: n=126 med -26.1% avg -34.7%
- dex: meteora: n=16 med -3.0% avg -3.8%; raydium-clmm: n=32 med -3.2% avg -3.4%; raydium: n=18 med -6.1% avg -6.6%; pumpswap: n=370 med -26.3% avg -35.1%
- source: gt_vol24: n=48 med -3.0% avg -26.5%; gt_trend: n=324 med -8.0% avg -30.7%; ds_profiles: n=59 med -37.7% avg -30.5%
- clone: not_clone: n=204 med -8.8% avg -25.1%; clone: n=238 med -16.4% avg -35.2%
- filter_pass: F_pass: n=158 med -6.9% avg -18.1%; F_block: n=284 med -25.5% avg -37.4%
- repeat_veto: repeat: n=91 med -8.7% avg -25.1%; no_tag: n=351 med -14.2% avg -31.9%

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
