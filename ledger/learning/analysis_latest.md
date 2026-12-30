# Learning-book analysis (2026-12-29 21:54 EST)

Paper only. All nets are after the 3% fee and 2% stop slippage. Judge on CLEAN rows (no >10 min scanner gap while open). Flag rule: clean n>=30, median>0 AND average>0. ROBUST = both chronological halves also median>0. Bucket edges were chosen before looking; with ~100 buckets tested, expect a few false positives, so a flag is a candidate for a separate paper variant, never a live change.

Data: 3407 closed scanner rows (1050 clean, 63 artifacts excluded), 9674 exit-policy results (2348 clean), 224 closed learning trades (59 clean), 1144 scanner runs.

## 1. Exit policies (clean)

| policy | lane | clean: n / win% / avg / median | stress med (-2%) | all rows: n / median | rugs |
|---|---|---|---|---|---|
| BE15_TR25 | A | n=100 win   3.0% avg  -62.21% med  -58.69% | -60.69 | 687 / -88.32% | 230 |
| BE15_TR25 | B | n=117 win   4.3% avg  -61.74% med  -54.53% | -56.53 | 501 / -101.31% | 185 |
| HALF20_RUN | A | n=112 win   5.4% avg  -55.24% med  -45.36% | -47.36 | 688 / -58.69% | 239 |
| HALF20_RUN | B | n=128 win   3.9% avg  -55.26% med  -44.65% | -46.65 | 509 / -99.80% | 196 |
| HOLD15 | A | n=215 win  49.8% avg   -8.04% med   -0.18% | -2.18 | 696 / -20.63% | 178 |
| HOLD15 | B | n=190 win  58.9% avg   -4.48% med   +1.83% | -0.17 | 511 / -78.03% | 140 |
| HOLD60 | A | n= 23 win   0.0% avg -103.00% med -103.00% | -105.0 | 635 / -99.99% | 229 |
| HOLD60 | B | n= 23 win   0.0% avg -103.00% med -103.00% | -105.0 | 431 / -101.77% | 177 |
| LADDER_A | A | n=213 win  31.9% avg  -28.32% med   -4.31% | -6.31 | 728 / -47.00% | 221 |
| LADDER_A | B | n=190 win  31.1% avg  -37.58% med  -29.34% | -31.34 | 548 / -88.93% | 187 |
| LADDER_A(scanner) | A | n=485 win  22.5% avg  -31.03% med  -13.99% | -15.99 | 1190 / -45.07% | 458 |
| LADDER_B(scanner) | B | n=289 win  11.8% avg  -62.74% med  -88.76% | -90.76 | 928 / -103.00% | 559 |
| LADDER_R(scanner) | R | n=276 win   1.8% avg  -77.85% med -101.75% | -103.75 | 1273 / -81.02% | 407 |
| QT20_S12 | A | n=178 win  39.3% avg  -27.94% med  -20.82% | -22.82 | 706 / -37.19% | 211 |
| QT20_S12 | B | n=236 win  48.3% avg  -21.50% med  -17.26% | -19.26 | 544 / -60.86% | 165 |
| TP30_S15_T30 | A | n=155 win  35.5% avg  -30.65% med  -25.16% | -27.16 | 702 / -48.80% | 211 |
| TP30_S15_T30 | B | n=203 win  41.9% avg  -24.80% med  -23.31% | -25.31 | 527 / -83.63% | 163 |
| TP50_S25 | A | n=117 win  26.5% avg  -41.02% med  -48.43% | -50.43 | 698 / -79.33% | 228 |
| TP50_S25 | B | n=148 win  31.1% avg  -35.20% med  -44.65% | -46.65 | 516 / -100.81% | 182 |

## 2. Learning-book strategies (clean closed)

- A-FULLPASS: n= 11 win  36.4% avg   -9.74% med   -3.21%
- A-FULLPASS-F: n=  5 win  20.0% avg   -1.49% med   -3.21%
- A-FULLPASS-V4: n=  4 win  25.0% avg  -13.03% med  -22.59%
- A-NEARMISS: n= 14 win  14.3% avg  -27.45% med  -26.79%
- A-NEARMISS-F: n=  6 win   0.0% avg  -46.79% med  -53.05%
- A-NEARMISS-V4: n= 12 win  41.7% avg  -14.97% med  -25.99%
- B-SHADOW: n=  7 win   0.0% avg  -56.55% med  -49.88%

## 3. Flagged bucket + policy combos (clean n>=30, median>0 and avg>0)

- **TP30_S15_T30 lane B | liq=30-60k & dex=pumpswap**: n= 30 win  76.7% avg   +1.74% med  +27.00%; halves median (27.0, 27.0); ROBUST; all rows n=105 med +27.00%
- **TP30_S15_T30 lane B | vol5m=<25k & age_h=<1h**: n= 36 win  55.6% avg   +1.21% med  +27.00%; halves median (27.0, 3.63); ROBUST; all rows n=65 med -22.75%
- **QT20_S12 lane B | mcap=<50k & liq=30-60k**: n= 31 win  90.3% avg   +5.40% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=92 med +17.00%
- **QT20_S12 lane B | liq=30-60k & liq_mcap=>=.50**: n= 37 win  89.2% avg   +4.04% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=107 med +17.00%
- **QT20_S12 lane B | liq=30-60k & age_h=<1h**: n= 33 win  90.9% avg   +6.10% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=44 med +17.00%
- **QT20_S12 lane B | liq=30-60k & dex=pumpswap**: n= 40 win  85.0% avg   +2.79% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=115 med +17.00%
- **QT20_S12 lane B | liq=30-60k & filter_pass=F_block**: n= 40 win  85.0% avg   +0.76% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=114 med +17.00%
- **QT20_S12 lane B | vol5m=<25k & age_h=<1h**: n= 48 win  64.6% avg   +2.22% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=74 med -19.00%
- **QT20_S12 lane B | vol5m=<25k & filter_pass=F_block**: n= 48 win  64.6% avg   +0.66% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=85 med +17.00%
- **QT20_S12 lane B | vol1h_liq=2-5 & filter_pass=F_block**: n= 35 win  85.7% avg   +7.32% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=51 med +17.00%
- **QT20_S12 lane B | vol5m_share_1h=.10-.20 & p1h_pct=>=200**: n= 35 win  74.3% avg   +3.58% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=60 med +17.00%
- **HOLD15 lane B | source=gt_trend & clone=not_clone**: n= 46 win  63.0% avg   +2.58% med   +7.55%; halves median (17.07, 5.09); ROBUST; all rows n=116 med -79.88%
- **HOLD15 lane B | age_h=<1h & clone=not_clone**: n= 47 win  59.6% avg   +6.34% med   +7.50%; halves median (19.85, 6.29); ROBUST; all rows n=123 med -78.03%
- **HOLD15 lane B | vol5m_share_1h=.20-.35 & age_h=<1h**: n= 30 win  66.7% avg  +14.46% med   +5.96%; halves median (4.43, 7.5); ROBUST; all rows n=57 med -40.55%
- **HOLD15 lane B | clone=not_clone & filter_pass=F_block**: n= 36 win  69.4% avg   +2.30% med   +5.56%; halves median (4.14, 6.58); ROBUST; all rows n=83 med -101.60%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & dex=pumpswap**: n= 33 win  63.6% avg  +13.37% med   +4.43%; halves median (3.29, 7.61); ROBUST; all rows n=90 med -8.07%
- **HOLD15 lane B | p1h_pct=50-100 & age_h=<1h**: n= 30 win  56.7% avg   +0.48% med   +4.19%; halves median (2.88, 4.91); ROBUST; all rows n=60 med -79.72%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & filter_pass=F_block**: n= 34 win  64.7% avg  +14.11% med   +4.07%; halves median (2.88, 7.61); ROBUST; all rows n=73 med -2.51%
- **HOLD15 lane B | vol5m_share_1h=.10-.20 & age_h=<1h**: n= 45 win  68.9% avg   +2.73% med   +3.74%; halves median (2.54, 4.91); ROBUST; all rows n=145 med -100.00%
- **HOLD15 lane A | liq_mcap=>=.50 & age_h=<1h**: n= 50 win  76.0% avg   +5.11% med   +3.73%; halves median (3.08, 4.91); ROBUST; all rows n=100 med -55.85%
- **HOLD15 lane B | liq_mcap=>=.50 & age_h=<1h**: n= 60 win  73.3% avg   +0.76% med   +3.73%; halves median (3.28, 4.45); ROBUST; all rows n=131 med -47.55%
- **HOLD15 lane B | vol5m_share_1h=.20-.35**: n= 33 win  60.6% avg  +11.13% med   +3.71%; halves median (4.07, 3.07); ROBUST; all rows n=64 med -36.68%
- **HOLD15 lane B | vol5m_share_1h=.20-.35 & dex=pumpswap**: n= 33 win  60.6% avg  +11.13% med   +3.71%; halves median (4.07, 3.07); ROBUST; all rows n=64 med -36.68%
- **HOLD15 lane B | vol5m_share_1h=.20-.35 & repeat_veto=no_tag**: n= 33 win  60.6% avg  +11.13% med   +3.71%; halves median (4.07, 3.07); ROBUST; all rows n=64 med -36.68%
- **HOLD15 lane B | age_h=<1h & source=gt_trend**: n= 87 win  64.4% avg   +0.47% med   +3.47%; halves median (2.88, 4.45); ROBUST; all rows n=221 med -96.19%
- **HOLD15 lane B | age_h=<1h & filter_pass=F_block**: n= 90 win  63.3% avg   +0.79% med   +3.45%; halves median (2.63, 4.91); ROBUST; all rows n=218 med -88.64%
- **HOLD15 lane B | age_h=<1h & dex=pumpswap**: n=113 win  60.2% avg   +0.84% med   +3.43%; halves median (2.54, 4.91); ROBUST; all rows n=281 med -88.81%
- **HOLD15 lane B | liq_mcap=>=.50 & vol5m_share_1h=.10-.20**: n= 47 win  72.3% avg   +0.81% med   +2.63%; halves median (2.46, 3.58); ROBUST; all rows n=122 med -99.19%
- **HOLD15 lane A | hour_et=06-12**: n= 33 win  66.7% avg  +13.76% med   +2.47%; halves median (2.63, 2.47); ROBUST; all rows n=119 med -6.93%
- **HOLD15 lane B | hour_et=12-18**: n= 68 win  60.3% avg   +0.39% med   +1.80%; halves median (1.83, 1.32); ROBUST; all rows n=149 med -6.17%
- **HOLD15 lane B | liq_mcap=>=.50 & p1h_pct=0-25**: n= 48 win  70.8% avg   +0.75% med   +0.69%; halves median (1.74, 0.37); ROBUST; all rows n=146 med -2.05%
- **HOLD15 lane B | mcap=<50k & liq_mcap=>=.50**: n= 46 win  63.0% avg   +8.32% med   +0.66%; halves median (1.85, 0.15); ROBUST; all rows n=103 med +0.70%
- **HOLD15 lane B | mcap=<50k & source=gt_trend**: n= 48 win  62.5% avg  +15.71% med   +0.66%; halves median (1.83, 0.33); ROBUST; all rows n=107 med +0.62%
- **HOLD15 lane A | mcap=<50k & liq_mcap=>=.50**: n= 33 win  66.7% avg  +18.08% med   +0.62%; halves median (1.83, 0.51); ROBUST; all rows n=64 med +1.01%
- **HOLD15 lane B | mcap=<50k & dex=pumpswap**: n= 49 win  61.2% avg  +15.09% med   +0.62%; halves median (1.83, 0.15); ROBUST; all rows n=110 med +0.56%
- **HOLD15 lane B | p1h_pct=0-25 & clone=clone**: n= 45 win  68.9% avg   +1.31% med   +0.62%; halves median (1.17, 0.51); ROBUST; all rows n=127 med -1.56%
- **HOLD15 lane A | mcap=<50k & source=gt_trend**: n= 34 win  64.7% avg  +16.82% med   +0.56%; halves median (1.82, 0.51); ROBUST; all rows n=65 med +0.70%
- **HOLD15 lane B | mcap=<50k**: n= 50 win  60.0% avg  +12.73% med   +0.56%; halves median (1.82, 0.15); ROBUST; all rows n=113 med +0.51%
- **HOLD15 lane B | mcap=<50k & repeat_veto=no_tag**: n= 50 win  60.0% avg  +12.73% med   +0.56%; halves median (1.82, 0.15); ROBUST; all rows n=113 med +0.51%
- **HOLD15 lane A | mcap=<50k**: n= 35 win  62.9% avg  +13.73% med   +0.51%; halves median (1.82, 0.37); ROBUST; all rows n=67 med +0.62%
- **HOLD15 lane A | mcap=<50k & dex=pumpswap**: n= 35 win  62.9% avg  +13.73% med   +0.51%; halves median (1.82, 0.37); ROBUST; all rows n=67 med +0.62%
- **HOLD15 lane A | mcap=<50k & filter_pass=F_block**: n= 35 win  62.9% avg  +13.73% med   +0.51%; halves median (1.82, 0.37); ROBUST; all rows n=66 med +0.66%
- **HOLD15 lane A | mcap=<50k & repeat_veto=no_tag**: n= 35 win  62.9% avg  +13.73% med   +0.51%; halves median (1.82, 0.37); ROBUST; all rows n=67 med +0.62%
- **HOLD15 lane B | mcap=<50k & liq=30-60k**: n= 33 win  60.6% avg   +7.19% med   +0.51%; halves median (4.42, 0.15); ROBUST; all rows n=77 med +0.70%
- **HOLD15 lane B | mcap=<50k & filter_pass=F_block**: n= 49 win  59.2% avg   +4.91% med   +0.51%; halves median (1.57, 0.15); ROBUST; all rows n=107 med +0.51%
- **HOLD15 lane B | liq=30-60k & liq_mcap=>=.50**: n= 38 win  60.5% avg   +6.92% med   +0.51%; halves median (8.34, 0.15); ROBUST; all rows n=89 med +0.70%
- **HOLD15 lane B | liq=30-60k & dex=pumpswap**: n= 39 win  59.0% avg   +8.65% med   +0.51%; halves median (0.51, 0.33); ROBUST; all rows n=94 med +0.66%
- **HOLD15 lane B | liq=30-60k & filter_pass=F_block**: n= 39 win  59.0% avg   +6.72% med   +0.51%; halves median (0.51, 0.33); ROBUST; all rows n=94 med +0.66%
- **HOLD15 lane B | liq=30-60k**: n= 40 win  57.5% avg   +5.85% med   +0.37%; halves median (0.37, 0.33); ROBUST; all rows n=97 med +0.51%
- **HOLD15 lane B | liq=30-60k & source=gt_trend**: n= 40 win  57.5% avg   +5.85% med   +0.37%; halves median (0.37, 0.33); ROBUST; all rows n=97 med +0.51%
- **HOLD15 lane B | liq=30-60k & repeat_veto=no_tag**: n= 40 win  57.5% avg   +5.85% med   +0.37%; halves median (0.37, 0.33); ROBUST; all rows n=97 med +0.51%
- **HOLD15 lane B | vol5m=25-50k & source=gt_trend**: n= 30 win  53.3% avg   +8.06% med   +0.12%; halves median (0.23, 0.02); ROBUST; all rows n=88 med -1.17%
- **HOLD15 lane B | p1h_pct=100-200**: n= 30 win  56.7% avg  +15.45% med   +9.51%; halves median (-0.21, 17.08); not robust (one half <= 0); all rows n=78 med -86.75%
- **HOLD15 lane B | p1h_pct=100-200 & dex=pumpswap**: n= 30 win  56.7% avg  +15.45% med   +9.51%; halves median (-0.21, 17.08); not robust (one half <= 0); all rows n=76 med -91.36%
- **HOLD15 lane B | p1h_pct=100-200 & repeat_veto=no_tag**: n= 30 win  56.7% avg  +15.45% med   +9.51%; halves median (-0.21, 17.08); not robust (one half <= 0); all rows n=78 med -86.75%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & source=gt_trend**: n= 36 win  55.6% avg   +8.68% med   +2.35%; halves median (-1.6, 5.29); not robust (one half <= 0); all rows n=104 med -3.56%
- **HOLD15 lane A | vol5m_share_1h=.20-.35**: n= 41 win  53.7% avg  +10.19% med   +1.82%; halves median (-1.6, 3.07); not robust (one half <= 0); all rows n=120 med -4.17%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & repeat_veto=no_tag**: n= 41 win  53.7% avg  +10.19% med   +1.82%; halves median (-1.6, 3.07); not robust (one half <= 0); all rows n=120 med -4.17%
- **HOLD15 lane B | mcap=<50k & clone=clone**: n= 40 win  55.0% avg   +3.73% med   +0.19%; halves median (1.17, -0.22); not robust (one half <= 0); all rows n=96 med +0.37%
- **HOLD15 lane B | liq=30-60k & clone=clone**: n= 32 win  53.1% avg   +3.64% med   +0.08%; halves median (-0.28, 0.08); not robust (one half <= 0); all rows n=83 med +0.51%

## 4. Best candidates (clean n>=30, ranked by median; single features and pairs)

By median (beware: a near-zero median with a very negative average = many flat trades plus a rug tail):
- TP30_S15_T30 lane B | mcap=<50k: n= 40 win  65.0% avg   -6.58% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq=30-60k: n= 32 win  71.9% avg   -2.31% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50: n= 54 win  63.0% avg  -20.82% med  +27.00%; halves median (27.0, -103.0)
- TP30_S15_T30 lane B | vol1h_liq=2-5: n= 35 win  57.1% avg   -4.93% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | vol5m_share_1h=.20-.35: n= 38 win  57.9% avg   -9.70% med  +27.00%; halves median (27.0, -25.48)
- TP30_S15_T30 lane B | mcap=<50k & liq_mcap=>=.50: n= 31 win  74.2% avg   -3.82% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & age_h=<1h: n= 35 win  65.7% avg   -8.27% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & dex=pumpswap: n= 38 win  68.4% avg   -3.48% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & source=gt_trend: n= 36 win  69.4% avg   -3.96% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & filter_pass=F_block: n= 37 win  64.9% avg   -7.82% med  +27.00%; halves median (27.0, 27.0)

By average (what the bankroll actually earns):
- HOLD15 lane A | mcap=<50k & liq_mcap=>=.50: n= 33 win  66.7% avg  +18.08% med   +0.62%; halves median (1.83, 0.51)
- HOLD15 lane A | mcap=<50k & source=gt_trend: n= 34 win  64.7% avg  +16.82% med   +0.56%; halves median (1.82, 0.51)
- HOLD15 lane B | mcap=<50k & source=gt_trend: n= 48 win  62.5% avg  +15.71% med   +0.66%; halves median (1.83, 0.33)
- HOLD15 lane B | p1h_pct=100-200: n= 30 win  56.7% avg  +15.45% med   +9.51%; halves median (-0.21, 17.08)
- HOLD15 lane B | p1h_pct=100-200 & dex=pumpswap: n= 30 win  56.7% avg  +15.45% med   +9.51%; halves median (-0.21, 17.08)
- HOLD15 lane B | p1h_pct=100-200 & repeat_veto=no_tag: n= 30 win  56.7% avg  +15.45% med   +9.51%; halves median (-0.21, 17.08)
- HOLD15 lane B | mcap=<50k & dex=pumpswap: n= 49 win  61.2% avg  +15.09% med   +0.62%; halves median (1.83, 0.15)
- HOLD15 lane B | vol5m_share_1h=.20-.35 & age_h=<1h: n= 30 win  66.7% avg  +14.46% med   +5.96%; halves median (4.43, 7.5)
- HOLD15 lane A | vol5m_share_1h=.20-.35 & filter_pass=F_block: n= 34 win  64.7% avg  +14.11% med   +4.07%; halves median (2.88, 7.61)
- HOLD15 lane A | hour_et=06-12: n= 33 win  66.7% avg  +13.76% med   +2.47%; halves median (2.63, 2.47)

## 5. Single-feature buckets for the lane A ladder (clean, n>=10)

- mcap: >=5M: n=70 med -3.2% avg -4.6%; 1-5M: n=47 med -6.2% avg -13.0%; <50k: n=61 med -15.2% avg -34.6%; 250k-1M: n=59 med -24.8% avg -26.1%; 50-100k: n=167 med -33.9% avg -42.8%; 100-250k: n=81 med -34.1% avg -41.0%
- liq: >=150k: n=128 med -3.1% avg -10.8%; 60-150k: n=156 med -12.3% avg -35.8%; 30-60k: n=80 med -24.9% avg -33.1%; 20-30k: n=51 med -37.7% avg -37.7%; <20k: n=70 med -53.2% avg -50.1%
- liq_mcap: >=.50: n=178 med -2.0% avg -36.3%; <.05: n=35 med -4.5% avg -7.2%; .05-.10: n=46 med -6.6% avg -14.7%; .10-.20: n=98 med -24.9% avg -28.2%; .20-.50: n=128 med -35.3% avg -38.1%
- vol5m: >=250k: n=121 med -0.8% avg -33.3%; 25-50k: n=194 med -8.8% avg -22.2%; 50-100k: n=94 med -16.3% avg -26.4%; 100-250k: n=76 med -47.0% avg -55.8%
- vol1h_liq: <2: n=109 med -3.4% avg -6.7%; >=20: n=134 med -18.5% avg -42.3%; 5-10: n=94 med -23.9% avg -32.5%; 2-5: n=59 med -30.0% avg -32.8%; 10-20: n=89 med -31.7% avg -41.1%
- vol5m_share_1h: <.10: n=139 med -3.6% avg -27.6%; .10-.20: n=149 med -10.7% avg -33.8%; .20-.35: n=81 med -16.2% avg -32.9%; >=.35: n=116 med -26.9% avg -30.3%
- p1h_pct: 0-25: n=162 med -2.9% avg -20.7%; <0: n=76 med -4.8% avg -13.5%; 25-50: n=57 med -29.6% avg -40.6%; 50-100: n=92 med -29.9% avg -38.1%; 100-200: n=98 med -38.2% avg -49.4%
- age_h: 2-6h: n=51 med -2.5% avg -27.8%; >=7d: n=101 med -3.3% avg -4.5%; 1-7d: n=14 med -14.2% avg -21.1%; 6-24h: n=39 med -22.8% avg -28.0%; 1-2h: n=78 med -25.7% avg -36.5%; <1h: n=202 med -44.2% avg -44.3%
- hour_et: 06-12: n=119 med -7.1% avg -20.5%; 12-18: n=134 med -12.3% avg -30.2%; 00-06: n=92 med -16.3% avg -41.0%; 18-24: n=140 med -25.5% avg -34.2%
- dex: meteora: n=17 med -3.0% avg -3.7%; raydium-clmm: n=32 med -3.2% avg -3.4%; raydium: n=19 med -5.6% avg -6.5%; pumpswap: n=410 med -26.3% avg -35.5%
- source: gt_vol24: n=49 med -3.1% avg -28.0%; gt_trend: n=362 med -8.0% avg -31.0%; ds_profiles: n=62 med -38.6% avg -32.3%
- clone: not_clone: n=215 med -9.2% avg -25.7%; clone: n=270 med -16.1% avg -35.3%
- filter_pass: F_pass: n=168 med -7.1% avg -19.5%; F_block: n=317 med -21.8% avg -37.1%
- repeat_veto: repeat: n=91 med -8.7% avg -25.1%; no_tag: n=394 med -14.6% avg -32.4%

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
- NM1798209334-3LvHJB-A JELLYT FULL-PASS net 13.0% peak 9209.59% liq_drained_rug
- NM1798209334-3LvHJB-B JELLYT B-shadow net 13.0% peak 9209.59% liq_drained_rug
- NM1798583298-8d7sa9-R 2027 R-band net 27.0% peak 5097.79% liq_drained_rug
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
