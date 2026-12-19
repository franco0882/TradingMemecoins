# Learning-book analysis (2026-12-18 20:30 EST)

Paper only. All nets are after the 3% fee and 2% stop slippage. Judge on CLEAN rows (no >10 min scanner gap while open). Flag rule: clean n>=30, median>0 AND average>0. ROBUST = both chronological halves also median>0. Bucket edges were chosen before looking; with ~100 buckets tested, expect a few false positives, so a flag is a candidate for a separate paper variant, never a live change.

Data: 2447 closed scanner rows (845 clean, 33 artifacts excluded), 6250 exit-policy results (1596 clean), 196 closed learning trades (52 clean), 920 scanner runs.

## 1. Exit policies (clean)

| policy | lane | clean: n / win% / avg / median | stress med (-2%) | all rows: n / median | rugs |
|---|---|---|---|---|---|
| BE15_TR25 | A | n= 68 win   4.4% avg  -61.06% med  -64.68% | -66.68 | 442 / -87.09% | 161 |
| BE15_TR25 | B | n= 82 win   6.1% avg  -60.50% med  -53.90% | -55.9 | 325 / -101.65% | 131 |
| HALF20_RUN | A | n= 75 win   6.7% avg  -54.60% med  -46.17% | -48.17 | 442 / -54.45% | 165 |
| HALF20_RUN | B | n= 89 win   5.6% avg  -55.41% med  -47.37% | -49.37 | 329 / -100.73% | 137 |
| HOLD15 | A | n=141 win  48.9% avg   -8.82% med   -0.80% | -2.8 | 457 / -9.79% | 121 |
| HOLD15 | B | n=121 win  61.2% avg   +1.08% med   +2.46% | 0.46 | 330 / -81.88% | 93 |
| HOLD60 | A | n= 17 win   0.0% avg -103.00% med -103.00% | -105.0 | 411 / -99.03% | 161 |
| HOLD60 | B | n= 14 win   0.0% avg -103.00% med -103.00% | -105.0 | 274 / -102.10% | 124 |
| LADDER_A | A | n=138 win  31.9% avg  -28.71% med   -5.94% | -7.94 | 468 / -45.91% | 143 |
| LADDER_A | B | n=124 win  29.8% avg  -39.48% med  -31.20% | -33.2 | 353 / -88.32% | 120 |
| LADDER_A(scanner) | A | n=394 win  21.6% avg  -28.90% med  -13.38% | -15.38 | 879 / -30.23% | 293 |
| LADDER_B(scanner) | B | n=240 win  14.2% avg  -58.53% med  -81.41% | -83.41 | 664 / -103.00% | 366 |
| LADDER_R(scanner) | R | n=211 win   2.4% avg  -74.18% med  -86.81% | -88.81 | 895 / -73.00% | 267 |
| QT20_S12 | A | n=119 win  42.9% avg  -26.54% med  -20.41% | -22.41 | 455 / -33.32% | 146 |
| QT20_S12 | B | n=161 win  47.8% avg  -22.61% med  -17.30% | -19.3 | 351 / -78.53% | 113 |
| TP30_S15_T30 | A | n=109 win  40.4% avg  -27.31% med  -22.84% | -24.84 | 454 / -34.74% | 144 |
| TP30_S15_T30 | B | n=147 win  45.6% avg  -22.69% med  -21.11% | -23.11 | 344 / -89.64% | 110 |
| TP50_S25 | A | n= 84 win  31.0% avg  -36.15% med  -46.42% | -48.42 | 453 / -75.58% | 159 |
| TP50_S25 | B | n=107 win  35.5% avg  -31.02% med  -42.35% | -44.35 | 338 / -101.22% | 128 |

## 2. Learning-book strategies (clean closed)

- A-FULLPASS: n= 11 win  36.4% avg   -9.74% med   -3.21%
- A-FULLPASS-F: n=  5 win  20.0% avg   -1.49% med   -3.21%
- A-FULLPASS-V4: n=  1 win 100.0% avg  +27.00% med  +27.00%
- A-NEARMISS: n= 14 win  14.3% avg  -27.45% med  -26.79%
- A-NEARMISS-F: n=  6 win   0.0% avg  -46.79% med  -53.05%
- A-NEARMISS-V4: n=  8 win  37.5% avg  -11.61% med  -25.99%
- B-SHADOW: n=  7 win   0.0% avg  -56.55% med  -49.88%

## 3. Flagged bucket + policy combos (clean n>=30, median>0 and avg>0)

- **TP30_S15_T30 lane B | mcap=<50k & dex=pumpswap**: n= 30 win  73.3% avg   +0.37% med  +27.00%; halves median (27.0, 27.0); ROBUST; all rows n=61 med +27.00%
- **HOLD15 lane B | clone=not_clone**: n= 47 win  59.6% avg   +6.91% med   +5.47%; halves median (2.81, 5.56); ROBUST; all rows n=128 med -73.45%
- **HOLD15 lane B | dex=pumpswap & clone=not_clone**: n= 47 win  59.6% avg   +6.91% med   +5.47%; halves median (2.81, 5.56); ROBUST; all rows n=123 med -83.23%
- **HOLD15 lane B | clone=not_clone & repeat_veto=no_tag**: n= 47 win  59.6% avg   +6.91% med   +5.47%; halves median (2.81, 5.56); ROBUST; all rows n=128 med -73.45%
- **HOLD15 lane B | liq_mcap=>=.50 & age_h=<1h**: n= 40 win  72.5% avg   +8.08% med   +3.28%; halves median (4.92, 2.63); ROBUST; all rows n=96 med -102.97%
- **HOLD15 lane A | liq_mcap=>=.50 & age_h=<1h**: n= 37 win  73.0% avg  +10.42% med   +3.08%; halves median (4.07, 2.63); ROBUST; all rows n=74 med -55.85%
- **HOLD15 lane B | age_h=<1h & source=gt_trend**: n= 60 win  63.3% avg   +5.35% med   +2.98%; halves median (3.29, 2.85); ROBUST; all rows n=154 med -99.07%
- **HOLD15 lane B | liq_mcap=>=.50 & dex=pumpswap**: n= 72 win  73.6% avg   +3.50% med   +2.74%; halves median (4.07, 2.46); ROBUST; all rows n=183 med -100.48%
- **HOLD15 lane B | liq_mcap=>=.50 & source=gt_trend**: n= 64 win  70.3% avg   +1.91% med   +2.74%; halves median (3.59, 2.24); ROBUST; all rows n=157 med -17.64%
- **HOLD15 lane B | liq_mcap=>=.50**: n= 73 win  72.6% avg   +2.05% med   +2.67%; halves median (4.07, 2.28); ROBUST; all rows n=185 med -100.48%
- **HOLD15 lane B | liq_mcap=>=.50 & filter_pass=F_block**: n= 73 win  72.6% avg   +2.05% med   +2.67%; halves median (4.07, 2.28); ROBUST; all rows n=185 med -100.48%
- **HOLD15 lane B | liq_mcap=>=.50 & repeat_veto=no_tag**: n= 73 win  72.6% avg   +2.05% med   +2.67%; halves median (4.07, 2.28); ROBUST; all rows n=185 med -100.48%
- **HOLD15 lane B | dex=pumpswap & source=gt_trend**: n= 88 win  63.6% avg   +1.41% med   +2.65%; halves median (3.59, 1.83); ROBUST; all rows n=235 med -87.31%
- **HOLD15 lane A | liq_mcap=>=.50 & source=gt_trend**: n= 61 win  68.9% avg   +0.29% med   +2.63%; halves median (2.84, 1.85); ROBUST; all rows n=153 med -24.47%
- **HOLD15 lane A | liq_mcap=>=.50 & clone=clone**: n= 51 win  74.5% avg   +1.76% med   +2.63%; halves median (2.88, 2.63); ROBUST; all rows n=137 med -101.56%
- **HOLD15 lane B | source=gt_trend**: n= 89 win  62.9% avg   +0.24% med   +2.63%; halves median (3.59, 1.82); ROBUST; all rows n=239 med -86.16%
- **HOLD15 lane B | liq_mcap=>=.50 & clone=clone**: n= 54 win  72.2% avg   +2.39% med   +2.63%; halves median (3.71, 2.28); ROBUST; all rows n=139 med -99.55%
- **HOLD15 lane B | age_h=<1h & filter_pass=F_block**: n= 63 win  60.3% avg   +3.74% med   +2.63%; halves median (2.88, 2.63); ROBUST; all rows n=155 med -93.30%
- **HOLD15 lane B | dex=pumpswap & filter_pass=F_block**: n= 97 win  64.9% avg   +0.83% med   +2.63%; halves median (3.29, 2.01); ROBUST; all rows n=257 med -91.49%
- **HOLD15 lane B | source=gt_trend & repeat_veto=no_tag**: n= 89 win  62.9% avg   +0.24% med   +2.63%; halves median (3.59, 1.82); ROBUST; all rows n=239 med -86.16%
- **HOLD15 lane B | dex=pumpswap**: n=120 win  61.7% avg   +1.95% med   +2.54%; halves median (2.84, 2.14); ROBUST; all rows n=324 med -85.99%
- **HOLD15 lane B | dex=pumpswap & repeat_veto=no_tag**: n=120 win  61.7% avg   +1.95% med   +2.54%; halves median (2.84, 2.14); ROBUST; all rows n=324 med -85.99%
- **HOLD15 lane B | repeat_veto=no_tag**: n=121 win  61.2% avg   +1.08% med   +2.46%; halves median (2.84, 2.28); ROBUST; all rows n=330 med -81.88%
- **HOLD15 lane B | vol5m_share_1h=.10-.20**: n= 35 win  62.9% avg   +0.40% med   +2.42%; halves median (2.46, 1.75); ROBUST; all rows n=130 med -100.90%
- **HOLD15 lane B | vol5m_share_1h=.10-.20 & dex=pumpswap**: n= 35 win  62.9% avg   +0.40% med   +2.42%; halves median (2.46, 1.75); ROBUST; all rows n=128 med -100.94%
- **HOLD15 lane B | vol5m_share_1h=.10-.20 & repeat_veto=no_tag**: n= 35 win  62.9% avg   +0.40% med   +2.42%; halves median (2.46, 1.75); ROBUST; all rows n=130 med -100.90%
- **HOLD15 lane B | hour_et=12-18**: n= 38 win  57.9% avg   +7.36% med   +1.58%; halves median (2.01, 1.51); ROBUST; all rows n=86 med -3.80%
- **HOLD15 lane B | p1h_pct=50-100**: n= 30 win  56.7% avg   +9.71% med   +4.19%; halves median (-2.32, 8.51); not robust (one half <= 0); all rows n=64 med -36.20%
- **HOLD15 lane B | p1h_pct=50-100 & dex=pumpswap**: n= 30 win  56.7% avg   +9.71% med   +4.19%; halves median (-2.32, 8.51); not robust (one half <= 0); all rows n=63 med -35.33%
- **HOLD15 lane B | p1h_pct=50-100 & repeat_veto=no_tag**: n= 30 win  56.7% avg   +9.71% med   +4.19%; halves median (-2.32, 8.51); not robust (one half <= 0); all rows n=64 med -36.20%
- **HOLD15 lane B | age_h=<1h & dex=pumpswap**: n= 78 win  60.3% avg   +6.79% med   +2.98%; halves median (-0.8, 4.91); not robust (one half <= 0); all rows n=203 med -85.82%
- **HOLD15 lane B | age_h=<1h**: n= 79 win  59.5% avg   +5.40% med   +2.88%; halves median (-0.8, 4.19); not robust (one half <= 0); all rows n=207 med -83.23%
- **HOLD15 lane B | age_h=<1h & repeat_veto=no_tag**: n= 79 win  59.5% avg   +5.40% med   +2.88%; halves median (-0.8, 4.19); not robust (one half <= 0); all rows n=207 med -83.23%
- **HOLD15 lane A | vol5m_share_1h=.20-.35**: n= 34 win  50.0% avg   +7.14% med   +0.51%; halves median (2.88, -2.33); not robust (one half <= 0); all rows n=84 med -3.50%
- **HOLD15 lane A | vol5m_share_1h=.20-.35 & repeat_veto=no_tag**: n= 34 win  50.0% avg   +7.14% med   +0.51%; halves median (2.88, -2.33); not robust (one half <= 0); all rows n=84 med -3.50%
- **HOLD15 lane A | p1h_pct=0-25 & source=gt_trend**: n= 33 win  51.5% avg   +1.63% med   +0.23%; halves median (-2.46, 1.66); not robust (one half <= 0); all rows n=137 med -3.29%

## 4. Best candidates (clean n>=30, ranked by median; single features and pairs)

By median (beware: a near-zero median with a very negative average = many flat trades plus a rug tail):
- TP30_S15_T30 lane B | mcap=<50k: n= 31 win  71.0% avg   -2.97% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50: n= 41 win  70.7% avg  -12.65% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | p1h_pct=>=200: n= 45 win  53.3% avg  -12.90% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & dex=pumpswap: n= 30 win  73.3% avg   +0.37% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & repeat_veto=no_tag: n= 31 win  71.0% avg   -2.97% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & age_h=<1h: n= 32 win  75.0% avg   -6.75% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & dex=pumpswap: n= 40 win  72.5% avg  -10.39% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & source=gt_trend: n= 39 win  69.2% avg  -14.03% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & filter_pass=F_block: n= 41 win  70.7% avg  -12.65% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & repeat_veto=no_tag: n= 41 win  70.7% avg  -12.65% med  +27.00%; halves median (27.0, 27.0)

By average (what the bankroll actually earns):
- HOLD15 lane B | liq_mcap=.20-.50 & age_h=<1h: n= 30 win  46.7% avg  +16.24% med   -0.49%; halves median (-24.52, 8.51)
- HOLD15 lane B | liq_mcap=.20-.50: n= 38 win  44.7% avg  +10.53% med   -1.89%; halves median (-3.0, -0.78)
- HOLD15 lane B | liq_mcap=.20-.50 & dex=pumpswap: n= 38 win  44.7% avg  +10.53% med   -1.89%; halves median (-3.0, -0.78)
- HOLD15 lane B | liq_mcap=.20-.50 & repeat_veto=no_tag: n= 38 win  44.7% avg  +10.53% med   -1.89%; halves median (-3.0, -0.78)
- HOLD15 lane A | liq_mcap=>=.50 & age_h=<1h: n= 37 win  73.0% avg  +10.42% med   +3.08%; halves median (4.07, 2.63)
- HOLD15 lane B | p1h_pct=50-100: n= 30 win  56.7% avg   +9.71% med   +4.19%; halves median (-2.32, 8.51)
- HOLD15 lane B | p1h_pct=50-100 & dex=pumpswap: n= 30 win  56.7% avg   +9.71% med   +4.19%; halves median (-2.32, 8.51)
- HOLD15 lane B | p1h_pct=50-100 & repeat_veto=no_tag: n= 30 win  56.7% avg   +9.71% med   +4.19%; halves median (-2.32, 8.51)
- HOLD15 lane B | liq_mcap=>=.50 & age_h=<1h: n= 40 win  72.5% avg   +8.08% med   +3.28%; halves median (4.92, 2.63)
- HOLD15 lane B | hour_et=12-18: n= 38 win  57.9% avg   +7.36% med   +1.58%; halves median (2.01, 1.51)

## 5. Single-feature buckets for the lane A ladder (clean, n>=10)

- mcap: >=5M: n=68 med -3.2% avg -4.3%; 1-5M: n=39 med -6.2% avg -13.1%; 250k-1M: n=53 med -25.2% avg -28.1%; 100-250k: n=65 med -29.8% avg -37.0%; 50-100k: n=131 med -30.0% avg -38.9%; <50k: n=38 med -46.3% avg -42.0%
- liq: >=150k: n=115 med -3.0% avg -8.1%; 60-150k: n=132 med -7.1% avg -33.1%; 20-30k: n=43 med -34.1% avg -37.7%; 30-60k: n=50 med -37.1% avg -46.0%; <20k: n=54 med -45.4% avg -39.9%
- liq_mcap: >=.50: n=127 med -2.9% avg -37.3%; <.05: n=32 med -3.7% avg -5.8%; .05-.10: n=39 med -6.9% avg -15.4%; .10-.20: n=85 med -21.4% avg -25.9%; .20-.50: n=111 med -30.4% avg -32.9%
- vol5m: >=250k: n=104 med -1.5% avg -32.1%; 50-100k: n=84 med -9.8% avg -23.4%; 25-50k: n=147 med -14.0% avg -20.6%; 100-250k: n=59 med -46.0% avg -51.7%
- vol1h_liq: <2: n=102 med -3.3% avg -6.6%; >=20: n=113 med -7.3% avg -39.7%; 10-20: n=74 med -27.6% avg -34.6%; 2-5: n=55 med -29.7% avg -31.5%; 5-10: n=50 med -38.6% avg -38.6%
- vol5m_share_1h: <.10: n=102 med -5.6% avg -27.5%; .10-.20: n=121 med -8.8% avg -31.5%; .20-.35: n=70 med -15.0% avg -30.6%; >=.35: n=101 med -25.7% avg -26.1%
- p1h_pct: 0-25: n=120 med -3.2% avg -20.2%; <0: n=67 med -4.3% avg -12.5%; 50-100: n=76 med -26.8% avg -33.2%; 25-50: n=47 med -29.6% avg -38.4%; 100-200: n=84 med -34.0% avg -45.2%
- age_h: >=7d: n=96 med -3.3% avg -4.6%; 1-7d: n=12 med -14.2% avg -21.2%; 2-6h: n=28 med -16.3% avg -32.2%; 6-24h: n=27 med -22.8% avg -24.8%; 1-2h: n=61 med -26.2% avg -40.3%; <1h: n=170 med -35.0% avg -39.2%
- hour_et: 00-06: n=75 med -7.3% avg -32.9%; 06-12: n=108 med -7.8% avg -19.8%; 12-18: n=98 med -20.6% avg -30.0%; 18-24: n=113 med -26.2% avg -34.0%
- dex: meteora: n=16 med -3.0% avg -3.8%; raydium-clmm: n=31 med -3.2% avg -3.3%; raydium: n=17 med -6.5% avg -6.9%; pumpswap: n=324 med -26.2% avg -33.7%
- source: gt_vol24: n=45 med -3.0% avg -23.7%; gt_trend: n=281 med -8.4% avg -29.3%; ds_profiles: n=58 med -37.0% avg -30.0%
- clone: not_clone: n=194 med -7.1% avg -22.5%; clone: n=200 med -25.5% avg -35.1%
- filter_pass: F_pass: n=154 med -6.7% avg -17.4%; F_block: n=240 med -25.8% avg -36.3%
- repeat_veto: repeat: n=91 med -8.7% avg -25.1%; no_tag: n=303 med -14.0% avg -30.0%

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
