# Learning-book analysis (2026-12-17 20:49 EST)

Paper only. All nets are after the 3% fee and 2% stop slippage. Judge on CLEAN rows (no >10 min scanner gap while open). Flag rule: clean n>=30, median>0 AND average>0. ROBUST = both chronological halves also median>0. Bucket edges were chosen before looking; with ~100 buckets tested, expect a few false positives, so a flag is a candidate for a separate paper variant, never a live change.

Data: 2343 closed scanner rows (828 clean, 25 artifacts excluded), 5826 exit-policy results (1555 clean), 193 closed learning trades (52 clean), 897 scanner runs.

## 1. Exit policies (clean)

| policy | lane | clean: n / win% / avg / median | stress med (-2%) | all rows: n / median | rugs |
|---|---|---|---|---|---|
| BE15_TR25 | A | n= 67 win   4.5% avg  -60.43% med  -64.63% | -66.63 | 412 / -85.79% | 154 |
| BE15_TR25 | B | n= 81 win   6.2% avg  -59.98% med  -53.27% | -55.27 | 303 / -101.68% | 124 |
| HALF20_RUN | A | n= 74 win   6.8% avg  -53.94% med  -46.10% | -48.1 | 410 / -54.45% | 157 |
| HALF20_RUN | B | n= 87 win   5.7% avg  -55.26% med  -47.37% | -49.37 | 307 / -100.88% | 129 |
| HOLD15 | A | n=136 win  47.8% avg   -9.60% med   -1.69% | -3.69 | 427 / -10.26% | 117 |
| HOLD15 | B | n=118 win  60.2% avg   +0.98% med   +2.38% | 0.38 | 307 / -86.16% | 89 |
| HOLD60 | A | n= 17 win   0.0% avg -103.00% med -103.00% | -105.0 | 382 / -97.91% | 154 |
| HOLD60 | B | n= 14 win   0.0% avg -103.00% med -103.00% | -105.0 | 253 / -103.00% | 117 |
| LADDER_A | A | n=133 win  30.8% avg  -29.06% med   -6.82% | -8.82 | 437 / -46.03% | 138 |
| LADDER_A | B | n=120 win  28.3% avg  -40.06% med  -32.59% | -34.59 | 332 / -92.00% | 115 |
| LADDER_A(scanner) | A | n=388 win  21.1% avg  -28.83% med  -13.98% | -15.98 | 845 / -29.86% | 278 |
| LADDER_B(scanner) | B | n=238 win  14.3% avg  -58.16% med  -77.93% | -79.93 | 635 / -102.88% | 343 |
| LADDER_R(scanner) | R | n=202 win   2.5% avg  -73.75% med  -86.52% | -88.52 | 856 / -73.00% | 255 |
| QT20_S12 | A | n=115 win  41.7% avg  -27.01% med  -20.48% | -22.48 | 425 / -32.88% | 139 |
| QT20_S12 | B | n=157 win  47.8% avg  -22.61% med  -17.30% | -19.3 | 328 / -79.79% | 106 |
| TP30_S15_T30 | A | n=106 win  39.6% avg  -27.62% med  -23.00% | -25.0 | 424 / -34.47% | 137 |
| TP30_S15_T30 | B | n=143 win  45.5% avg  -22.83% med  -21.11% | -23.11 | 322 / -89.64% | 103 |
| TP50_S25 | A | n= 82 win  30.5% avg  -36.35% med  -46.42% | -48.42 | 423 / -75.02% | 152 |
| TP50_S25 | B | n=105 win  35.2% avg  -31.07% med  -42.35% | -44.35 | 316 / -101.29% | 121 |

## 2. Learning-book strategies (clean closed)

- A-FULLPASS: n= 11 win  36.4% avg   -9.74% med   -3.21%
- A-FULLPASS-F: n=  5 win  20.0% avg   -1.49% med   -3.21%
- A-FULLPASS-V4: n=  1 win 100.0% avg  +27.00% med  +27.00%
- A-NEARMISS: n= 14 win  14.3% avg  -27.45% med  -26.79%
- A-NEARMISS-F: n=  6 win   0.0% avg  -46.79% med  -53.05%
- A-NEARMISS-V4: n=  8 win  37.5% avg  -11.61% med  -25.99%
- B-SHADOW: n=  7 win   0.0% avg  -56.55% med  -49.88%

## 3. Flagged bucket + policy combos (clean n>=30, median>0 and avg>0)

- **TP30_S15_T30 lane B | mcap=<50k & dex=pumpswap**: n= 30 win  73.3% avg   +0.37% med  +27.00%; halves median (27.0, 27.0); ROBUST; all rows n=53 med +27.00%
- **HOLD15 lane B | clone=not_clone**: n= 46 win  58.7% avg   +6.94% med   +4.14%; halves median (2.81, 5.47); ROBUST; all rows n=123 med -72.14%
- **HOLD15 lane B | dex=pumpswap & clone=not_clone**: n= 46 win  58.7% avg   +6.94% med   +4.14%; halves median (2.81, 5.47); ROBUST; all rows n=119 med -83.23%
- **HOLD15 lane B | clone=not_clone & repeat_veto=no_tag**: n= 46 win  58.7% avg   +6.94% med   +4.14%; halves median (2.81, 5.47); ROBUST; all rows n=123 med -72.14%
- **HOLD15 lane A | liq_mcap=>=.50 & age_h=<1h**: n= 34 win  73.5% avg  +11.34% med   +3.28%; halves median (4.43, 2.63); ROBUST; all rows n=68 med -53.12%
- **HOLD15 lane B | liq_mcap=>=.50 & age_h=<1h**: n= 38 win  71.1% avg   +8.27% med   +3.28%; halves median (4.43, 2.63); ROBUST; all rows n=88 med -103.00%
- **HOLD15 lane B | age_h=<1h & source=gt_trend**: n= 58 win  62.1% avg   +5.38% med   +2.98%; halves median (3.71, 2.63); ROBUST; all rows n=142 med -99.89%
- **HOLD15 lane B | liq_mcap=>=.50 & dex=pumpswap**: n= 69 win  72.5% avg   +3.45% med   +2.67%; halves median (4.74, 1.85); ROBUST; all rows n=167 med -102.93%
- **HOLD15 lane B | liq_mcap=>=.50 & source=gt_trend**: n= 61 win  68.9% avg   +1.76% med   +2.67%; halves median (4.07, 1.82); ROBUST; all rows n=141 med -100.48%
- **HOLD15 lane B | liq_mcap=>=.50**: n= 70 win  71.4% avg   +1.93% med   +2.65%; halves median (4.43, 1.85); ROBUST; all rows n=168 med -102.97%
- **HOLD15 lane B | liq_mcap=>=.50 & filter_pass=F_block**: n= 70 win  71.4% avg   +1.93% med   +2.65%; halves median (4.43, 1.85); ROBUST; all rows n=168 med -102.97%
- **HOLD15 lane B | liq_mcap=>=.50 & repeat_veto=no_tag**: n= 70 win  71.4% avg   +1.93% med   +2.65%; halves median (4.43, 1.85); ROBUST; all rows n=168 med -102.97%
- **HOLD15 lane A | liq_mcap=>=.50 & source=gt_trend**: n= 57 win  68.4% avg   +0.21% med   +2.63%; halves median (2.84, 1.85); ROBUST; all rows n=137 med -100.48%
- **HOLD15 lane A | liq_mcap=>=.50 & clone=clone**: n= 49 win  73.5% avg   +1.65% med   +2.63%; halves median (3.29, 2.28); ROBUST; all rows n=124 med -103.00%
- **HOLD15 lane B | age_h=<1h & filter_pass=F_block**: n= 61 win  59.0% avg   +3.71% med   +2.63%; halves median (1.33, 2.63); ROBUST; all rows n=143 med -97.49%
- **HOLD15 lane B | dex=pumpswap & source=gt_trend**: n= 85 win  62.4% avg   +1.29% med   +2.63%; halves median (4.07, 1.66); ROBUST; all rows n=215 med -95.58%
- **HOLD15 lane B | source=gt_trend**: n= 86 win  61.6% avg   +0.08% med   +2.54%; halves median (3.71, 1.66); ROBUST; all rows n=218 med -94.44%
- **HOLD15 lane B | liq_mcap=>=.50 & clone=clone**: n= 52 win  71.2% avg   +2.31% med   +2.54%; halves median (4.07, 1.92); ROBUST; all rows n=126 med -100.85%
- **HOLD15 lane B | source=gt_trend & repeat_veto=no_tag**: n= 86 win  61.6% avg   +0.08% med   +2.54%; halves median (3.71, 1.66); ROBUST; all rows n=218 med -94.44%
- **HOLD15 lane B | dex=pumpswap & filter_pass=F_block**: n= 94 win  63.8% avg   +0.70% med   +2.44%; halves median (2.88, 1.85); ROBUST; all rows n=236 med -95.39%
- **HOLD15 lane B | vol5m_share_1h=.10-.20**: n= 35 win  62.9% avg   +0.40% med   +2.42%; halves median (2.46, 1.75); ROBUST; all rows n=121 med -100.98%
- **HOLD15 lane B | dex=pumpswap**: n=117 win  60.7% avg   +1.87% med   +2.42%; halves median (3.29, 2.01); ROBUST; all rows n=302 med -87.89%
- **HOLD15 lane B | vol5m_share_1h=.10-.20 & dex=pumpswap**: n= 35 win  62.9% avg   +0.40% med   +2.42%; halves median (2.46, 1.75); ROBUST; all rows n=120 med -101.00%
- **HOLD15 lane B | vol5m_share_1h=.10-.20 & repeat_veto=no_tag**: n= 35 win  62.9% avg   +0.40% med   +2.42%; halves median (2.46, 1.75); ROBUST; all rows n=121 med -100.98%
- **HOLD15 lane B | dex=pumpswap & repeat_veto=no_tag**: n=117 win  60.7% avg   +1.87% med   +2.42%; halves median (3.29, 2.01); ROBUST; all rows n=302 med -87.89%
- **HOLD15 lane B | repeat_veto=no_tag**: n=118 win  60.2% avg   +0.98% med   +2.38%; halves median (2.88, 2.01); ROBUST; all rows n=307 med -86.16%
- **HOLD15 lane B | hour_et=12-18**: n= 38 win  57.9% avg   +7.36% med   +1.58%; halves median (2.01, 1.51); ROBUST; all rows n=74 med -4.73%
- **HOLD15 lane B | p1h_pct=50-100**: n= 30 win  56.7% avg   +9.71% med   +4.19%; halves median (-2.32, 8.51); not robust (one half <= 0); all rows n=62 med -36.20%
- **HOLD15 lane B | p1h_pct=50-100 & dex=pumpswap**: n= 30 win  56.7% avg   +9.71% med   +4.19%; halves median (-2.32, 8.51); not robust (one half <= 0); all rows n=61 med -35.33%
- **HOLD15 lane B | p1h_pct=50-100 & repeat_veto=no_tag**: n= 30 win  56.7% avg   +9.71% med   +4.19%; halves median (-2.32, 8.51); not robust (one half <= 0); all rows n=62 med -36.20%
- **HOLD15 lane B | age_h=<1h & dex=pumpswap**: n= 76 win  59.2% avg   +6.86% med   +2.98%; halves median (-1.9, 5.09); not robust (one half <= 0); all rows n=191 med -88.47%
- **HOLD15 lane B | age_h=<1h**: n= 77 win  58.4% avg   +5.43% med   +2.88%; halves median (-1.9, 4.91); not robust (one half <= 0); all rows n=194 med -87.14%
- **HOLD15 lane B | age_h=<1h & repeat_veto=no_tag**: n= 77 win  58.4% avg   +5.43% med   +2.88%; halves median (-1.9, 4.91); not robust (one half <= 0); all rows n=194 med -87.14%

## 4. Best candidates (clean n>=30, ranked by median; single features and pairs)

By median (beware: a near-zero median with a very negative average = many flat trades plus a rug tail):
- TP30_S15_T30 lane B | mcap=<50k: n= 31 win  71.0% avg   -2.97% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50: n= 41 win  70.7% avg  -12.65% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | vol5m=25-50k: n= 39 win  51.3% avg  -12.24% med  +27.00%; halves median (27.0, 2.47)
- TP30_S15_T30 lane B | p1h_pct=>=200: n= 44 win  54.5% avg  -12.71% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & dex=pumpswap: n= 30 win  73.3% avg   +0.37% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=<50k & repeat_veto=no_tag: n= 31 win  71.0% avg   -2.97% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & age_h=<1h: n= 32 win  75.0% avg   -6.75% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & dex=pumpswap: n= 40 win  72.5% avg  -10.39% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & source=gt_trend: n= 39 win  69.2% avg  -14.03% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & filter_pass=F_block: n= 41 win  70.7% avg  -12.65% med  +27.00%; halves median (27.0, 27.0)

By average (what the bankroll actually earns):
- HOLD15 lane B | liq_mcap=.20-.50 & age_h=<1h: n= 30 win  46.7% avg  +16.24% med   -0.49%; halves median (-24.52, 8.51)
- HOLD15 lane A | liq_mcap=>=.50 & age_h=<1h: n= 34 win  73.5% avg  +11.34% med   +3.28%; halves median (4.43, 2.63)
- HOLD15 lane B | liq_mcap=.20-.50: n= 38 win  44.7% avg  +10.53% med   -1.89%; halves median (-3.0, -0.78)
- HOLD15 lane B | liq_mcap=.20-.50 & dex=pumpswap: n= 38 win  44.7% avg  +10.53% med   -1.89%; halves median (-3.0, -0.78)
- HOLD15 lane B | liq_mcap=.20-.50 & repeat_veto=no_tag: n= 38 win  44.7% avg  +10.53% med   -1.89%; halves median (-3.0, -0.78)
- HOLD15 lane B | p1h_pct=50-100: n= 30 win  56.7% avg   +9.71% med   +4.19%; halves median (-2.32, 8.51)
- HOLD15 lane B | p1h_pct=50-100 & dex=pumpswap: n= 30 win  56.7% avg   +9.71% med   +4.19%; halves median (-2.32, 8.51)
- HOLD15 lane B | p1h_pct=50-100 & repeat_veto=no_tag: n= 30 win  56.7% avg   +9.71% med   +4.19%; halves median (-2.32, 8.51)
- HOLD15 lane B | liq_mcap=>=.50 & age_h=<1h: n= 38 win  71.1% avg   +8.27% med   +3.28%; halves median (4.43, 2.63)
- HOLD15 lane B | hour_et=12-18: n= 38 win  57.9% avg   +7.36% med   +1.58%; halves median (2.01, 1.51)

## 5. Single-feature buckets for the lane A ladder (clean, n>=10)

- mcap: >=5M: n=68 med -3.2% avg -4.3%; 1-5M: n=39 med -6.2% avg -13.1%; 250k-1M: n=53 med -25.2% avg -28.1%; 100-250k: n=63 med -29.8% avg -36.6%; 50-100k: n=128 med -30.1% avg -39.1%; <50k: n=37 med -48.5% avg -42.9%
- liq: >=150k: n=115 med -3.0% avg -8.1%; 60-150k: n=128 med -8.0% avg -33.5%; 20-30k: n=42 med -32.7% avg -36.1%; 30-60k: n=50 med -37.1% avg -46.0%; <20k: n=53 med -46.0% avg -40.5%
- liq_mcap: >=.50: n=122 med -2.9% avg -38.1%; <.05: n=32 med -3.7% avg -5.8%; .05-.10: n=39 med -6.9% avg -15.4%; .10-.20: n=84 med -19.0% avg -25.0%; .20-.50: n=111 med -30.4% avg -32.9%
- vol5m: >=250k: n=102 med -2.2% avg -32.8%; 50-100k: n=83 med -8.8% avg -22.4%; 25-50k: n=146 med -14.1% avg -20.7%; 100-250k: n=57 med -46.0% avg -51.8%
- vol1h_liq: <2: n=102 med -3.3% avg -6.6%; >=20: n=111 med -5.5% avg -39.4%; 10-20: n=72 med -28.9% avg -35.8%; 2-5: n=55 med -29.7% avg -31.5%; 5-10: n=48 med -38.6% avg -38.1%
- vol5m_share_1h: <.10: n=100 med -5.6% avg -27.0%; .10-.20: n=120 med -9.0% avg -31.7%; .20-.35: n=70 med -15.0% avg -30.6%; >=.35: n=98 med -25.8% avg -25.9%
- p1h_pct: 0-25: n=118 med -3.2% avg -19.7%; <0: n=67 med -4.3% avg -12.5%; 50-100: n=75 med -26.7% avg -32.2%; 25-50: n=45 med -30.4% avg -40.4%; 100-200: n=83 med -34.1% avg -45.7%
- age_h: >=7d: n=96 med -3.3% avg -4.6%; 1-7d: n=12 med -14.2% avg -21.2%; 2-6h: n=28 med -16.3% avg -32.2%; 6-24h: n=27 med -22.8% avg -24.8%; 1-2h: n=59 med -26.2% avg -40.0%; <1h: n=166 med -36.1% avg -39.5%
- hour_et: 00-06: n=74 med -7.1% avg -31.9%; 06-12: n=104 med -8.5% avg -20.6%; 12-18: n=97 med -19.7% avg -29.2%; 18-24: n=113 med -26.2% avg -34.0%
- dex: meteora: n=16 med -3.0% avg -3.8%; raydium-clmm: n=31 med -3.2% avg -3.3%; raydium: n=17 med -6.5% avg -6.9%; pumpswap: n=318 med -26.3% avg -33.7%
- source: gt_vol24: n=45 med -3.0% avg -23.7%; gt_trend: n=275 med -8.4% avg -29.2%; ds_profiles: n=58 med -37.0% avg -30.0%
- clone: not_clone: n=190 med -7.0% avg -21.9%; clone: n=198 med -25.8% avg -35.5%
- filter_pass: F_pass: n=153 med -6.5% avg -16.8%; F_block: n=235 med -26.1% avg -36.7%
- repeat_veto: repeat: n=91 med -8.7% avg -25.1%; no_tag: n=297 med -14.2% avg -30.0%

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
