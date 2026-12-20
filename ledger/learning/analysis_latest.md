# Learning-book analysis (2026-12-19 20:54 EST)

Paper only. All nets are after the 3% fee and 2% stop slippage. Judge on CLEAN rows (no >10 min scanner gap while open). Flag rule: clean n>=30, median>0 AND average>0. ROBUST = both chronological halves also median>0. Bucket edges were chosen before looking; with ~100 buckets tested, expect a few false positives, so a flag is a candidate for a separate paper variant, never a live change.

Data: 2586 closed scanner rows (878 clean, 34 artifacts excluded), 6775 exit-policy results (1699 clean), 200 closed learning trades (52 clean), 949 scanner runs.

## 1. Exit policies (clean)

| policy | lane | clean: n / win% / avg / median | stress med (-2%) | all rows: n / median | rugs |
|---|---|---|---|---|---|
| BE15_TR25 | A | n= 70 win   4.3% avg  -60.14% med  -59.58% | -61.58 | 477 / -80.31% | 170 |
| BE15_TR25 | B | n= 85 win   5.9% avg  -61.27% med  -54.53% | -56.53 | 354 / -101.60% | 140 |
| HALF20_RUN | A | n= 76 win   6.6% avg  -54.41% med  -46.10% | -48.1 | 472 / -53.45% | 176 |
| HALF20_RUN | B | n= 93 win   5.4% avg  -55.90% med  -47.37% | -49.37 | 355 / -100.50% | 148 |
| HOLD15 | A | n=157 win  52.9% avg   -7.52% med   +0.36% | -1.64 | 495 / -8.77% | 129 |
| HOLD15 | B | n=141 win  63.8% avg   +0.43% med   +2.63% | 0.63 | 366 / -71.01% | 101 |
| HOLD60 | A | n= 17 win   0.0% avg -103.00% med -103.00% | -105.0 | 444 / -96.37% | 170 |
| HOLD60 | B | n= 16 win   0.0% avg -103.00% med -103.00% | -105.0 | 302 / -101.94% | 133 |
| LADDER_A | A | n=151 win  35.8% avg  -26.38% med   -3.21% | -5.21 | 507 / -45.15% | 153 |
| LADDER_A | B | n=138 win  33.3% avg  -37.13% med  -29.71% | -31.71 | 388 / -82.56% | 130 |
| LADDER_A(scanner) | A | n=410 win  23.2% avg  -28.58% med   -9.37% | -11.37 | 927 / -30.73% | 320 |
| LADDER_B(scanner) | B | n=250 win  13.6% avg  -60.06% med  -87.19% | -89.19 | 710 / -103.00% | 404 |
| LADDER_R(scanner) | R | n=218 win   2.3% avg  -74.84% med  -91.14% | -93.14 | 939 / -73.00% | 286 |
| QT20_S12 | A | n=123 win  43.1% avg  -25.87% med  -20.08% | -22.08 | 491 / -30.23% | 155 |
| QT20_S12 | B | n=172 win  48.8% avg  -22.03% med  -17.12% | -19.12 | 385 / -68.91% | 122 |
| TP30_S15_T30 | A | n=111 win  40.5% avg  -26.94% med  -22.84% | -24.84 | 488 / -33.69% | 153 |
| TP30_S15_T30 | B | n=152 win  44.7% avg  -23.52% med  -21.20% | -23.2 | 373 / -86.49% | 119 |
| TP50_S25 | A | n= 86 win  31.4% avg  -35.23% med  -46.10% | -48.1 | 487 / -69.22% | 168 |
| TP50_S25 | B | n=111 win  35.1% avg  -31.70% med  -42.35% | -44.35 | 367 / -101.13% | 137 |

## 2. Learning-book strategies (clean closed)

- A-FULLPASS: n= 11 win  36.4% avg   -9.74% med   -3.21%
- A-FULLPASS-F: n=  5 win  20.0% avg   -1.49% med   -3.21%
- A-FULLPASS-V4: n=  1 win 100.0% avg  +27.00% med  +27.00%
- A-NEARMISS: n= 14 win  14.3% avg  -27.45% med  -26.79%
- A-NEARMISS-F: n=  6 win   0.0% avg  -46.79% med  -53.05%
- A-NEARMISS-V4: n=  8 win  37.5% avg  -11.61% med  -25.99%
- B-SHADOW: n=  7 win   0.0% avg  -56.55% med  -49.88%

## 3. Flagged bucket + policy combos (clean n>=30, median>0 and avg>0)

- **QT20_S12 lane B | liq=30-60k**: n= 31 win  83.9% avg   +0.79% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=71 med +17.00%
- **QT20_S12 lane B | liq=30-60k & dex=pumpswap**: n= 30 win  86.7% avg   +4.25% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=70 med +17.00%
- **QT20_S12 lane B | liq=30-60k & source=gt_trend**: n= 31 win  83.9% avg   +0.79% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=71 med +17.00%
- **QT20_S12 lane B | liq=30-60k & filter_pass=F_block**: n= 30 win  86.7% avg   +1.55% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=69 med +17.00%
- **QT20_S12 lane B | liq=30-60k & repeat_veto=no_tag**: n= 31 win  83.9% avg   +0.79% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=71 med +17.00%
- **QT20_S12 lane B | vol5m=<25k & age_h=<1h**: n= 34 win  61.8% avg   +1.58% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=55 med -19.54%
- **HOLD15 lane B | source=gt_trend & clone=not_clone**: n= 33 win  69.7% avg   +9.54% med  +12.94%; halves median (25.46, 7.61); ROBUST; all rows n=85 med -78.03%
- **HOLD15 lane B | clone=not_clone**: n= 51 win  62.7% avg   +7.54% med   +7.50%; halves median (5.47, 7.55); ROBUST; all rows n=138 med -71.59%
- **HOLD15 lane B | dex=pumpswap & clone=not_clone**: n= 51 win  62.7% avg   +7.54% med   +7.50%; halves median (5.47, 7.55); ROBUST; all rows n=133 med -78.03%
- **HOLD15 lane B | clone=not_clone & repeat_veto=no_tag**: n= 51 win  62.7% avg   +7.54% med   +7.50%; halves median (5.47, 7.55); ROBUST; all rows n=138 med -71.59%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & dex=pumpswap**: n= 30 win  66.7% avg   +9.70% med   +5.96%; halves median (2.88, 11.26); ROBUST; all rows n=66 med -6.09%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & filter_pass=F_block**: n= 31 win  64.5% avg  +10.40% med   +4.43%; halves median (2.88, 9.44); ROBUST; all rows n=51 med -0.80%
- **HOLD15 lane B | vol5m_share_1h=.20-.35**: n= 30 win  63.3% avg   +8.90% med   +4.07%; halves median (3.71, 7.5); ROBUST; all rows n=52 med -6.90%
- **HOLD15 lane B | vol5m_share_1h=.20-.35 & dex=pumpswap**: n= 30 win  63.3% avg   +8.90% med   +4.07%; halves median (3.71, 7.5); ROBUST; all rows n=52 med -6.90%
- **HOLD15 lane B | vol5m_share_1h=.20-.35 & repeat_veto=no_tag**: n= 30 win  63.3% avg   +8.90% med   +4.07%; halves median (3.71, 7.5); ROBUST; all rows n=52 med -6.90%
- **HOLD15 lane B | vol5m_share_1h=.10-.20 & age_h=<1h**: n= 33 win  72.7% avg   +6.37% med   +3.98%; halves median (2.54, 5.27); ROBUST; all rows n=113 med -100.00%
- **HOLD15 lane B | liq_mcap=>=.50 & age_h=<1h**: n= 52 win  75.0% avg   +4.67% med   +3.86%; halves median (3.28, 5.09); ROBUST; all rows n=111 med -3.32%
- **HOLD15 lane A | liq_mcap=>=.50 & age_h=<1h**: n= 44 win  77.3% avg   +9.94% med   +3.73%; halves median (3.17, 4.45); ROBUST; all rows n=83 med -2.22%
- **HOLD15 lane B | age_h=<1h & dex=pumpswap**: n= 90 win  63.3% avg   +4.99% med   +3.73%; halves median (2.88, 3.98); ROBUST; all rows n=221 med -77.77%
- **HOLD15 lane B | age_h=<1h & source=gt_trend**: n= 72 win  66.7% avg   +3.34% med   +3.73%; halves median (3.59, 3.86); ROBUST; all rows n=172 med -80.63%
- **HOLD15 lane B | age_h=<1h**: n= 91 win  62.6% avg   +3.81% med   +3.71%; halves median (2.88, 3.86); ROBUST; all rows n=225 med -72.14%
- **HOLD15 lane B | age_h=<1h & repeat_veto=no_tag**: n= 91 win  62.6% avg   +3.81% med   +3.71%; halves median (2.88, 3.86); ROBUST; all rows n=225 med -72.14%
- **HOLD15 lane B | age_h=<1h & filter_pass=F_block**: n= 75 win  64.0% avg   +2.07% med   +3.47%; halves median (2.88, 3.61); ROBUST; all rows n=171 med -70.98%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & source=gt_trend**: n= 32 win  56.2% avg   +5.06% med   +2.97%; halves median (1.04, 5.29); ROBUST; all rows n=77 med -3.32%
- **HOLD15 lane B | liq_mcap=>=.50 & source=gt_trend**: n= 84 win  72.6% avg   +0.61% med   +2.97%; halves median (2.84, 3.08); ROBUST; all rows n=183 med -2.07%
- **HOLD15 lane A | vol5m_share_1h=.20-.35**: n= 37 win  54.1% avg   +7.22% med   +2.88%; halves median (1.04, 3.07); ROBUST; all rows n=89 med -3.39%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & repeat_veto=no_tag**: n= 37 win  54.1% avg   +7.22% med   +2.88%; halves median (1.04, 3.07); ROBUST; all rows n=89 med -3.39%
- **HOLD15 lane B | liq_mcap=>=.50 & dex=pumpswap**: n= 92 win  75.0% avg   +1.98% med   +2.84%; halves median (2.84, 2.85); ROBUST; all rows n=213 med -3.00%
- **HOLD15 lane B | dex=pumpswap & source=gt_trend**: n=108 win  66.7% avg   +0.50% med   +2.84%; halves median (3.17, 2.24); ROBUST; all rows n=266 med -45.83%
- **HOLD15 lane B | liq_mcap=>=.50**: n= 93 win  74.2% avg   +0.85% med   +2.81%; halves median (2.84, 2.63); ROBUST; all rows n=215 med -3.30%
- **HOLD15 lane B | liq_mcap=>=.50 & filter_pass=F_block**: n= 93 win  74.2% avg   +0.85% med   +2.81%; halves median (2.84, 2.63); ROBUST; all rows n=215 med -3.30%
- **HOLD15 lane B | liq_mcap=>=.50 & repeat_veto=no_tag**: n= 93 win  74.2% avg   +0.85% med   +2.81%; halves median (2.84, 2.63); ROBUST; all rows n=215 med -3.30%
- **HOLD15 lane B | liq_mcap=>=.50 & vol5m_share_1h=.10-.20**: n= 38 win  71.1% avg   +3.09% med   +2.72%; halves median (2.63, 3.74); ROBUST; all rows n=96 med -101.24%
- **HOLD15 lane B | vol5m_share_1h=.10-.20 & source=gt_trend**: n= 38 win  68.4% avg   +1.18% med   +2.72%; halves median (2.46, 3.98); ROBUST; all rows n=113 med -100.98%
- **HOLD15 lane A | liq_mcap=>=.50 & source=gt_trend**: n= 77 win  72.7% avg   +1.04% med   +2.67%; halves median (2.65, 3.07); ROBUST; all rows n=176 med -2.99%
- **HOLD15 lane B | dex=pumpswap & filter_pass=F_block**: n=117 win  67.5% avg   +0.08% med   +2.67%; halves median (2.63, 2.67); ROBUST; all rows n=288 med -69.59%
- **HOLD15 lane B | dex=pumpswap**: n=140 win  64.3% avg   +1.17% med   +2.65%; halves median (2.63, 2.65); ROBUST; all rows n=360 med -72.87%
- **HOLD15 lane B | dex=pumpswap & repeat_veto=no_tag**: n=140 win  64.3% avg   +1.17% med   +2.65%; halves median (2.63, 2.65); ROBUST; all rows n=360 med -72.87%
- **HOLD15 lane A | liq_mcap=>=.50 & dex=pumpswap**: n= 87 win  74.7% avg   +0.11% med   +2.63%; halves median (2.46, 2.85); ROBUST; all rows n=217 med -101.56%
- **HOLD15 lane A | liq_mcap=>=.50 & clone=clone**: n= 64 win  76.6% avg   +1.83% med   +2.63%; halves median (2.74, 2.23); ROBUST; all rows n=161 med -100.99%
- **HOLD15 lane B | vol5m_share_1h=.10-.20**: n= 45 win  66.7% avg   +2.49% med   +2.63%; halves median (2.44, 3.74); ROBUST; all rows n=149 med -100.00%
- **HOLD15 lane B | hour_et=12-18**: n= 51 win  66.7% avg   +7.84% med   +2.63%; halves median (2.01, 3.42); ROBUST; all rows n=105 med +0.27%
- **HOLD15 lane B | repeat_veto=no_tag**: n=141 win  63.8% avg   +0.43% med   +2.63%; halves median (2.63, 2.63); ROBUST; all rows n=366 med -71.01%
- **HOLD15 lane B | vol5m_share_1h=.10-.20 & dex=pumpswap**: n= 45 win  66.7% avg   +2.49% med   +2.63%; halves median (2.44, 3.74); ROBUST; all rows n=147 med -100.84%
- **HOLD15 lane B | vol5m_share_1h=.10-.20 & repeat_veto=no_tag**: n= 45 win  66.7% avg   +2.49% med   +2.63%; halves median (2.44, 3.74); ROBUST; all rows n=149 med -100.00%
- **HOLD15 lane A | liq_mcap=>=.50**: n= 90 win  72.2% avg   +0.01% med   +2.54%; halves median (2.63, 1.85); ROBUST; all rows n=230 med -100.84%
- **HOLD15 lane A | liq_mcap=>=.50 & filter_pass=F_block**: n= 90 win  72.2% avg   +0.01% med   +2.54%; halves median (2.63, 1.85); ROBUST; all rows n=230 med -100.84%
- **HOLD15 lane A | liq_mcap=>=.50 & repeat_veto=no_tag**: n= 90 win  72.2% avg   +0.01% med   +2.54%; halves median (2.63, 1.85); ROBUST; all rows n=230 med -100.84%
- **HOLD15 lane B | vol5m_share_1h=.10-.20 & clone=clone**: n= 32 win  62.5% avg   +0.77% med   +2.54%; halves median (2.54, 2.7); ROBUST; all rows n=96 med -99.78%
- **HOLD15 lane B | vol5m_share_1h=.10-.20 & filter_pass=F_block**: n= 42 win  66.7% avg   +1.54% med   +2.54%; halves median (2.46, 3.08); ROBUST; all rows n=124 med -99.78%
- **HOLD15 lane B | vol1h_liq=>=20 & age_h=<1h**: n= 32 win  62.5% avg   +3.28% med   +2.16%; halves median (2.67, 1.83); ROBUST; all rows n=72 med -66.92%
- **HOLD15 lane B | mcap=<50k & liq_mcap=>=.50**: n= 32 win  68.8% avg  +11.79% med   +1.83%; halves median (8.0, 1.22); ROBUST; all rows n=65 med +1.82%
- **HOLD15 lane B | mcap=<50k & dex=pumpswap**: n= 34 win  67.6% avg  +22.36% med   +1.83%; halves median (8.34, 0.62); ROBUST; all rows n=71 med +1.32%
- **HOLD15 lane B | mcap=<50k & source=gt_trend**: n= 34 win  67.6% avg  +22.02% med   +1.83%; halves median (8.34, 0.62); ROBUST; all rows n=68 med +1.57%
- **HOLD15 lane B | mcap=<50k**: n= 35 win  65.7% avg  +18.78% med   +1.82%; halves median (8.34, 0.56); ROBUST; all rows n=73 med +0.62%
- **HOLD15 lane B | mcap=<50k & repeat_veto=no_tag**: n= 35 win  65.7% avg  +18.78% med   +1.82%; halves median (8.34, 0.56); ROBUST; all rows n=73 med +0.62%
- **HOLD15 lane B | liq_mcap=>=.50 & p1h_pct=0-25**: n= 31 win  80.6% avg   +7.73% med   +1.66%; halves median (2.42, 0.56); ROBUST; all rows n=90 med -1.71%
- **HOLD15 lane B | mcap=<50k & filter_pass=F_block**: n= 34 win  64.7% avg   +7.69% med   +1.57%; halves median (7.65, 0.62); ROBUST; all rows n=68 med +0.97%
- **LADDER_A lane B | liq_mcap=>=.50 & p1h_pct=0-25**: n= 30 win  80.0% avg   +0.04% med   +1.49%; halves median (2.42, 0.51); ROBUST; all rows n=90 med -45.78%
- **HOLD15 lane A | liq_mcap=>=.50 & p1h_pct=0-25**: n= 35 win  77.1% avg   +4.16% med   +1.32%; halves median (2.28, 0.56); ROBUST; all rows n=115 med -100.99%
- **HOLD15 lane B | p1h_pct=0-25 & filter_pass=F_block**: n= 34 win  73.5% avg   +1.30% med   +1.00%; halves median (2.28, 0.51); ROBUST; all rows n=95 med -2.03%
- **HOLD15 lane B | age_h=<1h & clone=not_clone**: n= 33 win  66.7% avg  +15.50% med  +12.94%; halves median (-1.17, 12.94); not robust (one half <= 0); all rows n=92 med -61.34%
- **HOLD15 lane B | p1h_pct=50-100**: n= 32 win  59.4% avg   +9.71% med   +4.98%; halves median (-1.56, 8.41); not robust (one half <= 0); all rows n=68 med -32.95%
- **HOLD15 lane B | p1h_pct=50-100 & dex=pumpswap**: n= 32 win  59.4% avg   +9.71% med   +4.98%; halves median (-1.56, 8.41); not robust (one half <= 0); all rows n=67 med -30.57%
- **HOLD15 lane B | p1h_pct=50-100 & repeat_veto=no_tag**: n= 32 win  59.4% avg   +9.71% med   +4.98%; halves median (-1.56, 8.41); not robust (one half <= 0); all rows n=68 med -32.95%
- **HOLD15 lane A | p1h_pct=0-25 & source=gt_trend**: n= 44 win  59.1% avg   +1.58% med   +0.42%; halves median (-1.84, 0.49); not robust (one half <= 0); all rows n=156 med -2.85%

## 4. Best candidates (clean n>=30, ranked by median; single features and pairs)

By median (beware: a near-zero median with a very negative average = many flat trades plus a rug tail):
- TP30_S15_T30 lane B | mcap=<50k: n= 33 win  66.7% avg   -9.03% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50: n= 43 win  67.4% avg  -16.85% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | vol5m_share_1h=.20-.35: n= 32 win  59.4% avg  -10.29% med  +27.00%; halves median (27.0, -1.43)
- TP30_S15_T30 lane B | mcap=<50k & age_h=<1h: n= 30 win  66.7% avg  -10.76% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & dex=pumpswap: n= 32 win  68.8% avg   -6.09% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & source=gt_trend: n= 30 win  70.0% avg   -6.77% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & filter_pass=F_block: n= 31 win  64.5% avg  -11.36% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & repeat_veto=no_tag: n= 33 win  66.7% avg   -9.03% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & age_h=<1h: n= 34 win  70.6% avg  -12.42% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & dex=pumpswap: n= 42 win  69.0% avg  -14.80% med  +27.00%; halves median (27.0, 27.0)

By average (what the bankroll actually earns):
- HOLD15 lane B | mcap=<50k & dex=pumpswap: n= 34 win  67.6% avg  +22.36% med   +1.83%; halves median (8.34, 0.62)
- HOLD15 lane B | mcap=<50k & source=gt_trend: n= 34 win  67.6% avg  +22.02% med   +1.83%; halves median (8.34, 0.62)
- HOLD15 lane B | mcap=<50k: n= 35 win  65.7% avg  +18.78% med   +1.82%; halves median (8.34, 0.56)
- HOLD15 lane B | mcap=<50k & repeat_veto=no_tag: n= 35 win  65.7% avg  +18.78% med   +1.82%; halves median (8.34, 0.56)
- HOLD15 lane B | liq_mcap=.20-.50 & age_h=<1h: n= 30 win  46.7% avg  +16.24% med   -0.49%; halves median (-24.52, 8.51)
- HOLD15 lane B | age_h=<1h & clone=not_clone: n= 33 win  66.7% avg  +15.50% med  +12.94%; halves median (-1.17, 12.94)
- HOLD15 lane B | mcap=<50k & liq_mcap=>=.50: n= 32 win  68.8% avg  +11.79% med   +1.83%; halves median (8.0, 1.22)
- HOLD15 lane B | liq_mcap=.20-.50: n= 38 win  44.7% avg  +10.53% med   -1.89%; halves median (-3.0, -0.78)
- HOLD15 lane B | liq_mcap=.20-.50 & dex=pumpswap: n= 38 win  44.7% avg  +10.53% med   -1.89%; halves median (-3.0, -0.78)
- HOLD15 lane B | liq_mcap=.20-.50 & repeat_veto=no_tag: n= 38 win  44.7% avg  +10.53% med   -1.89%; halves median (-3.0, -0.78)

## 5. Single-feature buckets for the lane A ladder (clean, n>=10)

- mcap: >=5M: n=68 med -3.2% avg -4.3%; 1-5M: n=39 med -6.2% avg -13.1%; 250k-1M: n=53 med -25.2% avg -28.1%; 50-100k: n=135 med -28.1% avg -38.5%; 100-250k: n=67 med -29.9% avg -38.0%; <50k: n=48 med -31.0% avg -35.2%
- liq: >=150k: n=116 med -3.1% avg -8.9%; 60-150k: n=137 med -5.6% avg -32.6%; 30-60k: n=57 med -31.3% avg -40.4%; 20-30k: n=45 med -34.1% avg -36.8%; <20k: n=55 med -46.0% avg -41.1%
- liq_mcap: >=.50: n=142 med -2.0% avg -35.4%; <.05: n=32 med -3.7% avg -5.8%; .05-.10: n=39 med -6.9% avg -15.4%; .10-.20: n=85 med -21.4% avg -25.9%; .20-.50: n=112 med -30.5% avg -33.0%
- vol5m: >=250k: n=110 med -0.9% avg -32.1%; 25-50k: n=157 med -9.6% avg -20.2%; 50-100k: n=84 med -9.8% avg -23.4%; 100-250k: n=59 med -46.0% avg -51.7%
- vol1h_liq: <2: n=102 med -3.3% avg -6.6%; >=20: n=118 med -6.4% avg -39.7%; 10-20: n=75 med -28.1% avg -35.5%; 2-5: n=55 med -29.7% avg -31.5%; 5-10: n=60 med -30.9% avg -32.7%
- vol5m_share_1h: <.10: n=106 med -4.3% avg -26.4%; .10-.20: n=130 med -6.7% avg -30.8%; .20-.35: n=73 med -16.0% avg -31.2%; >=.35: n=101 med -25.7% avg -26.1%
- p1h_pct: 0-25: n=131 med -2.9% avg -19.3%; <0: n=67 med -4.3% avg -12.5%; 50-100: n=78 med -26.8% avg -32.7%; 25-50: n=49 med -29.6% avg -38.9%; 100-200: n=85 med -34.1% avg -45.9%
- age_h: >=7d: n=96 med -3.3% avg -4.6%; 2-6h: n=34 med -11.5% avg -32.6%; 1-7d: n=12 med -14.2% avg -21.2%; 6-24h: n=27 med -22.8% avg -24.8%; 1-2h: n=66 med -25.7% avg -37.8%; <1h: n=175 med -34.2% avg -38.6%
- hour_et: 00-06: n=75 med -7.3% avg -32.9%; 06-12: n=110 med -8.5% avg -20.7%; 12-18: n=107 med -14.0% avg -28.3%; 18-24: n=118 med -26.1% avg -33.5%
- dex: meteora: n=16 med -3.0% avg -3.8%; raydium-clmm: n=31 med -3.2% avg -3.3%; raydium: n=17 med -6.5% avg -6.9%; pumpswap: n=340 med -25.7% avg -33.1%
- source: gt_vol24: n=47 med -3.1% avg -27.0%; gt_trend: n=295 med -7.1% avg -28.3%; ds_profiles: n=58 med -37.0% avg -30.0%
- clone: not_clone: n=195 med -7.1% avg -22.6%; clone: n=215 med -16.3% avg -34.0%
- filter_pass: F_pass: n=155 med -6.8% avg -17.5%; F_block: n=255 med -20.8% avg -35.3%
- repeat_veto: repeat: n=91 med -8.7% avg -25.1%; no_tag: n=319 med -9.6% avg -29.6%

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
