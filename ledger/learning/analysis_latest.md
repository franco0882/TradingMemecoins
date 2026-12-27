# Learning-book analysis (2026-12-26 21:55 EST)

Paper only. All nets are after the 3% fee and 2% stop slippage. Judge on CLEAN rows (no >10 min scanner gap while open). Flag rule: clean n>=30, median>0 AND average>0. ROBUST = both chronological halves also median>0. Bucket edges were chosen before looking; with ~100 buckets tested, expect a few false positives, so a flag is a candidate for a separate paper variant, never a live change.

Data: 3261 closed scanner rows (1024 clean, 62 artifacts excluded), 9157 exit-policy results (2257 clean), 218 closed learning trades (58 clean), 1094 scanner runs.

## 1. Exit policies (clean)

| policy | lane | clean: n / win% / avg / median | stress med (-2%) | all rows: n / median | rugs |
|---|---|---|---|---|---|
| BE15_TR25 | A | n= 97 win   3.1% avg  -62.29% med  -58.75% | -60.75 | 649 / -93.46% | 222 |
| BE15_TR25 | B | n=111 win   4.5% avg  -61.96% med  -54.53% | -56.53 | 475 / -101.50% | 178 |
| HALF20_RUN | A | n=107 win   5.6% avg  -55.91% med  -46.03% | -48.03 | 648 / -64.30% | 231 |
| HALF20_RUN | B | n=122 win   4.1% avg  -55.63% med  -45.10% | -47.1 | 482 / -100.08% | 189 |
| HOLD15 | A | n=206 win  50.5% avg   -8.61% med   +0.04% | -1.97 | 659 / -20.50% | 172 |
| HOLD15 | B | n=183 win  59.6% avg   -3.92% med   +1.85% | -0.15 | 486 / -76.27% | 134 |
| HOLD60 | A | n= 23 win   0.0% avg -103.00% med -103.00% | -105.0 | 600 / -100.27% | 222 |
| HOLD60 | B | n= 22 win   0.0% avg -103.00% med -103.00% | -105.0 | 410 / -101.85% | 171 |
| LADDER_A | A | n=206 win  32.5% avg  -28.43% med   -4.17% | -6.17 | 684 / -47.00% | 205 |
| LADDER_A | B | n=183 win  31.7% avg  -37.14% med  -29.10% | -31.1 | 514 / -82.56% | 169 |
| LADDER_A(scanner) | A | n=476 win  22.7% avg  -30.81% med  -14.07% | -16.07 | 1146 / -41.63% | 440 |
| LADDER_B(scanner) | B | n=283 win  12.0% avg  -62.50% med  -88.76% | -90.76 | 896 / -103.00% | 536 |
| LADDER_R(scanner) | R | n=265 win   1.9% avg  -76.80% med -101.18% | -103.18 | 1204 / -78.81% | 381 |
| QT20_S12 | A | n=170 win  38.8% avg  -28.47% med  -20.82% | -22.82 | 668 / -38.33% | 204 |
| QT20_S12 | B | n=227 win  48.5% avg  -21.58% med  -17.21% | -19.21 | 519 / -63.51% | 160 |
| TP30_S15_T30 | A | n=149 win  36.2% avg  -30.56% med  -26.13% | -28.13 | 664 / -48.80% | 204 |
| TP30_S15_T30 | B | n=195 win  42.6% avg  -24.32% med  -22.75% | -24.75 | 502 / -83.42% | 157 |
| TP50_S25 | A | n=114 win  26.3% avg  -41.15% med  -47.55% | -49.55 | 660 / -82.04% | 220 |
| TP50_S25 | B | n=142 win  31.7% avg  -34.62% med  -43.48% | -45.48 | 490 / -100.94% | 175 |

## 2. Learning-book strategies (clean closed)

- A-FULLPASS: n= 11 win  36.4% avg   -9.74% med   -3.21%
- A-FULLPASS-F: n=  5 win  20.0% avg   -1.49% med   -3.21%
- A-FULLPASS-V4: n=  3 win  33.3% avg   -9.71% med  -22.16%
- A-NEARMISS: n= 14 win  14.3% avg  -27.45% med  -26.79%
- A-NEARMISS-F: n=  6 win   0.0% avg  -46.79% med  -53.05%
- A-NEARMISS-V4: n= 12 win  41.7% avg  -14.97% med  -25.99%
- B-SHADOW: n=  7 win   0.0% avg  -56.55% med  -49.88%

## 3. Flagged bucket + policy combos (clean n>=30, median>0 and avg>0)

- **TP30_S15_T30 lane B | liq=30-60k & dex=pumpswap**: n= 30 win  76.7% avg   +1.74% med  +27.00%; halves median (27.0, 27.0); ROBUST; all rows n=97 med +27.00%
- **TP30_S15_T30 lane B | vol5m=<25k & age_h=<1h**: n= 35 win  54.3% avg   +0.47% med  +27.00%; halves median (27.0, 3.63); ROBUST; all rows n=63 med -22.75%
- **QT20_S12 lane B | mcap=<50k & liq=30-60k**: n= 31 win  90.3% avg   +5.40% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=84 med +17.00%
- **QT20_S12 lane B | liq=30-60k & liq_mcap=>=.50**: n= 37 win  89.2% avg   +4.04% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=99 med +17.00%
- **QT20_S12 lane B | liq=30-60k & age_h=<1h**: n= 33 win  90.9% avg   +6.10% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=43 med +17.00%
- **QT20_S12 lane B | liq=30-60k & dex=pumpswap**: n= 40 win  85.0% avg   +2.79% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=107 med +17.00%
- **QT20_S12 lane B | liq=30-60k & filter_pass=F_block**: n= 40 win  85.0% avg   +0.76% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=106 med +17.00%
- **QT20_S12 lane B | vol5m=<25k & age_h=<1h**: n= 47 win  63.8% avg   +1.91% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=72 med -19.00%
- **QT20_S12 lane B | vol5m=<25k & clone=clone**: n= 39 win  64.1% avg   +0.28% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=68 med +17.00%
- **QT20_S12 lane B | vol5m=<25k & filter_pass=F_block**: n= 46 win  67.4% avg   +2.02% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=77 med +17.00%
- **QT20_S12 lane B | vol1h_liq=2-5 & filter_pass=F_block**: n= 33 win  90.9% avg   +9.62% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=45 med +17.00%
- **QT20_S12 lane B | vol5m_share_1h=.10-.20 & p1h_pct=>=200**: n= 34 win  76.5% avg   +4.44% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=58 med +17.00%
- **HOLD15 lane B | age_h=<1h & clone=not_clone**: n= 43 win  60.5% avg  +11.21% med   +7.61%; halves median (26.56, 7.55); ROBUST; all rows n=116 med -75.09%
- **HOLD15 lane B | source=gt_trend & clone=not_clone**: n= 43 win  62.8% avg   +4.68% med   +7.61%; halves median (19.85, 5.38); ROBUST; all rows n=111 med -81.73%
- **HOLD15 lane B | vol5m_share_1h=.20-.35 & age_h=<1h**: n= 30 win  66.7% avg  +14.46% med   +5.96%; halves median (4.43, 7.5); ROBUST; all rows n=56 med -38.81%
- **HOLD15 lane B | clone=not_clone & filter_pass=F_block**: n= 35 win  68.6% avg   +2.27% med   +5.66%; halves median (5.47, 6.58); ROBUST; all rows n=80 med -102.30%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & dex=pumpswap**: n= 33 win  63.6% avg  +13.37% med   +4.43%; halves median (3.29, 7.61); ROBUST; all rows n=84 med -8.07%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & filter_pass=F_block**: n= 33 win  63.6% avg  +14.52% med   +4.43%; halves median (3.29, 7.61); ROBUST; all rows n=68 med -3.15%
- **HOLD15 lane B | p1h_pct=50-100 & age_h=<1h**: n= 30 win  56.7% avg   +0.48% med   +4.19%; halves median (2.88, 4.91); ROBUST; all rows n=59 med -70.98%
- **HOLD15 lane B | vol5m_share_1h=.20-.35**: n= 32 win  62.5% avg  +12.30% med   +4.07%; halves median (4.07, 5.29); ROBUST; all rows n=62 med -36.68%
- **HOLD15 lane B | vol5m_share_1h=.20-.35 & dex=pumpswap**: n= 32 win  62.5% avg  +12.30% med   +4.07%; halves median (4.07, 5.29); ROBUST; all rows n=62 med -36.68%
- **HOLD15 lane B | vol5m_share_1h=.20-.35 & repeat_veto=no_tag**: n= 32 win  62.5% avg  +12.30% med   +4.07%; halves median (4.07, 5.29); ROBUST; all rows n=62 med -36.68%
- **HOLD15 lane B | clone=not_clone**: n= 64 win  56.2% avg   +1.51% med   +3.95%; halves median (2.62, 5.38); ROBUST; all rows n=174 med -79.88%
- **HOLD15 lane B | dex=pumpswap & clone=not_clone**: n= 64 win  56.2% avg   +1.51% med   +3.95%; halves median (2.62, 5.38); ROBUST; all rows n=166 med -84.53%
- **HOLD15 lane B | clone=not_clone & repeat_veto=no_tag**: n= 64 win  56.2% avg   +1.51% med   +3.95%; halves median (2.62, 5.38); ROBUST; all rows n=174 med -79.88%
- **HOLD15 lane B | vol5m_share_1h=.10-.20 & age_h=<1h**: n= 42 win  69.0% avg   +1.00% med   +3.86%; halves median (2.46, 5.09); ROBUST; all rows n=135 med -100.30%
- **HOLD15 lane B | liq_mcap=>=.50 & age_h=<1h**: n= 59 win  72.9% avg   +0.71% med   +3.74%; halves median (3.08, 5.0); ROBUST; all rows n=125 med -18.45%
- **HOLD15 lane A | liq_mcap=>=.50 & age_h=<1h**: n= 50 win  76.0% avg   +5.11% med   +3.73%; halves median (3.08, 4.91); ROBUST; all rows n=96 med -6.04%
- **HOLD15 lane B | age_h=<1h & source=gt_trend**: n= 84 win  64.3% avg   +1.48% med   +3.59%; halves median (2.98, 4.45); ROBUST; all rows n=211 med -96.19%
- **HOLD15 lane B | age_h=<1h & dex=pumpswap**: n=108 win  60.2% avg   +0.93% med   +3.28%; halves median (2.54, 4.45); ROBUST; all rows n=268 med -88.64%
- **HOLD15 lane B | liq_mcap=>=.50 & vol5m_share_1h=.10-.20**: n= 46 win  71.7% avg   +0.75% med   +2.54%; halves median (2.46, 3.74); ROBUST; all rows n=115 med -99.26%
- **HOLD15 lane A | hour_et=06-12**: n= 32 win  65.6% avg   +8.62% med   +2.46%; halves median (2.63, 2.4); ROBUST; all rows n=107 med -5.05%
- **HOLD15 lane B | hour_et=12-18**: n= 65 win  61.5% avg   +2.11% med   +1.94%; halves median (1.83, 1.94); ROBUST; all rows n=141 med -4.31%
- **HOLD15 lane B | liq_mcap=>=.50 & p1h_pct=0-25**: n= 48 win  70.8% avg   +0.75% med   +0.69%; halves median (1.74, 0.37); ROBUST; all rows n=134 med -1.90%
- **HOLD15 lane B | mcap=<50k & liq_mcap=>=.50**: n= 46 win  63.0% avg   +8.32% med   +0.66%; halves median (1.85, 0.15); ROBUST; all rows n=95 med +0.70%
- **HOLD15 lane B | mcap=<50k & dex=pumpswap**: n= 48 win  62.5% avg  +15.95% med   +0.66%; halves median (1.83, 0.33); ROBUST; all rows n=101 med +0.62%
- **HOLD15 lane B | mcap=<50k & source=gt_trend**: n= 48 win  62.5% avg  +15.71% med   +0.66%; halves median (1.83, 0.33); ROBUST; all rows n=99 med +0.62%
- **HOLD15 lane A | mcap=<50k & liq_mcap=>=.50**: n= 33 win  66.7% avg  +18.08% med   +0.62%; halves median (1.83, 0.51); ROBUST; all rows n=61 med +1.32%
- **HOLD15 lane B | mcap=<50k**: n= 49 win  61.2% avg  +13.52% med   +0.62%; halves median (1.83, 0.23); ROBUST; all rows n=104 med +0.51%
- **HOLD15 lane B | mcap=<50k & repeat_veto=no_tag**: n= 49 win  61.2% avg  +13.52% med   +0.62%; halves median (1.83, 0.23); ROBUST; all rows n=104 med +0.51%
- **HOLD15 lane B | p1h_pct=0-25 & clone=clone**: n= 45 win  68.9% avg   +1.31% med   +0.62%; halves median (1.17, 0.51); ROBUST; all rows n=115 med -0.47%
- **HOLD15 lane A | mcap=<50k & source=gt_trend**: n= 34 win  64.7% avg  +16.82% med   +0.56%; halves median (1.82, 0.51); ROBUST; all rows n=62 med +1.01%
- **HOLD15 lane B | mcap=<50k & filter_pass=F_block**: n= 48 win  60.4% avg   +5.56% med   +0.56%; halves median (1.57, 0.33); ROBUST; all rows n=98 med +0.56%
- **HOLD15 lane A | mcap=<50k**: n= 35 win  62.9% avg  +13.73% med   +0.51%; halves median (1.82, 0.37); ROBUST; all rows n=64 med +0.66%
- **HOLD15 lane A | mcap=<50k & dex=pumpswap**: n= 35 win  62.9% avg  +13.73% med   +0.51%; halves median (1.82, 0.37); ROBUST; all rows n=64 med +0.66%
- **HOLD15 lane A | mcap=<50k & filter_pass=F_block**: n= 35 win  62.9% avg  +13.73% med   +0.51%; halves median (1.82, 0.37); ROBUST; all rows n=63 med +0.70%
- **HOLD15 lane A | mcap=<50k & repeat_veto=no_tag**: n= 35 win  62.9% avg  +13.73% med   +0.51%; halves median (1.82, 0.37); ROBUST; all rows n=64 med +0.66%
- **HOLD15 lane B | mcap=<50k & liq=30-60k**: n= 33 win  60.6% avg   +7.19% med   +0.51%; halves median (4.42, 0.15); ROBUST; all rows n=69 med +0.70%
- **HOLD15 lane B | liq=30-60k & liq_mcap=>=.50**: n= 37 win  59.5% avg   +7.02% med   +0.51%; halves median (4.42, 0.15); ROBUST; all rows n=80 med +0.66%
- **HOLD15 lane B | liq=30-60k & dex=pumpswap**: n= 38 win  57.9% avg   +8.78% med   +0.37%; halves median (0.51, 0.15); ROBUST; all rows n=85 med +0.62%
- **HOLD15 lane B | liq=30-60k & filter_pass=F_block**: n= 38 win  57.9% avg   +6.81% med   +0.37%; halves median (0.51, 0.15); ROBUST; all rows n=85 med +0.62%
- **HOLD15 lane B | liq=30-60k**: n= 39 win  56.4% avg   +5.92% med   +0.23%; halves median (0.23, 0.33); ROBUST; all rows n=88 med +0.51%
- **HOLD15 lane B | mcap=<50k & clone=clone**: n= 39 win  56.4% avg   +4.50% med   +0.23%; halves median (0.51, 0.08); ROBUST; all rows n=87 med +0.51%
- **HOLD15 lane B | liq=30-60k & source=gt_trend**: n= 39 win  56.4% avg   +5.92% med   +0.23%; halves median (0.23, 0.33); ROBUST; all rows n=88 med +0.51%
- **HOLD15 lane B | liq=30-60k & repeat_veto=no_tag**: n= 39 win  56.4% avg   +5.92% med   +0.23%; halves median (0.23, 0.33); ROBUST; all rows n=88 med +0.51%
- **HOLD15 lane B | vol5m=25-50k & source=gt_trend**: n= 30 win  53.3% avg   +8.06% med   +0.12%; halves median (0.23, 0.02); ROBUST; all rows n=84 med -1.17%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & source=gt_trend**: n= 35 win  54.3% avg   +8.92% med   +2.88%; halves median (-0.8, 5.29); not robust (one half <= 0); all rows n=97 med -3.59%
- **HOLD15 lane A | vol5m_share_1h=.20-.35**: n= 40 win  52.5% avg  +10.44% med   +2.35%; halves median (-1.6, 5.29); not robust (one half <= 0); all rows n=112 med -4.17%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & repeat_veto=no_tag**: n= 40 win  52.5% avg  +10.44% med   +2.35%; halves median (-1.6, 5.29); not robust (one half <= 0); all rows n=112 med -4.17%
- **HOLD15 lane B | liq=30-60k & clone=clone**: n= 32 win  53.1% avg   +3.64% med   +0.08%; halves median (-0.28, 0.08); not robust (one half <= 0); all rows n=75 med +0.51%

## 4. Best candidates (clean n>=30, ranked by median; single features and pairs)

By median (beware: a near-zero median with a very negative average = many flat trades plus a rug tail):
- TP30_S15_T30 lane B | mcap=<50k: n= 39 win  66.7% avg   -6.09% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq=30-60k: n= 32 win  71.9% avg   -2.31% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50: n= 54 win  63.0% avg  -20.82% med  +27.00%; halves median (27.0, -103.0)
- TP30_S15_T30 lane B | vol1h_liq=2-5: n= 33 win  60.6% avg   -3.38% med  +27.00%; halves median (3.26, 27.0)
- TP30_S15_T30 lane B | vol5m_share_1h=.20-.35: n= 37 win  59.5% avg   -9.27% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & liq_mcap=>=.50: n= 31 win  74.2% avg   -3.82% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & age_h=<1h: n= 35 win  65.7% avg   -8.27% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & dex=pumpswap: n= 37 win  70.3% avg   -2.88% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & source=gt_trend: n= 36 win  69.4% avg   -3.96% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & filter_pass=F_block: n= 36 win  66.7% avg   -7.33% med  +27.00%; halves median (27.0, 27.0)

By average (what the bankroll actually earns):
- HOLD15 lane A | mcap=<50k & liq_mcap=>=.50: n= 33 win  66.7% avg  +18.08% med   +0.62%; halves median (1.83, 0.51)
- HOLD15 lane A | mcap=<50k & source=gt_trend: n= 34 win  64.7% avg  +16.82% med   +0.56%; halves median (1.82, 0.51)
- HOLD15 lane B | mcap=<50k & dex=pumpswap: n= 48 win  62.5% avg  +15.95% med   +0.66%; halves median (1.83, 0.33)
- HOLD15 lane B | mcap=<50k & source=gt_trend: n= 48 win  62.5% avg  +15.71% med   +0.66%; halves median (1.83, 0.33)
- HOLD15 lane A | vol5m_share_1h=.20-.35 & filter_pass=F_block: n= 33 win  63.6% avg  +14.52% med   +4.43%; halves median (3.29, 7.61)
- HOLD15 lane B | vol5m_share_1h=.20-.35 & age_h=<1h: n= 30 win  66.7% avg  +14.46% med   +5.96%; halves median (4.43, 7.5)
- HOLD15 lane A | mcap=<50k: n= 35 win  62.9% avg  +13.73% med   +0.51%; halves median (1.82, 0.37)
- HOLD15 lane A | mcap=<50k & dex=pumpswap: n= 35 win  62.9% avg  +13.73% med   +0.51%; halves median (1.82, 0.37)
- HOLD15 lane A | mcap=<50k & filter_pass=F_block: n= 35 win  62.9% avg  +13.73% med   +0.51%; halves median (1.82, 0.37)
- HOLD15 lane A | mcap=<50k & repeat_veto=no_tag: n= 35 win  62.9% avg  +13.73% med   +0.51%; halves median (1.82, 0.37)

## 5. Single-feature buckets for the lane A ladder (clean, n>=10)

- mcap: >=5M: n=70 med -3.2% avg -4.6%; 1-5M: n=45 med -6.2% avg -13.5%; <50k: n=61 med -15.2% avg -34.6%; 250k-1M: n=56 med -25.0% avg -27.3%; 50-100k: n=163 med -30.7% avg -41.6%; 100-250k: n=81 med -34.1% avg -41.0%
- liq: >=150k: n=126 med -3.1% avg -10.2%; 60-150k: n=154 med -14.1% avg -36.2%; 30-60k: n=77 med -24.9% avg -33.0%; 20-30k: n=51 med -37.7% avg -37.7%; <20k: n=68 med -50.6% avg -49.3%
- liq_mcap: >=.50: n=176 med -2.0% avg -35.6%; <.05: n=34 med -4.3% avg -7.3%; .05-.10: n=45 med -6.2% avg -14.8%; .10-.20: n=95 med -25.2% avg -29.1%; .20-.50: n=126 med -34.2% avg -37.5%
- vol5m: >=250k: n=120 med -0.7% avg -32.7%; 25-50k: n=188 med -8.8% avg -21.9%; 50-100k: n=94 med -16.3% avg -26.4%; 100-250k: n=74 med -47.0% avg -56.0%
- vol1h_liq: <2: n=106 med -3.3% avg -6.8%; >=20: n=133 med -15.2% avg -41.8%; 5-10: n=91 med -24.9% avg -32.4%; 2-5: n=59 med -30.0% avg -32.8%; 10-20: n=87 med -30.8% avg -40.2%
- vol5m_share_1h: <.10: n=135 med -3.6% avg -26.9%; .10-.20: n=147 med -10.7% avg -33.8%; .20-.35: n=80 med -19.5% avg -33.3%; >=.35: n=114 med -26.9% avg -29.8%
- p1h_pct: 0-25: n=157 med -2.9% avg -19.7%; <0: n=74 med -4.9% avg -13.8%; 50-100: n=92 med -29.9% avg -38.1%; 25-50: n=56 med -30.0% avg -41.1%; 100-200: n=97 med -37.7% avg -48.9%
- age_h: 2-6h: n=50 med -2.5% avg -26.3%; >=7d: n=99 med -3.3% avg -4.5%; 1-7d: n=13 med -14.2% avg -21.9%; 6-24h: n=38 med -18.4% avg -26.0%; 1-2h: n=76 med -26.2% avg -37.4%; <1h: n=200 med -43.0% avg -43.9%
- hour_et: 06-12: n=118 med -6.7% avg -19.8%; 12-18: n=129 med -15.0% avg -30.8%; 00-06: n=91 med -16.0% avg -40.3%; 18-24: n=138 med -25.5% avg -33.9%
- dex: meteora: n=16 med -3.0% avg -3.8%; raydium-clmm: n=32 med -3.2% avg -3.4%; raydium: n=19 med -5.6% avg -6.5%; pumpswap: n=403 med -26.2% avg -35.2%
- source: gt_vol24: n=48 med -3.0% avg -26.5%; gt_trend: n=355 med -8.4% avg -31.0%; ds_profiles: n=61 med -37.8% avg -31.9%
- clone: not_clone: n=212 med -9.0% avg -25.3%; clone: n=264 med -16.4% avg -35.2%
- filter_pass: F_pass: n=165 med -7.1% avg -18.9%; F_block: n=311 med -22.8% avg -37.1%
- repeat_veto: repeat: n=91 med -8.7% avg -25.1%; no_tag: n=385 med -15.0% avg -32.2%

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
