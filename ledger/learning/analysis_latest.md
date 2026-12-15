# Learning-book analysis (2026-12-14 22:28 EST)

Paper only. All nets are after the 3% fee and 2% stop slippage. Judge on CLEAN rows (no >10 min scanner gap while open). Flag rule: clean n>=30, median>0 AND average>0. ROBUST = both chronological halves also median>0. Bucket edges were chosen before looking; with ~100 buckets tested, expect a few false positives, so a flag is a candidate for a separate paper variant, never a live change.

Data: 2158 closed scanner rows (793 clean, 25 artifacts excluded), 4950 exit-policy results (1410 clean), 179 closed learning trades (50 clean), 852 scanner runs.

## 1. Exit policies (clean)

| policy | lane | clean: n / win% / avg / median | stress med (-2%) | all rows: n / median | rugs |
|---|---|---|---|---|---|
| BE15_TR25 | A | n= 60 win   5.0% avg  -62.35% med  -64.82% | -66.82 | 344 / -95.90% | 137 |
| BE15_TR25 | B | n= 74 win   6.8% avg  -61.91% med  -64.68% | -66.68 | 259 / -101.85% | 111 |
| HALF20_RUN | A | n= 65 win   6.2% avg  -56.50% med  -52.72% | -54.72 | 347 / -65.27% | 140 |
| HALF20_RUN | B | n= 77 win   5.2% avg  -58.19% med  -53.27% | -55.27 | 264 / -100.98% | 116 |
| HOLD15 | A | n=120 win  48.3% avg  -11.15% med   -1.08% | -3.08 | 361 / -20.50% | 105 |
| HOLD15 | B | n=110 win  59.1% avg   +0.99% med   +2.38% | 0.38 | 265 / -85.82% | 79 |
| HOLD60 | A | n= 17 win   0.0% avg -103.00% med -103.00% | -105.0 | 318 / -100.41% | 137 |
| HOLD60 | B | n= 14 win   0.0% avg -103.00% med -103.00% | -105.0 | 214 / -103.00% | 104 |
| LADDER_A | A | n=118 win  32.2% avg  -30.06% med   -6.91% | -8.91 | 371 / -47.00% | 124 |
| LADDER_A | B | n=111 win  27.9% avg  -40.93% med  -33.63% | -35.63 | 289 / -93.49% | 104 |
| LADDER_A(scanner) | A | n=370 win  21.4% avg  -28.54% med  -13.98% | -15.98 | 775 / -29.86% | 250 |
| LADDER_B(scanner) | B | n=233 win  14.6% avg  -57.66% med  -74.95% | -76.95 | 589 / -102.88% | 317 |
| LADDER_R(scanner) | R | n=190 win   2.6% avg  -73.06% med  -86.12% | -88.12 | 787 / -73.00% | 235 |
| QT20_S12 | A | n=103 win  42.7% avg  -27.68% med  -20.41% | -22.41 | 356 / -41.69% | 122 |
| QT20_S12 | B | n=143 win  49.7% avg  -22.94% med  -17.01% | -19.01 | 284 / -85.03% | 93 |
| TP30_S15_T30 | A | n= 95 win  41.1% avg  -28.25% med  -24.89% | -26.89 | 355 / -46.17% | 120 |
| TP30_S15_T30 | B | n=131 win  47.3% avg  -23.00% med  -20.48% | -22.48 | 278 / -92.00% | 90 |
| TP50_S25 | A | n= 74 win  31.1% avg  -37.20% med  -50.58% | -52.58 | 354 / -88.03% | 135 |
| TP50_S25 | B | n= 98 win  35.7% avg  -31.78% med  -45.36% | -47.36 | 273 / -101.60% | 108 |

## 2. Learning-book strategies (clean closed)

- A-FULLPASS: n= 11 win  36.4% avg   -9.74% med   -3.21%
- A-FULLPASS-F: n=  5 win  20.0% avg   -1.49% med   -3.21%
- A-FULLPASS-V4: n=  1 win 100.0% avg  +27.00% med  +27.00%
- A-NEARMISS: n= 14 win  14.3% avg  -27.45% med  -26.79%
- A-NEARMISS-F: n=  6 win   0.0% avg  -46.79% med  -53.05%
- A-NEARMISS-V4: n=  6 win  33.3% avg  -15.51% med  -29.61%
- B-SHADOW: n=  7 win   0.0% avg  -56.55% med  -49.88%

## 3. Flagged bucket + policy combos (clean n>=30, median>0 and avg>0)

- **HOLD15 lane B | clone=not_clone**: n= 41 win  58.5% avg   +8.39% med   +5.47%; halves median (14.49, 5.47); ROBUST; all rows n=108 med -79.00%
- **HOLD15 lane B | dex=pumpswap & clone=not_clone**: n= 41 win  58.5% avg   +8.39% med   +5.47%; halves median (14.49, 5.47); ROBUST; all rows n=106 med -84.53%
- **HOLD15 lane B | clone=not_clone & repeat_veto=no_tag**: n= 41 win  58.5% avg   +8.39% med   +5.47%; halves median (14.49, 5.47); ROBUST; all rows n=108 med -79.00%
- **HOLD15 lane A | liq_mcap=>=.50 & age_h=<1h**: n= 31 win  71.0% avg  +11.72% med   +3.08%; halves median (3.71, 2.85); ROBUST; all rows n=62 med -53.12%
- **HOLD15 lane B | liq_mcap=>=.50 & age_h=<1h**: n= 35 win  68.6% avg   +8.34% med   +3.08%; halves median (4.43, 2.54); ROBUST; all rows n=82 med -103.00%
- **HOLD15 lane B | age_h=<1h & source=gt_trend**: n= 53 win  60.4% avg   +6.08% med   +2.88%; halves median (1.04, 3.08); ROBUST; all rows n=129 med -101.07%
- **HOLD15 lane B | vol5m_share_1h=<.10**: n= 35 win  71.4% avg   +0.40% med   +2.81%; halves median (5.06, 1.9); ROBUST; all rows n=74 med -32.04%
- **HOLD15 lane B | vol5m_share_1h=<.10 & dex=pumpswap**: n= 35 win  71.4% avg   +0.40% med   +2.81%; halves median (5.06, 1.9); ROBUST; all rows n=74 med -32.04%
- **HOLD15 lane B | vol5m_share_1h=<.10 & repeat_veto=no_tag**: n= 35 win  71.4% avg   +0.40% med   +2.81%; halves median (5.06, 1.9); ROBUST; all rows n=74 med -32.04%
- **HOLD15 lane B | liq_mcap=>=.50 & dex=pumpswap**: n= 65 win  70.8% avg   +3.31% med   +2.67%; halves median (4.74, 2.01); ROBUST; all rows n=144 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50 & source=gt_trend**: n= 57 win  66.7% avg   +1.49% med   +2.67%; halves median (4.81, 1.82); ROBUST; all rows n=121 med -102.93%
- **HOLD15 lane A | liq_mcap=>=.50 & clone=clone**: n= 46 win  73.9% avg   +1.68% med   +2.65%; halves median (3.71, 2.28); ROBUST; all rows n=102 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50**: n= 66 win  69.7% avg   +1.70% med   +2.65%; halves median (4.43, 2.01); ROBUST; all rows n=145 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50 & filter_pass=F_block**: n= 66 win  69.7% avg   +1.70% med   +2.65%; halves median (4.43, 2.01); ROBUST; all rows n=145 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50 & repeat_veto=no_tag**: n= 66 win  69.7% avg   +1.70% med   +2.65%; halves median (4.43, 2.01); ROBUST; all rows n=145 med -103.00%
- **HOLD15 lane B | dex=pumpswap & source=gt_trend**: n= 78 win  61.5% avg   +1.89% med   +2.65%; halves median (4.43, 1.82); ROBUST; all rows n=185 med -98.87%
- **HOLD15 lane B | source=gt_trend**: n= 79 win  60.8% avg   +0.57% med   +2.63%; halves median (4.43, 2.05); ROBUST; all rows n=186 med -99.30%
- **HOLD15 lane B | source=gt_trend & repeat_veto=no_tag**: n= 79 win  60.8% avg   +0.57% med   +2.63%; halves median (4.43, 2.05); ROBUST; all rows n=186 med -99.30%
- **HOLD15 lane B | liq_mcap=>=.50 & clone=clone**: n= 50 win  70.0% avg   +2.29% med   +2.54%; halves median (4.43, 2.01); ROBUST; all rows n=109 med -103.00%
- **HOLD15 lane B | dex=pumpswap**: n=109 win  59.6% avg   +1.94% med   +2.42%; halves median (2.62, 2.35); ROBUST; all rows n=262 med -86.56%
- **HOLD15 lane B | dex=pumpswap & filter_pass=F_block**: n= 89 win  61.8% avg   +0.18% med   +2.42%; halves median (3.29, 2.01); ROBUST; all rows n=203 med -90.26%
- **HOLD15 lane B | dex=pumpswap & repeat_veto=no_tag**: n=109 win  59.6% avg   +1.94% med   +2.42%; halves median (2.62, 2.35); ROBUST; all rows n=262 med -86.56%
- **HOLD15 lane B | repeat_veto=no_tag**: n=110 win  59.1% avg   +0.99% med   +2.38%; halves median (2.81, 2.28); ROBUST; all rows n=265 med -85.82%
- **HOLD15 lane B | hour_et=12-18**: n= 34 win  58.8% avg   +9.45% med   +1.83%; halves median (0.27, 2.28); ROBUST; all rows n=60 med -11.03%
- **HOLD15 lane B | age_h=<1h & dex=pumpswap**: n= 70 win  57.1% avg   +6.94% med   +2.75%; halves median (-0.8, 3.47); not robust (one half <= 0); all rows n=173 med -88.47%
- **HOLD15 lane B | age_h=<1h**: n= 71 win  56.3% avg   +5.39% med   +2.63%; halves median (-0.8, 3.28); not robust (one half <= 0); all rows n=175 med -88.47%
- **HOLD15 lane B | age_h=<1h & repeat_veto=no_tag**: n= 71 win  56.3% avg   +5.39% med   +2.63%; halves median (-0.8, 3.28); not robust (one half <= 0); all rows n=175 med -88.47%
- **HOLD15 lane B | age_h=<1h & filter_pass=F_block**: n= 57 win  56.1% avg   +3.11% med   +2.46%; halves median (-0.51, 2.63); not robust (one half <= 0); all rows n=130 med -92.39%

## 4. Best candidates (clean n>=30, ranked by median; single features and pairs)

By median (beware: a near-zero median with a very negative average = many flat trades plus a rug tail):
- TP30_S15_T30 lane B | mcap=<50k: n= 30 win  73.3% avg   -2.10% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50: n= 41 win  70.7% avg  -12.65% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | vol5m=<25k: n= 33 win  54.5% avg   -5.15% med  +27.00%; halves median (-20.23, 27.0)
- TP30_S15_T30 lane B | vol5m=25-50k: n= 37 win  51.4% avg  -13.03% med  +27.00%; halves median (27.0, -22.43)
- TP30_S15_T30 lane B | p1h_pct=>=200: n= 41 win  53.7% avg  -14.21% med  +27.00%; halves median (27.0, -20.82)
- TP30_S15_T30 lane B | p1h_pct=100-200: n= 31 win  51.6% avg  -20.35% med  +27.00%; halves median (27.0, -37.74)
- TP30_S15_T30 lane B | mcap=<50k & repeat_veto=no_tag: n= 30 win  73.3% avg   -2.10% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & age_h=<1h: n= 32 win  75.0% avg   -6.75% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & dex=pumpswap: n= 40 win  72.5% avg  -10.39% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & source=gt_trend: n= 39 win  69.2% avg  -14.03% med  +27.00%; halves median (27.0, 27.0)

By average (what the bankroll actually earns):
- HOLD15 lane B | liq_mcap=.20-.50: n= 35 win  45.7% avg  +12.63% med   -0.78%; halves median (-24.52, 4.15)
- HOLD15 lane B | liq_mcap=.20-.50 & dex=pumpswap: n= 35 win  45.7% avg  +12.63% med   -0.78%; halves median (-24.52, 4.15)
- HOLD15 lane B | liq_mcap=.20-.50 & repeat_veto=no_tag: n= 35 win  45.7% avg  +12.63% med   -0.78%; halves median (-24.52, 4.15)
- HOLD15 lane A | liq_mcap=>=.50 & age_h=<1h: n= 31 win  71.0% avg  +11.72% med   +3.08%; halves median (3.71, 2.85)
- HOLD15 lane B | hour_et=12-18: n= 34 win  58.8% avg   +9.45% med   +1.83%; halves median (0.27, 2.28)
- HOLD15 lane B | clone=not_clone: n= 41 win  58.5% avg   +8.39% med   +5.47%; halves median (14.49, 5.47)
- HOLD15 lane B | dex=pumpswap & clone=not_clone: n= 41 win  58.5% avg   +8.39% med   +5.47%; halves median (14.49, 5.47)
- HOLD15 lane B | clone=not_clone & repeat_veto=no_tag: n= 41 win  58.5% avg   +8.39% med   +5.47%; halves median (14.49, 5.47)
- HOLD15 lane B | liq_mcap=>=.50 & age_h=<1h: n= 35 win  68.6% avg   +8.34% med   +3.08%; halves median (4.43, 2.54)
- HOLD15 lane B | age_h=<1h & dex=pumpswap: n= 70 win  57.1% avg   +6.94% med   +2.75%; halves median (-0.8, 3.47)

## 5. Single-feature buckets for the lane A ladder (clean, n>=10)

- mcap: >=5M: n=66 med -3.2% avg -4.3%; 1-5M: n=35 med -6.2% avg -13.2%; 250k-1M: n=52 med -25.2% avg -27.0%; 50-100k: n=123 med -30.0% avg -38.2%; 100-250k: n=58 med -30.1% avg -36.5%; <50k: n=36 med -50.6% avg -44.2%
- liq: >=150k: n=109 med -3.1% avg -8.4%; 60-150k: n=121 med -7.2% avg -32.6%; 20-30k: n=40 med -36.9% avg -36.5%; 30-60k: n=48 med -37.1% avg -45.6%; <20k: n=52 med -45.4% avg -39.4%
- liq_mcap: >=.50: n=114 med -3.0% avg -38.9%; <.05: n=32 med -3.7% avg -5.8%; .05-.10: n=36 med -6.6% avg -15.4%; .10-.20: n=81 med -16.3% avg -24.2%; .20-.50: n=107 med -30.4% avg -32.0%
- vol5m: >=250k: n=100 med -2.2% avg -32.4%; 50-100k: n=80 med -9.8% avg -21.9%; 25-50k: n=139 med -14.0% avg -20.5%; 100-250k: n=51 med -46.2% avg -53.3%
- vol1h_liq: <2: n=98 med -3.3% avg -6.7%; >=20: n=107 med -4.4% avg -38.0%; 2-5: n=53 med -29.7% avg -32.0%; 10-20: n=67 med -30.2% avg -37.2%; 5-10: n=45 med -37.7% avg -36.5%
- vol5m_share_1h: <.10: n=90 med -4.3% avg -24.7%; .10-.20: n=116 med -14.1% avg -32.8%; .20-.35: n=67 med -16.0% avg -31.4%; >=.35: n=97 med -25.7% avg -25.1%
- p1h_pct: 0-25: n=111 med -3.2% avg -19.6%; <0: n=64 med -4.3% avg -11.6%; 50-100: n=73 med -26.7% avg -32.8%; 25-50: n=41 med -30.4% avg -38.6%; 100-200: n=81 med -34.1% avg -45.2%
- age_h: >=7d: n=92 med -3.3% avg -4.6%; 1-7d: n=12 med -14.2% avg -21.2%; 2-6h: n=23 med -16.0% avg -32.6%; 6-24h: n=27 med -22.8% avg -24.8%; 1-2h: n=55 med -26.1% avg -38.7%; <1h: n=161 med -36.3% avg -39.3%
- hour_et: 00-06: n=71 med -7.3% avg -33.0%; 06-12: n=102 med -8.8% avg -20.9%; 12-18: n=92 med -18.0% avg -28.5%; 18-24: n=105 med -26.1% avg -33.0%
- dex: meteora: n=13 med -3.1% avg -3.9%; raydium-clmm: n=30 med -3.2% avg -3.4%; raydium: n=17 med -6.5% avg -6.9%; pumpswap: n=304 med -26.1% avg -33.2%
- source: gt_vol24: n=41 med -3.1% avg -25.6%; gt_trend: n=261 med -7.3% avg -28.4%; ds_profiles: n=58 med -37.0% avg -30.0%
- clone: not_clone: n=179 med -7.0% avg -21.6%; clone: n=191 med -25.7% avg -35.0%
- filter_pass: F_pass: n=145 med -6.2% avg -15.7%; F_block: n=225 med -26.2% avg -36.8%
- repeat_veto: repeat: n=91 med -8.7% avg -25.1%; no_tag: n=279 med -14.2% avg -29.7%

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
