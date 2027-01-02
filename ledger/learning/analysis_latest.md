# Learning-book analysis (2027-01-01 20:57 EST)

Paper only. All nets are after the 3% fee and 2% stop slippage. Judge on CLEAN rows (no >10 min scanner gap while open). Flag rule: clean n>=30, median>0 AND average>0. ROBUST = both chronological halves also median>0. Bucket edges were chosen before looking; with ~100 buckets tested, expect a few false positives, so a flag is a candidate for a separate paper variant, never a live change.

Data: 3558 closed scanner rows (1070 clean, 69 artifacts excluded), 10135 exit-policy results (2442 clean), 238 closed learning trades (61 clean), 1194 scanner runs.

## 1. Exit policies (clean)

| policy | lane | clean: n / win% / avg / median | stress med (-2%) | all rows: n / median | rugs |
|---|---|---|---|---|---|
| BE15_TR25 | A | n=105 win   2.9% avg  -61.11% med  -54.53% | -56.53 | 727 / -75.32% | 232 |
| BE15_TR25 | B | n=121 win   4.1% avg  -60.74% med  -53.27% | -55.27 | 518 / -101.15% | 185 |
| HALF20_RUN | A | n=118 win   5.1% avg  -54.05% med  -43.81% | -45.81 | 728 / -53.20% | 241 |
| HALF20_RUN | B | n=133 win   3.8% avg  -54.31% med  -42.57% | -44.57 | 526 / -99.42% | 196 |
| HOLD15 | A | n=224 win  49.6% avg   -7.75% med   -0.32% | -2.33 | 735 / -20.50% | 179 |
| HOLD15 | B | n=194 win  58.2% avg   -4.40% med   +1.74% | -0.26 | 526 / -77.90% | 140 |
| HOLD60 | A | n= 23 win   0.0% avg -103.00% med -103.00% | -105.0 | 674 / -94.92% | 231 |
| HOLD60 | B | n= 23 win   0.0% avg -103.00% med -103.00% | -105.0 | 446 / -101.64% | 177 |
| LADDER_A | A | n=223 win  30.9% avg  -28.11% med   -5.32% | -7.32 | 771 / -47.00% | 226 |
| LADDER_A | B | n=195 win  30.3% avg  -37.38% med  -29.58% | -31.58 | 567 / -88.32% | 188 |
| LADDER_A(scanner) | A | n=495 win  22.2% avg  -30.88% med  -14.15% | -16.15 | 1242 / -44.24% | 472 |
| LADDER_B(scanner) | B | n=291 win  11.7% avg  -62.57% med  -88.74% | -90.74 | 961 / -103.00% | 574 |
| LADDER_R(scanner) | R | n=284 win   1.8% avg  -77.72% med -101.66% | -103.66 | 1337 / -80.45% | 423 |
| QT20_S12 | A | n=189 win  38.6% avg  -27.00% med  -20.48% | -22.48 | 747 / -34.21% | 213 |
| QT20_S12 | B | n=244 win  48.0% avg  -21.12% med  -17.31% | -19.31 | 561 / -60.17% | 165 |
| TP30_S15_T30 | A | n=164 win  35.4% avg  -29.64% med  -25.02% | -27.02 | 743 / -41.90% | 213 |
| TP30_S15_T30 | B | n=210 win  41.4% avg  -24.44% med  -23.71% | -25.71 | 544 / -82.56% | 163 |
| TP50_S25 | A | n=122 win  25.4% avg  -40.94% med  -47.17% | -49.17 | 738 / -67.09% | 230 |
| TP50_S25 | B | n=154 win  31.2% avg  -34.10% med  -41.71% | -43.71 | 533 / -100.73% | 182 |

## 2. Learning-book strategies (clean closed)

- A-FULLPASS: n= 11 win  36.4% avg   -9.74% med   -3.21%
- A-FULLPASS-F: n=  5 win  20.0% avg   -1.49% med   -3.21%
- A-FULLPASS-V4: n=  4 win  25.0% avg  -13.03% med  -22.59%
- A-NEARMISS: n= 14 win  14.3% avg  -27.45% med  -26.79%
- A-NEARMISS-F: n=  6 win   0.0% avg  -46.79% med  -53.05%
- A-NEARMISS-V4: n= 14 win  42.9% avg  -13.01% med  -25.99%
- B-SHADOW: n=  7 win   0.0% avg  -56.55% med  -49.88%

## 3. Flagged bucket + policy combos (clean n>=30, median>0 and avg>0)

- **TP30_S15_T30 lane B | liq=30-60k & dex=pumpswap**: n= 30 win  76.7% avg   +1.74% med  +27.00%; halves median (27.0, 27.0); ROBUST; all rows n=105 med +27.00%
- **QT20_S12 lane B | mcap=<50k & liq=30-60k**: n= 31 win  90.3% avg   +5.40% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=92 med +17.00%
- **QT20_S12 lane B | liq=30-60k & liq_mcap=>=.50**: n= 37 win  89.2% avg   +4.04% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=107 med +17.00%
- **QT20_S12 lane B | liq=30-60k & age_h=<1h**: n= 33 win  90.9% avg   +6.10% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=44 med +17.00%
- **QT20_S12 lane B | liq=30-60k & dex=pumpswap**: n= 40 win  85.0% avg   +2.79% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=115 med +17.00%
- **QT20_S12 lane B | liq=30-60k & filter_pass=F_block**: n= 40 win  85.0% avg   +0.76% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=114 med +17.00%
- **QT20_S12 lane B | vol5m=<25k & vol1h_liq=2-5**: n= 32 win  68.8% avg   +3.42% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=53 med +17.00%
- **QT20_S12 lane B | vol5m=<25k & age_h=<1h**: n= 50 win  62.0% avg   +1.25% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=79 med -19.73%
- **QT20_S12 lane B | vol1h_liq=2-5 & source=gt_trend**: n= 30 win  86.7% avg   +8.90% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=45 med +17.00%
- **QT20_S12 lane B | vol1h_liq=2-5 & filter_pass=F_block**: n= 36 win  83.3% avg   +6.41% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=54 med +17.00%
- **QT20_S12 lane B | vol5m_share_1h=.10-.20 & p1h_pct=>=200**: n= 36 win  72.2% avg   +2.55% med  +17.00%; halves median (17.0, 17.0); ROBUST; all rows n=61 med +17.00%
- **HOLD15 lane B | source=gt_trend & clone=not_clone**: n= 48 win  62.5% avg   +3.04% med   +7.55%; halves median (18.46, 4.26); ROBUST; all rows n=121 med -78.03%
- **HOLD15 lane B | age_h=<1h & clone=not_clone**: n= 48 win  58.3% avg   +6.02% med   +6.29%; halves median (14.18, 4.26); ROBUST; all rows n=129 med -81.73%
- **HOLD15 lane B | clone=not_clone & filter_pass=F_block**: n= 36 win  69.4% avg   +2.30% med   +5.56%; halves median (4.14, 6.58); ROBUST; all rows n=85 med -101.31%
- **HOLD15 lane B | vol5m_share_1h=.20-.35 & age_h=<1h**: n= 31 win  64.5% avg  +13.70% med   +4.43%; halves median (4.43, 5.29); ROBUST; all rows n=60 med -44.02%
- **HOLD15 lane A | liq_mcap=>=.50 & age_h=<1h**: n= 50 win  76.0% avg   +5.11% med   +3.73%; halves median (3.08, 4.91); ROBUST; all rows n=100 med -55.85%
- **HOLD15 lane B | liq_mcap=>=.50 & age_h=<1h**: n= 60 win  73.3% avg   +0.76% med   +3.73%; halves median (3.28, 4.45); ROBUST; all rows n=131 med -47.55%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & dex=pumpswap**: n= 37 win  59.5% avg  +11.74% med   +3.71%; halves median (1.04, 7.61); ROBUST; all rows n=102 med -10.66%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & filter_pass=F_block**: n= 35 win  62.9% avg  +13.11% med   +3.71%; halves median (2.88, 7.55); ROBUST; all rows n=77 med -2.98%
- **HOLD15 lane B | vol5m_share_1h=.10-.20 & age_h=<1h**: n= 46 win  67.4% avg   +2.18% med   +3.58%; halves median (2.46, 4.91); ROBUST; all rows n=147 med -100.00%
- **HOLD15 lane B | p1h_pct=50-100 & age_h=<1h**: n= 31 win  54.8% avg   +0.17% med   +3.47%; halves median (2.88, 4.19); ROBUST; all rows n=62 med -79.72%
- **HOLD15 lane B | age_h=<1h & source=gt_trend**: n= 87 win  64.4% avg   +0.47% med   +3.47%; halves median (2.88, 4.45); ROBUST; all rows n=224 med -97.53%
- **HOLD15 lane B | age_h=<1h & filter_pass=F_block**: n= 91 win  62.6% avg   +0.53% med   +3.43%; halves median (2.63, 4.45); ROBUST; all rows n=223 med -88.81%
- **HOLD15 lane B | vol5m_share_1h=.20-.35**: n= 34 win  58.8% avg  +10.54% med   +3.39%; halves median (3.71, 3.07); ROBUST; all rows n=67 med -37.07%
- **HOLD15 lane B | vol5m_share_1h=.20-.35 & dex=pumpswap**: n= 34 win  58.8% avg  +10.54% med   +3.39%; halves median (3.71, 3.07); ROBUST; all rows n=67 med -37.07%
- **HOLD15 lane B | vol5m_share_1h=.20-.35 & repeat_veto=no_tag**: n= 34 win  58.8% avg  +10.54% med   +3.39%; halves median (3.71, 3.07); ROBUST; all rows n=67 med -37.07%
- **HOLD15 lane B | age_h=<1h & dex=pumpswap**: n=115 win  59.1% avg   +0.55% med   +3.08%; halves median (2.63, 3.86); ROBUST; all rows n=290 med -92.39%
- **HOLD15 lane B | liq_mcap=>=.50 & vol5m_share_1h=.10-.20**: n= 47 win  72.3% avg   +0.81% med   +2.63%; halves median (2.46, 3.58); ROBUST; all rows n=122 med -99.19%
- **HOLD15 lane A | hour_et=06-12**: n= 39 win  64.1% avg  +11.88% med   +2.47%; halves median (2.63, 2.4); ROBUST; all rows n=129 med -7.04%
- **HOLD15 lane B | hour_et=12-18**: n= 71 win  59.2% avg   +0.78% med   +1.66%; halves median (2.01, 0.6); ROBUST; all rows n=156 med -9.83%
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
- **HOLD15 lane B | vol5m=25-50k & source=gt_trend**: n= 30 win  53.3% avg   +8.06% med   +0.12%; halves median (0.23, 0.02); ROBUST; all rows n=89 med -1.56%
- **HOLD15 lane B | p1h_pct=100-200**: n= 31 win  54.8% avg  +14.24% med   +8.34%; halves median (-0.21, 16.93); not robust (one half <= 0); all rows n=84 med -86.75%
- **HOLD15 lane B | p1h_pct=100-200 & dex=pumpswap**: n= 31 win  54.8% avg  +14.24% med   +8.34%; halves median (-0.21, 16.93); not robust (one half <= 0); all rows n=82 med -91.36%
- **HOLD15 lane B | p1h_pct=100-200 & repeat_veto=no_tag**: n= 31 win  54.8% avg  +14.24% med   +8.34%; halves median (-0.21, 16.93); not robust (one half <= 0); all rows n=84 med -86.75%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & source=gt_trend**: n= 39 win  53.8% avg   +8.07% med   +1.82%; halves median (-2.33, 5.29); not robust (one half <= 0); all rows n=115 med -4.33%
- **HOLD15 lane A | vol5m_share_1h=.20-.35**: n= 45 win  51.1% avg   +9.13% med   +0.31%; halves median (-2.37, 3.07); not robust (one half <= 0); all rows n=132 med -5.62%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & repeat_veto=no_tag**: n= 45 win  51.1% avg   +9.13% med   +0.31%; halves median (-2.37, 3.07); not robust (one half <= 0); all rows n=132 med -5.62%
- **HOLD15 lane B | mcap=<50k & clone=clone**: n= 40 win  55.0% avg   +3.73% med   +0.19%; halves median (1.17, -0.22); not robust (one half <= 0); all rows n=96 med +0.37%
- **HOLD15 lane B | liq=30-60k & clone=clone**: n= 32 win  53.1% avg   +3.64% med   +0.08%; halves median (-0.28, 0.08); not robust (one half <= 0); all rows n=83 med +0.51%

## 4. Best candidates (clean n>=30, ranked by median; single features and pairs)

By median (beware: a near-zero median with a very negative average = many flat trades plus a rug tail):
- TP30_S15_T30 lane B | mcap=<50k: n= 40 win  65.0% avg   -6.58% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq=30-60k: n= 32 win  71.9% avg   -2.31% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50: n= 54 win  63.0% avg  -20.82% med  +27.00%; halves median (27.0, -103.0)
- TP30_S15_T30 lane B | vol1h_liq=2-5: n= 37 win  54.1% avg   -6.26% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | vol5m_share_1h=.20-.35: n= 40 win  57.5% avg   -9.39% med  +27.00%; halves median (27.0, -27.66)
- TP30_S15_T30 lane B | mcap=<50k & liq_mcap=>=.50: n= 31 win  74.2% avg   -3.82% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & age_h=<1h: n= 35 win  65.7% avg   -8.27% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & dex=pumpswap: n= 38 win  68.4% avg   -3.48% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & source=gt_trend: n= 36 win  69.4% avg   -3.96% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & filter_pass=F_block: n= 37 win  64.9% avg   -7.82% med  +27.00%; halves median (27.0, 27.0)

By average (what the bankroll actually earns):
- HOLD15 lane A | mcap=<50k & liq_mcap=>=.50: n= 33 win  66.7% avg  +18.08% med   +0.62%; halves median (1.83, 0.51)
- HOLD15 lane A | mcap=<50k & source=gt_trend: n= 34 win  64.7% avg  +16.82% med   +0.56%; halves median (1.82, 0.51)
- HOLD15 lane B | mcap=<50k & source=gt_trend: n= 48 win  62.5% avg  +15.71% med   +0.66%; halves median (1.83, 0.33)
- HOLD15 lane B | mcap=<50k & dex=pumpswap: n= 49 win  61.2% avg  +15.09% med   +0.62%; halves median (1.83, 0.15)
- HOLD15 lane B | p1h_pct=100-200: n= 31 win  54.8% avg  +14.24% med   +8.34%; halves median (-0.21, 16.93)
- HOLD15 lane B | p1h_pct=100-200 & dex=pumpswap: n= 31 win  54.8% avg  +14.24% med   +8.34%; halves median (-0.21, 16.93)
- HOLD15 lane B | p1h_pct=100-200 & repeat_veto=no_tag: n= 31 win  54.8% avg  +14.24% med   +8.34%; halves median (-0.21, 16.93)
- HOLD15 lane A | mcap=<50k: n= 35 win  62.9% avg  +13.73% med   +0.51%; halves median (1.82, 0.37)
- HOLD15 lane A | mcap=<50k & dex=pumpswap: n= 35 win  62.9% avg  +13.73% med   +0.51%; halves median (1.82, 0.37)
- HOLD15 lane A | mcap=<50k & filter_pass=F_block: n= 35 win  62.9% avg  +13.73% med   +0.51%; halves median (1.82, 0.37)

## 5. Single-feature buckets for the lane A ladder (clean, n>=10)

- mcap: >=5M: n=70 med -3.2% avg -4.6%; 1-5M: n=49 med -6.2% avg -13.0%; <50k: n=61 med -15.2% avg -34.6%; 250k-1M: n=61 med -24.9% avg -26.9%; 100-250k: n=86 med -32.0% avg -39.6%; 50-100k: n=168 med -34.0% avg -42.7%
- liq: >=150k: n=128 med -3.1% avg -10.8%; 60-150k: n=159 med -11.3% avg -35.3%; 30-60k: n=85 med -24.9% avg -32.9%; 20-30k: n=52 med -37.2% avg -37.6%; <20k: n=71 med -52.7% avg -49.9%
- liq_mcap: >=.50: n=179 med -2.0% avg -36.1%; <.05: n=35 med -4.5% avg -7.2%; .05-.10: n=49 med -7.1% avg -15.3%; .10-.20: n=102 med -25.0% avg -28.2%; .20-.50: n=130 med -34.2% avg -38.0%
- vol5m: >=250k: n=121 med -0.8% avg -33.3%; 25-50k: n=200 med -9.4% avg -22.3%; 50-100k: n=97 med -16.9% avg -26.4%; 100-250k: n=77 med -47.0% avg -55.0%
- vol1h_liq: <2: n=109 med -3.4% avg -6.7%; >=20: n=136 med -18.5% avg -41.9%; 5-10: n=97 med -22.8% avg -32.0%; 2-5: n=61 med -29.7% avg -32.1%; 10-20: n=92 med -32.8% avg -41.2%
- vol5m_share_1h: <.10: n=142 med -3.7% avg -27.6%; .10-.20: n=152 med -11.4% avg -33.5%; .20-.35: n=85 med -20.6% avg -32.5%; >=.35: n=116 med -26.9% avg -30.3%
- p1h_pct: 0-25: n=166 med -2.9% avg -20.9%; <0: n=78 med -4.8% avg -13.3%; 25-50: n=57 med -29.6% avg -40.6%; 50-100: n=93 med -29.8% avg -38.0%; 100-200: n=101 med -36.6% avg -48.8%
- age_h: 2-6h: n=55 med -2.5% avg -27.6%; >=7d: n=101 med -3.3% avg -4.5%; 1-7d: n=16 med -13.1% avg -19.9%; 6-24h: n=40 med -24.0% avg -28.0%; 1-2h: n=80 med -25.7% avg -36.3%; <1h: n=203 med -44.1% avg -44.2%
- hour_et: 06-12: n=123 med -7.1% avg -20.1%; 12-18: n=137 med -15.0% avg -30.5%; 00-06: n=93 med -16.6% avg -41.0%; 18-24: n=142 med -25.5% avg -34.1%
- dex: meteora: n=17 med -3.0% avg -3.7%; raydium-clmm: n=32 med -3.2% avg -3.4%; raydium: n=19 med -5.6% avg -6.5%; pumpswap: n=420 med -26.3% avg -35.2%
- source: gt_vol24: n=49 med -3.1% avg -28.0%; gt_trend: n=372 med -8.8% avg -30.8%; ds_profiles: n=62 med -38.6% avg -32.3%
- clone: not_clone: n=219 med -9.2% avg -25.4%; clone: n=276 med -16.8% avg -35.2%
- filter_pass: F_pass: n=170 med -7.3% avg -19.5%; F_block: n=325 med -21.8% avg -36.8%
- repeat_veto: repeat: n=91 med -8.7% avg -25.1%; no_tag: n=404 med -15.3% avg -32.2%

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
- NM1798761935-HkWxDA-R P27 R-band net 27.0% peak 24743851148.61% liq_drained_rug
- NM1798811801-GCCmKB-B 2027 B-shadow net 13.0% peak 1084199.93% liq_drained_rug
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
- NM1798811801-GCCmKB-B 2027 B-shadow net 17.0% peak 1084199.93% take_profit
- NM1798811801-GCCmKB-B 2027 B-shadow net 27.0% peak 1084199.93% take_profit
- NM1798811801-GCCmKB-B 2027 B-shadow net 47.0% peak 1084199.93% take_profit
- NM1798811801-GCCmKB-B 2027 B-shadow net 1084196.93% peak 1084199.93% max_hold_15m

## 7. Notes for the 9 PM review

- Make at most one change. Prefer: (a) add a separately tracked paper variant for a ROBUST flagged combo; (b) otherwise leave entries alone and watch exits.csv fill in.
- Exit-policy comparisons are only valid within exits.csv (same entries, same path). The scanner ladders in section 1 are a different, larger sample.
- Gate for anything real is unchanged: 30+ clean closed, positive avg AND median, plus explicit human sign-off.
