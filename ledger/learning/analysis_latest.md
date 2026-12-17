# Learning-book analysis (2026-12-16 20:30 EST)

Paper only. All nets are after the 3% fee and 2% stop slippage. Judge on CLEAN rows (no >10 min scanner gap while open). Flag rule: clean n>=30, median>0 AND average>0. ROBUST = both chronological halves also median>0. Bucket edges were chosen before looking; with ~100 buckets tested, expect a few false positives, so a flag is a candidate for a separate paper variant, never a live change.

Data: 2245 closed scanner rows (811 clean, 25 artifacts excluded), 5361 exit-policy results (1487 clean), 186 closed learning trades (52 clean), 875 scanner runs.

## 1. Exit policies (clean)

| policy | lane | clean: n / win% / avg / median | stress med (-2%) | all rows: n / median | rugs |
|---|---|---|---|---|---|
| BE15_TR25 | A | n= 64 win   4.7% avg  -59.95% med  -59.58% | -61.58 | 376 / -95.90% | 148 |
| BE15_TR25 | B | n= 76 win   6.6% avg  -60.75% med  -59.58% | -61.58 | 278 / -101.85% | 120 |
| HALF20_RUN | A | n= 71 win   7.0% avg  -53.34% med  -46.03% | -48.03 | 379 / -64.73% | 151 |
| HALF20_RUN | B | n= 81 win   6.2% avg  -56.17% med  -48.43% | -50.43 | 283 / -100.95% | 125 |
| HOLD15 | A | n=130 win  49.2% avg   -9.73% med   -0.79% | -2.79 | 393 / -20.77% | 113 |
| HOLD15 | B | n=115 win  60.9% avg   +1.77% med   +2.46% | 0.46 | 285 / -87.31% | 86 |
| HOLD60 | A | n= 17 win   0.0% avg -103.00% med -103.00% | -105.0 | 349 / -100.89% | 148 |
| HOLD60 | B | n= 14 win   0.0% avg -103.00% med -103.00% | -105.0 | 233 / -103.00% | 113 |
| LADDER_A | A | n=125 win  32.0% avg  -29.12% med   -6.99% | -8.99 | 403 / -47.00% | 134 |
| LADDER_A | B | n=114 win  28.9% avg  -40.05% med  -33.22% | -35.22 | 307 / -98.95% | 112 |
| LADDER_A(scanner) | A | n=379 win  21.4% avg  -28.65% med  -13.99% | -15.99 | 808 / -30.24% | 264 |
| LADDER_B(scanner) | B | n=234 win  14.5% avg  -57.86% med  -77.93% | -79.93 | 608 / -103.00% | 329 |
| LADDER_R(scanner) | R | n=198 win   2.5% avg  -73.72% med  -87.52% | -89.52 | 822 / -73.00% | 247 |
| QT20_S12 | A | n=112 win  42.9% avg  -25.91% med  -20.24% | -22.24 | 389 / -41.48% | 133 |
| QT20_S12 | B | n=150 win  49.3% avg  -22.14% med  -17.02% | -19.02 | 304 / -85.03% | 102 |
| TP30_S15_T30 | A | n=103 win  40.8% avg  -26.44% med  -22.84% | -24.84 | 388 / -47.09% | 131 |
| TP30_S15_T30 | B | n=136 win  47.1% avg  -22.31% med  -20.59% | -22.59 | 297 / -95.72% | 99 |
| TP50_S25 | A | n= 79 win  31.6% avg  -35.05% med  -46.17% | -48.17 | 387 / -87.75% | 146 |
| TP50_S25 | B | n=100 win  36.0% avg  -30.98% med  -43.52% | -45.52 | 292 / -101.60% | 117 |

## 2. Learning-book strategies (clean closed)

- A-FULLPASS: n= 11 win  36.4% avg   -9.74% med   -3.21%
- A-FULLPASS-F: n=  5 win  20.0% avg   -1.49% med   -3.21%
- A-FULLPASS-V4: n=  1 win 100.0% avg  +27.00% med  +27.00%
- A-NEARMISS: n= 14 win  14.3% avg  -27.45% med  -26.79%
- A-NEARMISS-F: n=  6 win   0.0% avg  -46.79% med  -53.05%
- A-NEARMISS-V4: n=  8 win  37.5% avg  -11.61% med  -25.99%
- B-SHADOW: n=  7 win   0.0% avg  -56.55% med  -49.88%

## 3. Flagged bucket + policy combos (clean n>=30, median>0 and avg>0)

- **HOLD15 lane B | clone=not_clone**: n= 44 win  61.4% avg   +9.25% med   +6.54%; halves median (14.49, 6.54); ROBUST; all rows n=117 med -71.04%
- **HOLD15 lane B | dex=pumpswap & clone=not_clone**: n= 44 win  61.4% avg   +9.25% med   +6.54%; halves median (14.49, 6.54); ROBUST; all rows n=114 med -79.00%
- **HOLD15 lane B | clone=not_clone & repeat_veto=no_tag**: n= 44 win  61.4% avg   +9.25% med   +6.54%; halves median (14.49, 6.54); ROBUST; all rows n=117 med -71.04%
- **HOLD15 lane A | liq_mcap=>=.50 & age_h=<1h**: n= 34 win  73.5% avg  +11.34% med   +3.28%; halves median (4.43, 2.63); ROBUST; all rows n=68 med -53.12%
- **HOLD15 lane B | liq_mcap=>=.50 & age_h=<1h**: n= 38 win  71.1% avg   +8.27% med   +3.28%; halves median (4.43, 2.63); ROBUST; all rows n=88 med -103.00%
- **HOLD15 lane B | age_h=<1h & source=gt_trend**: n= 57 win  63.2% avg   +6.52% med   +3.08%; halves median (3.29, 3.08); ROBUST; all rows n=140 med -100.56%
- **HOLD15 lane B | vol5m_share_1h=<.10**: n= 35 win  71.4% avg   +0.40% med   +2.81%; halves median (5.06, 1.9); ROBUST; all rows n=79 med -71.04%
- **HOLD15 lane B | vol5m_share_1h=<.10 & dex=pumpswap**: n= 35 win  71.4% avg   +0.40% med   +2.81%; halves median (5.06, 1.9); ROBUST; all rows n=78 med -77.76%
- **HOLD15 lane B | vol5m_share_1h=<.10 & repeat_veto=no_tag**: n= 35 win  71.4% avg   +0.40% med   +2.81%; halves median (5.06, 1.9); ROBUST; all rows n=79 med -71.04%
- **HOLD15 lane B | liq_mcap=>=.50 & dex=pumpswap**: n= 68 win  72.1% avg   +3.49% med   +2.74%; halves median (4.74, 1.93); ROBUST; all rows n=155 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50 & source=gt_trend**: n= 60 win  68.3% avg   +1.78% med   +2.74%; halves median (4.07, 1.83); ROBUST; all rows n=130 med -102.97%
- **HOLD15 lane B | dex=pumpswap & source=gt_trend**: n= 82 win  63.4% avg   +2.40% med   +2.74%; halves median (4.43, 1.85); ROBUST; all rows n=199 med -99.55%
- **HOLD15 lane A | liq_mcap=>=.50 & source=gt_trend**: n= 55 win  69.1% avg   +0.25% med   +2.67%; halves median (2.88, 2.24); ROBUST; all rows n=121 med -102.93%
- **HOLD15 lane A | liq_mcap=>=.50 & clone=clone**: n= 47 win  74.5% avg   +1.75% med   +2.67%; halves median (3.71, 2.46); ROBUST; all rows n=110 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50**: n= 69 win  71.0% avg   +1.95% med   +2.67%; halves median (4.07, 2.01); ROBUST; all rows n=156 med -103.00%
- **HOLD15 lane B | source=gt_trend**: n= 83 win  62.7% avg   +1.13% med   +2.67%; halves median (4.43, 2.06); ROBUST; all rows n=201 med -99.55%
- **HOLD15 lane B | liq_mcap=>=.50 & filter_pass=F_block**: n= 69 win  71.0% avg   +1.95% med   +2.67%; halves median (4.07, 2.01); ROBUST; all rows n=156 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50 & repeat_veto=no_tag**: n= 69 win  71.0% avg   +1.95% med   +2.67%; halves median (4.07, 2.01); ROBUST; all rows n=156 med -103.00%
- **HOLD15 lane B | source=gt_trend & repeat_veto=no_tag**: n= 83 win  62.7% avg   +1.13% med   +2.67%; halves median (4.43, 2.06); ROBUST; all rows n=201 med -99.55%
- **HOLD15 lane B | liq_mcap=>=.50 & clone=clone**: n= 51 win  70.6% avg   +2.34% med   +2.63%; halves median (4.43, 2.14); ROBUST; all rows n=115 med -103.00%
- **HOLD15 lane B | age_h=<1h & filter_pass=F_block**: n= 61 win  59.0% avg   +3.71% med   +2.63%; halves median (1.33, 2.63); ROBUST; all rows n=141 med -93.30%
- **HOLD15 lane B | dex=pumpswap**: n=114 win  61.4% avg   +2.69% med   +2.54%; halves median (2.88, 2.35); ROBUST; all rows n=281 med -88.47%
- **HOLD15 lane B | dex=pumpswap & repeat_veto=no_tag**: n=114 win  61.4% avg   +2.69% med   +2.54%; halves median (2.88, 2.35); ROBUST; all rows n=281 med -88.47%
- **HOLD15 lane B | repeat_veto=no_tag**: n=115 win  60.9% avg   +1.77% med   +2.46%; halves median (2.81, 2.41); ROBUST; all rows n=285 med -87.31%
- **HOLD15 lane B | dex=pumpswap & filter_pass=F_block**: n= 93 win  63.4% avg   +0.70% med   +2.46%; halves median (3.29, 2.01); ROBUST; all rows n=219 med -97.49%
- **HOLD15 lane B | vol5m_share_1h=.10-.20**: n= 35 win  62.9% avg   +0.40% med   +2.42%; halves median (2.46, 1.75); ROBUST; all rows n=117 med -100.98%
- **HOLD15 lane B | vol5m_share_1h=.10-.20 & dex=pumpswap**: n= 35 win  62.9% avg   +0.40% med   +2.42%; halves median (2.46, 1.75); ROBUST; all rows n=116 med -101.00%
- **HOLD15 lane B | vol5m_share_1h=.10-.20 & repeat_veto=no_tag**: n= 35 win  62.9% avg   +0.40% med   +2.42%; halves median (2.46, 1.75); ROBUST; all rows n=117 med -100.98%
- **HOLD15 lane B | hour_et=12-18**: n= 35 win  60.0% avg  +10.49% med   +2.01%; halves median (0.27, 2.46); ROBUST; all rows n=64 med -4.73%
- **HOLD15 lane B | p1h_pct=50-100**: n= 30 win  56.7% avg   +9.71% med   +4.19%; halves median (-2.32, 8.51); not robust (one half <= 0); all rows n=60 med -32.95%
- **HOLD15 lane B | p1h_pct=50-100 & dex=pumpswap**: n= 30 win  56.7% avg   +9.71% med   +4.19%; halves median (-2.32, 8.51); not robust (one half <= 0); all rows n=59 med -30.57%
- **HOLD15 lane B | p1h_pct=50-100 & repeat_veto=no_tag**: n= 30 win  56.7% avg   +9.71% med   +4.19%; halves median (-2.32, 8.51); not robust (one half <= 0); all rows n=60 med -32.95%
- **HOLD15 lane B | age_h=<1h & dex=pumpswap**: n= 75 win  60.0% avg   +7.74% med   +3.08%; halves median (-3.0, 5.34); not robust (one half <= 0); all rows n=187 med -85.82%
- **HOLD15 lane B | age_h=<1h**: n= 76 win  59.2% avg   +6.29% med   +2.98%; halves median (-1.9, 5.09); not robust (one half <= 0); all rows n=189 med -85.82%
- **HOLD15 lane B | age_h=<1h & repeat_veto=no_tag**: n= 76 win  59.2% avg   +6.29% med   +2.98%; halves median (-1.9, 5.09); not robust (one half <= 0); all rows n=189 med -85.82%
- **HOLD15 lane A | vol5m_share_1h=.20-.35**: n= 31 win  51.6% avg   +6.26% med   +1.82%; halves median (-0.8, 4.71); not robust (one half <= 0); all rows n=77 med -3.39%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & repeat_veto=no_tag**: n= 31 win  51.6% avg   +6.26% med   +1.82%; halves median (-0.8, 4.71); not robust (one half <= 0); all rows n=77 med -3.39%

## 4. Best candidates (clean n>=30, ranked by median; single features and pairs)

By median (beware: a near-zero median with a very negative average = many flat trades plus a rug tail):
- TP30_S15_T30 lane B | mcap=<50k: n= 30 win  73.3% avg   -2.10% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50: n= 41 win  70.7% avg  -12.65% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | vol5m=<25k: n= 34 win  52.9% avg   -5.71% med  +27.00%; halves median (-20.48, 27.0)
- TP30_S15_T30 lane B | vol5m=25-50k: n= 38 win  52.6% avg  -11.98% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | p1h_pct=>=200: n= 42 win  54.8% avg  -13.23% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & repeat_veto=no_tag: n= 30 win  73.3% avg   -2.10% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & age_h=<1h: n= 32 win  75.0% avg   -6.75% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & dex=pumpswap: n= 40 win  72.5% avg  -10.39% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & source=gt_trend: n= 39 win  69.2% avg  -14.03% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & filter_pass=F_block: n= 41 win  70.7% avg  -12.65% med  +27.00%; halves median (27.0, 27.0)

By average (what the bankroll actually earns):
- HOLD15 lane B | liq_mcap=.20-.50: n= 36 win  47.2% avg  +13.55% med   -0.49%; halves median (-13.76, 12.79)
- HOLD15 lane B | liq_mcap=.20-.50 & dex=pumpswap: n= 36 win  47.2% avg  +13.55% med   -0.49%; halves median (-13.76, 12.79)
- HOLD15 lane B | liq_mcap=.20-.50 & repeat_veto=no_tag: n= 36 win  47.2% avg  +13.55% med   -0.49%; halves median (-13.76, 12.79)
- HOLD15 lane A | liq_mcap=>=.50 & age_h=<1h: n= 34 win  73.5% avg  +11.34% med   +3.28%; halves median (4.43, 2.63)
- HOLD15 lane B | hour_et=12-18: n= 35 win  60.0% avg  +10.49% med   +2.01%; halves median (0.27, 2.46)
- HOLD15 lane B | p1h_pct=50-100: n= 30 win  56.7% avg   +9.71% med   +4.19%; halves median (-2.32, 8.51)
- HOLD15 lane B | p1h_pct=50-100 & dex=pumpswap: n= 30 win  56.7% avg   +9.71% med   +4.19%; halves median (-2.32, 8.51)
- HOLD15 lane B | p1h_pct=50-100 & repeat_veto=no_tag: n= 30 win  56.7% avg   +9.71% med   +4.19%; halves median (-2.32, 8.51)
- HOLD15 lane B | clone=not_clone: n= 44 win  61.4% avg   +9.25% med   +6.54%; halves median (14.49, 6.54)
- HOLD15 lane B | dex=pumpswap & clone=not_clone: n= 44 win  61.4% avg   +9.25% med   +6.54%; halves median (14.49, 6.54)

## 5. Single-feature buckets for the lane A ladder (clean, n>=10)

- mcap: >=5M: n=67 med -3.1% avg -4.3%; 1-5M: n=37 med -6.9% avg -13.6%; 250k-1M: n=52 med -25.2% avg -27.0%; 100-250k: n=61 med -29.9% avg -37.3%; 50-100k: n=125 med -30.0% avg -38.4%; <50k: n=37 med -48.5% avg -42.9%
- liq: >=150k: n=110 med -3.1% avg -8.4%; 60-150k: n=127 med -7.2% avg -32.9%; 20-30k: n=42 med -32.7% avg -36.1%; 30-60k: n=48 med -37.1% avg -45.6%; <20k: n=52 med -45.4% avg -39.4%
- liq_mcap: >=.50: n=118 med -2.9% avg -38.4%; <.05: n=32 med -3.7% avg -5.8%; .05-.10: n=38 med -7.0% avg -15.7%; .10-.20: n=83 med -16.6% avg -24.3%; .20-.50: n=108 med -30.5% avg -32.6%
- vol5m: >=250k: n=102 med -2.2% avg -32.8%; 50-100k: n=81 med -8.8% avg -21.7%; 25-50k: n=142 med -14.1% avg -20.5%; 100-250k: n=54 med -46.1% avg -52.7%
- vol1h_liq: <2: n=99 med -3.3% avg -6.7%; >=20: n=110 med -4.9% avg -38.8%; 10-20: n=70 med -29.0% avg -36.4%; 2-5: n=54 med -29.8% avg -32.1%; 5-10: n=46 med -35.9% avg -35.8%
- vol5m_share_1h: <.10: n=94 med -5.6% avg -26.4%; .10-.20: n=120 med -9.0% avg -31.7%; .20-.35: n=68 med -16.1% avg -31.3%; >=.35: n=97 med -25.7% avg -25.1%
- p1h_pct: 0-25: n=112 med -3.2% avg -19.8%; <0: n=66 med -4.3% avg -11.4%; 50-100: n=75 med -26.7% avg -32.2%; 25-50: n=44 med -30.6% avg -40.6%; 100-200: n=82 med -34.0% avg -45.0%
- age_h: >=7d: n=93 med -3.3% avg -4.6%; 1-7d: n=12 med -14.2% avg -21.2%; 2-6h: n=26 med -16.3% avg -31.4%; 6-24h: n=27 med -22.8% avg -24.8%; 1-2h: n=56 med -26.2% avg -39.8%; <1h: n=165 med -35.9% avg -39.1%
- hour_et: 00-06: n=74 med -7.1% avg -31.9%; 06-12: n=102 med -8.8% avg -20.9%; 12-18: n=92 med -18.0% avg -28.5%; 18-24: n=111 med -26.2% avg -33.7%
- dex: meteora: n=13 med -3.1% avg -3.9%; raydium-clmm: n=31 med -3.2% avg -3.3%; raydium: n=17 med -6.5% avg -6.9%; pumpswap: n=312 med -26.2% avg -33.3%
- source: gt_vol24: n=42 med -3.0% avg -25.1%; gt_trend: n=269 med -7.6% avg -28.7%; ds_profiles: n=58 med -37.0% avg -30.0%
- clone: not_clone: n=184 med -7.0% avg -21.4%; clone: n=195 med -25.8% avg -35.5%
- filter_pass: F_pass: n=148 med -6.4% avg -15.9%; F_block: n=231 med -26.2% avg -36.8%
- repeat_veto: repeat: n=91 med -8.7% avg -25.1%; no_tag: n=288 med -14.6% avg -29.8%

## 6. Artifacts excluded

- NM1795015235-9hjBLB-A DCTY A-nearmiss net 5190.3% peak 21738.35% max_hold_24h
- NM1795122334-B34nXK-B FIONA B-shadow net 501.9% peak 2553.44% trail_stop
- NM1795122334-B34nXK-R FIONA R-band net 678.86% peak 2553.44% trail_stop
- NM1795490685-3cL47o-A GROKIA A-nearmiss net 225.31% peak 3384.21% trail_stop
- NM1795490685-3cL47o-B GROKIA B-shadow net 225.31% peak 3384.21% trail_stop
- NM1795490685-3cL47o-R GROKIA R-band net 310.07% peak 3384.21% trail_stop
- NM1796857530-3TGn9f-R Starknet R-band net 27.0% peak 602773873.27% liq_drained_rug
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

## 7. Notes for the 9 PM review

- Make at most one change. Prefer: (a) add a separately tracked paper variant for a ROBUST flagged combo; (b) otherwise leave entries alone and watch exits.csv fill in.
- Exit-policy comparisons are only valid within exits.csv (same entries, same path). The scanner ladders in section 1 are a different, larger sample.
- Gate for anything real is unchanged: 30+ clean closed, positive avg AND median, plus explicit human sign-off.
