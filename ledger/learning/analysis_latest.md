# Learning-book analysis (2026-12-07 20:53 EST)

Paper only. All nets are after the 3% fee and 2% stop slippage. Judge on CLEAN rows (no >10 min scanner gap while open). Flag rule: clean n>=30, median>0 AND average>0. ROBUST = both chronological halves also median>0. Bucket edges were chosen before looking; with ~100 buckets tested, expect a few false positives, so a flag is a candidate for a separate paper variant, never a live change.

Data: 1877 closed scanner rows (727 clean, 17 artifacts excluded), 4006 exit-policy results (1176 clean), 169 closed learning trades (50 clean), 796 scanner runs.

## 1. Exit policies (clean)

| policy | lane | clean: n / win% / avg / median | stress med (-2%) | all rows: n / median | rugs |
|---|---|---|---|---|---|
| BE15_TR25 | A | n= 52 win   5.8% avg  -60.89% med  -64.68% | -66.68 | 280 / -88.03% | 107 |
| BE15_TR25 | B | n= 64 win   7.8% avg  -61.30% med  -64.68% | -66.68 | 211 / -101.85% | 91 |
| HALF20_RUN | A | n= 56 win   7.1% avg  -55.17% med  -50.58% | -52.58 | 282 / -54.08% | 110 |
| HALF20_RUN | B | n= 67 win   6.0% avg  -57.54% med  -52.72% | -54.72 | 216 / -101.03% | 96 |
| HOLD15 | A | n= 96 win  45.8% avg  -10.33% med   -2.29% | -4.29 | 290 / -17.86% | 80 |
| HOLD15 | B | n= 84 win  59.5% avg   +4.06% med   +2.54% | 0.54 | 211 / -83.23% | 63 |
| HOLD60 | A | n= 14 win   0.0% avg -103.00% med -103.00% | -105.0 | 257 / -96.77% | 106 |
| HOLD60 | B | n= 12 win   0.0% avg -103.00% med -103.00% | -105.0 | 171 / -103.00% | 84 |
| LADDER_A | A | n= 97 win  30.9% avg  -30.62% med   -8.79% | -10.79 | 302 / -45.07% | 95 |
| LADDER_A | B | n= 89 win  27.0% avg  -43.65% med  -35.27% | -37.27 | 235 / -99.27% | 85 |
| LADDER_A(scanner) | A | n=341 win  20.8% avg  -26.86% med  -12.63% | -14.63 | 687 / -26.74% | 202 |
| LADDER_B(scanner) | B | n=217 win  15.7% avg  -55.33% med  -69.22% | -71.22 | 512 / -101.87% | 263 |
| LADDER_R(scanner) | R | n=169 win   3.0% avg  -71.89% med  -75.26% | -77.26 | 672 / -68.16% | 185 |
| QT20_S12 | A | n= 89 win  44.9% avg  -26.99% med  -20.08% | -22.08 | 289 / -34.06% | 93 |
| QT20_S12 | B | n=118 win  46.6% avg  -25.65% med  -18.71% | -20.71 | 229 / -81.90% | 74 |
| TP30_S15_T30 | A | n= 82 win  42.7% avg  -26.93% med  -23.09% | -25.09 | 288 / -34.14% | 91 |
| TP30_S15_T30 | B | n=108 win  44.4% avg  -25.76% med  -21.05% | -23.05 | 225 / -87.63% | 71 |
| TP50_S25 | A | n= 64 win  31.2% avg  -36.64% med  -50.58% | -52.58 | 287 / -80.31% | 105 |
| TP50_S25 | B | n= 84 win  34.5% avg  -33.24% med  -45.36% | -47.36 | 222 / -101.60% | 88 |

## 2. Learning-book strategies (clean closed)

- A-FULLPASS: n= 11 win  36.4% avg   -9.74% med   -3.21%
- A-FULLPASS-F: n=  5 win  20.0% avg   -1.49% med   -3.21%
- A-FULLPASS-V4: n=  1 win 100.0% avg  +27.00% med  +27.00%
- A-NEARMISS: n= 14 win  14.3% avg  -27.45% med  -26.79%
- A-NEARMISS-F: n=  6 win   0.0% avg  -46.79% med  -53.05%
- A-NEARMISS-V4: n=  6 win  33.3% avg  -15.51% med  -29.61%
- B-SHADOW: n=  7 win   0.0% avg  -56.55% med  -49.88%

## 3. Flagged bucket + policy combos (clean n>=30, median>0 and avg>0)

- **HOLD15 lane B | liq_mcap=>=.50 & source=gt_trend**: n= 41 win  68.3% avg   +4.98% med   +2.88%; halves median (4.07, 2.67); ROBUST; all rows n=96 med -103.00%
- **HOLD15 lane B | age_h=<1h & source=gt_trend**: n= 39 win  56.4% avg   +9.59% med   +2.88%; halves median (3.71, 2.54); ROBUST; all rows n=104 med -101.59%
- **HOLD15 lane B | dex=pumpswap & source=gt_trend**: n= 55 win  63.6% avg   +7.13% med   +2.88%; halves median (3.71, 2.74); ROBUST; all rows n=144 med -101.31%
- **HOLD15 lane B | source=gt_trend**: n= 56 win  62.5% avg   +5.16% med   +2.84%; halves median (3.29, 2.74); ROBUST; all rows n=145 med -101.47%
- **HOLD15 lane B | source=gt_trend & repeat_veto=no_tag**: n= 56 win  62.5% avg   +5.16% med   +2.84%; halves median (3.29, 2.74); ROBUST; all rows n=145 med -101.47%
- **HOLD15 lane B | liq_mcap=>=.50**: n= 50 win  72.0% avg   +4.63% med   +2.81%; halves median (3.71, 2.67); ROBUST; all rows n=113 med -103.00%
- **HOLD15 lane B | clone=not_clone**: n= 31 win  54.8% avg   +8.27% med   +2.81%; halves median (2.42, 4.14); ROBUST; all rows n=84 med -61.34%
- **HOLD15 lane B | liq_mcap=>=.50 & dex=pumpswap**: n= 49 win  73.5% avg   +6.83% med   +2.81%; halves median (4.07, 2.67); ROBUST; all rows n=112 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50 & clone=clone**: n= 37 win  75.7% avg   +9.35% med   +2.81%; halves median (3.29, 2.67); ROBUST; all rows n=87 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50 & filter_pass=F_block**: n= 50 win  72.0% avg   +4.63% med   +2.81%; halves median (3.71, 2.67); ROBUST; all rows n=113 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50 & repeat_veto=no_tag**: n= 50 win  72.0% avg   +4.63% med   +2.81%; halves median (3.71, 2.67); ROBUST; all rows n=113 med -103.00%
- **HOLD15 lane B | dex=pumpswap & clone=not_clone**: n= 31 win  54.8% avg   +8.27% med   +2.81%; halves median (2.42, 4.14); ROBUST; all rows n=82 med -68.73%
- **HOLD15 lane B | clone=not_clone & repeat_veto=no_tag**: n= 31 win  54.8% avg   +8.27% med   +2.81%; halves median (2.42, 4.14); ROBUST; all rows n=84 med -61.34%
- **HOLD15 lane A | liq_mcap=>=.50 & source=gt_trend**: n= 37 win  64.9% avg   +1.34% med   +2.67%; halves median (1.04, 2.67); ROBUST; all rows n=83 med -103.00%
- **HOLD15 lane A | liq_mcap=>=.50 & clone=clone**: n= 35 win  74.3% avg   +7.00% med   +2.67%; halves median (2.88, 2.65); ROBUST; all rows n=80 med -103.00%
- **HOLD15 lane B | dex=pumpswap & filter_pass=F_block**: n= 69 win  63.8% avg   +4.60% med   +2.67%; halves median (2.65, 2.67); ROBUST; all rows n=162 med -83.12%
- **HOLD15 lane B | filter_pass=F_block**: n= 70 win  62.9% avg   +3.06% med   +2.65%; halves median (2.42, 2.67); ROBUST; all rows n=163 med -88.47%
- **HOLD15 lane B | filter_pass=F_block & repeat_veto=no_tag**: n= 70 win  62.9% avg   +3.06% med   +2.65%; halves median (2.42, 2.67); ROBUST; all rows n=163 med -88.47%
- **HOLD15 lane B | dex=pumpswap**: n= 83 win  60.2% avg   +5.35% med   +2.63%; halves median (2.42, 2.65); ROBUST; all rows n=208 med -84.53%
- **HOLD15 lane B | dex=pumpswap & repeat_veto=no_tag**: n= 83 win  60.2% avg   +5.35% med   +2.63%; halves median (2.42, 2.65); ROBUST; all rows n=208 med -84.53%
- **HOLD15 lane B | repeat_veto=no_tag**: n= 84 win  59.5% avg   +4.06% med   +2.54%; halves median (2.65, 2.54); ROBUST; all rows n=211 med -83.23%
- **HOLD15 lane B | liq_mcap=>=.50 & vol1h_liq=>=20**: n= 32 win  71.9% avg   +2.57% med   +2.54%; halves median (2.84, 2.31); ROBUST; all rows n=73 med -103.00%
- **HOLD15 lane B | vol1h_liq=>=20 & clone=clone**: n= 30 win  70.0% avg   +5.78% med   +2.54%; halves median (2.88, 2.46); ROBUST; all rows n=68 med -84.64%
- **HOLD15 lane B | age_h=<1h & dex=pumpswap**: n= 54 win  51.9% avg   +9.54% med   +2.54%; halves median (2.88, 2.46); ROBUST; all rows n=143 med -91.49%
- **HOLD15 lane B | age_h=<1h & filter_pass=F_block**: n= 44 win  52.3% avg   +6.18% med   +2.54%; halves median (1.33, 2.54); ROBUST; all rows n=108 med -98.75%
- **HOLD15 lane B | dex=pumpswap & clone=clone**: n= 52 win  63.5% avg   +3.61% med   +2.54%; halves median (0.47, 2.65); ROBUST; all rows n=126 med -90.88%
- **HOLD15 lane B | vol1h_liq=>=20**: n= 41 win  65.9% avg   +5.37% med   +2.46%; halves median (2.62, 2.46); ROBUST; all rows n=93 med -68.21%
- **HOLD15 lane B | age_h=<1h**: n= 55 win  50.9% avg   +7.50% med   +2.46%; halves median (2.88, 1.12); ROBUST; all rows n=145 med -91.49%
- **HOLD15 lane B | clone=clone**: n= 53 win  62.3% avg   +1.60% med   +2.46%; halves median (0.47, 2.63); ROBUST; all rows n=127 med -91.49%
- **HOLD15 lane B | vol1h_liq=>=20 & dex=pumpswap**: n= 41 win  65.9% avg   +5.37% med   +2.46%; halves median (2.62, 2.46); ROBUST; all rows n=93 med -68.21%
- **HOLD15 lane B | vol1h_liq=>=20 & filter_pass=F_block**: n= 41 win  65.9% avg   +5.37% med   +2.46%; halves median (2.62, 2.46); ROBUST; all rows n=93 med -68.21%
- **HOLD15 lane B | vol1h_liq=>=20 & repeat_veto=no_tag**: n= 41 win  65.9% avg   +5.37% med   +2.46%; halves median (2.62, 2.46); ROBUST; all rows n=93 med -68.21%
- **HOLD15 lane B | age_h=<1h & clone=clone**: n= 37 win  51.4% avg   +1.29% med   +2.46%; halves median (1.04, 2.46); ROBUST; all rows n=87 med -100.00%
- **HOLD15 lane B | age_h=<1h & repeat_veto=no_tag**: n= 55 win  50.9% avg   +7.50% med   +2.46%; halves median (2.88, 1.12); ROBUST; all rows n=145 med -91.49%
- **HOLD15 lane B | clone=clone & filter_pass=F_block**: n= 53 win  62.3% avg   +1.60% med   +2.46%; halves median (0.47, 2.63); ROBUST; all rows n=127 med -91.49%
- **HOLD15 lane B | clone=clone & repeat_veto=no_tag**: n= 53 win  62.3% avg   +1.60% med   +2.46%; halves median (0.47, 2.63); ROBUST; all rows n=127 med -91.49%
- **HOLD15 lane B | source=gt_trend & clone=clone**: n= 40 win  62.5% avg   +1.46% med   +2.65%; halves median (-1.56, 2.74); not robust (one half <= 0); all rows n=100 med -102.97%
- **HOLD15 lane A | age_h=<1h & clone=clone**: n= 34 win  52.9% avg   +2.05% med   +2.54%; halves median (-0.8, 2.63); not robust (one half <= 0); all rows n=69 med -70.98%
- **HOLD15 lane A | age_h=<1h & filter_pass=F_block**: n= 37 win  51.4% avg   +0.10% med   +2.46%; halves median (-1.9, 2.63); not robust (one half <= 0); all rows n=83 med -70.98%

## 4. Best candidates (clean n>=30, ranked by median; single features and pairs)

By median (beware: a near-zero median with a very negative average = many flat trades plus a rug tail):
- TP30_S15_T30 lane B | liq_mcap=>=.50: n= 34 win  70.6% avg  -13.17% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & dex=pumpswap: n= 33 win  72.7% avg  -10.45% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & source=gt_trend: n= 32 win  68.8% avg  -14.88% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & filter_pass=F_block: n= 34 win  70.6% avg  -13.17% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & repeat_veto=no_tag: n= 34 win  70.6% avg  -13.17% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | source=gt_trend & clone=not_clone: n= 33 win  51.5% avg  -27.00% med  +27.00%; halves median (27.0, -81.9)
- QT20_S12 lane B | liq_mcap=>=.50: n= 35 win  71.4% avg  -14.88% med  +17.00%; halves median (17.0, 17.0)
- QT20_S12 lane B | vol5m=25-50k: n= 35 win  54.3% avg  -15.22% med  +17.00%; halves median (17.0, 17.0)
- QT20_S12 lane B | p1h_pct=50-100: n= 31 win  51.6% avg  -17.41% med  +17.00%; halves median (-17.21, 17.0)
- QT20_S12 lane B | source=gt_trend: n= 82 win  51.2% avg  -28.23% med  +17.00%; halves median (17.0, -38.59)

By average (what the bankroll actually earns):
- HOLD15 lane B | age_h=<1h & source=gt_trend: n= 39 win  56.4% avg   +9.59% med   +2.88%; halves median (3.71, 2.54)
- HOLD15 lane B | age_h=<1h & dex=pumpswap: n= 54 win  51.9% avg   +9.54% med   +2.54%; halves median (2.88, 2.46)
- HOLD15 lane B | liq_mcap=>=.50 & clone=clone: n= 37 win  75.7% avg   +9.35% med   +2.81%; halves median (3.29, 2.67)
- HOLD15 lane B | clone=not_clone: n= 31 win  54.8% avg   +8.27% med   +2.81%; halves median (2.42, 4.14)
- HOLD15 lane B | dex=pumpswap & clone=not_clone: n= 31 win  54.8% avg   +8.27% med   +2.81%; halves median (2.42, 4.14)
- HOLD15 lane B | clone=not_clone & repeat_veto=no_tag: n= 31 win  54.8% avg   +8.27% med   +2.81%; halves median (2.42, 4.14)
- HOLD15 lane B | age_h=<1h: n= 55 win  50.9% avg   +7.50% med   +2.46%; halves median (2.88, 1.12)
- HOLD15 lane B | age_h=<1h & repeat_veto=no_tag: n= 55 win  50.9% avg   +7.50% med   +2.46%; halves median (2.88, 1.12)
- HOLD15 lane B | dex=pumpswap & source=gt_trend: n= 55 win  63.6% avg   +7.13% med   +2.88%; halves median (3.71, 2.74)
- HOLD15 lane A | liq_mcap=>=.50 & clone=clone: n= 35 win  74.3% avg   +7.00% med   +2.67%; halves median (2.88, 2.65)

## 5. Single-feature buckets for the lane A ladder (clean, n>=10)

- mcap: >=5M: n=65 med -3.2% avg -4.3%; 1-5M: n=33 med -6.9% avg -14.1%; 250k-1M: n=49 med -25.2% avg -25.5%; 100-250k: n=47 med -27.6% avg -29.3%; 50-100k: n=114 med -30.1% avg -37.7%; <50k: n=33 med -52.7% avg -45.2%
- liq: >=150k: n=105 med -3.2% avg -7.7%; 60-150k: n=107 med -8.8% avg -31.3%; 20-30k: n=36 med -31.3% avg -32.1%; 30-60k: n=41 med -37.7% avg -43.9%; <20k: n=52 med -45.4% avg -39.4%
- liq_mcap: >=.50: n=97 med -3.0% avg -37.4%; <.05: n=31 med -4.0% avg -6.1%; .05-.10: n=36 med -6.6% avg -15.4%; .10-.20: n=74 med -13.3% avg -22.5%; .20-.50: n=103 med -30.2% avg -30.3%
- vol5m: >=250k: n=85 med -2.0% avg -29.9%; 50-100k: n=78 med -8.0% avg -21.3%; 25-50k: n=131 med -14.0% avg -18.9%; 100-250k: n=47 med -46.0% avg -52.8%
- vol1h_liq: >=20: n=89 med -3.3% avg -35.1%; <2: n=96 med -3.4% avg -6.8%; 10-20: n=64 med -29.2% avg -36.4%; 2-5: n=51 med -29.7% avg -30.9%; 5-10: n=41 med -37.7% avg -36.0%
- vol5m_share_1h: <.10: n=79 med -4.2% avg -21.1%; .10-.20: n=102 med -12.4% avg -31.5%; .20-.35: n=63 med -14.0% avg -29.2%; >=.35: n=97 med -25.7% avg -25.1%
- p1h_pct: 0-25: n=97 med -3.3% avg -18.7%; <0: n=64 med -4.3% avg -11.6%; 50-100: n=70 med -26.7% avg -31.4%; 25-50: n=35 med -27.0% avg -33.1%; 100-200: n=75 med -32.8% avg -43.2%
- age_h: 2-6h: n=19 med -2.5% avg -28.0%; >=7d: n=90 med -3.3% avg -4.7%; 1-7d: n=11 med -14.2% avg -13.8%; 6-24h: n=25 med -22.8% avg -22.8%; 1-2h: n=48 med -23.0% avg -36.5%; <1h: n=148 med -36.1% avg -38.7%
- hour_et: 00-06: n=65 med -7.3% avg -32.6%; 06-12: n=100 med -9.2% avg -21.4%; 12-18: n=87 med -16.3% avg -26.6%; 18-24: n=89 med -20.8% avg -29.0%
- dex: raydium-clmm: n=30 med -3.2% avg -3.4%; meteora: n=11 med -3.2% avg -4.0%; raydium: n=17 med -6.5% avg -6.9%; pumpswap: n=277 med -25.7% avg -31.4%
- source: gt_vol24: n=38 med -3.0% avg -22.2%; gt_trend: n=235 med -7.1% avg -26.5%; ds_profiles: n=58 med -37.0% avg -30.0%
- clone: not_clone: n=168 med -6.7% avg -19.5%; clone: n=173 med -25.7% avg -34.0%
- filter_pass: F_pass: n=141 med -6.2% avg -15.6%; F_block: n=200 med -25.9% avg -34.8%
- repeat_veto: repeat: n=91 med -8.7% avg -25.1%; no_tag: n=250 med -13.3% avg -27.5%

## 6. Artifacts excluded

- NM1795015235-9hjBLB-A DCTY A-nearmiss net 5190.3% peak 21738.35% max_hold_24h
- NM1795122334-B34nXK-B FIONA B-shadow net 501.9% peak 2553.44% trail_stop
- NM1795122334-B34nXK-R FIONA R-band net 678.86% peak 2553.44% trail_stop
- NM1795490685-3cL47o-A GROKIA A-nearmiss net 225.31% peak 3384.21% trail_stop
- NM1795490685-3cL47o-B GROKIA B-shadow net 225.31% peak 3384.21% trail_stop
- NM1795490685-3cL47o-R GROKIA R-band net 310.07% peak 3384.21% trail_stop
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

## 7. Notes for the 9 PM review

- Make at most one change. Prefer: (a) add a separately tracked paper variant for a ROBUST flagged combo; (b) otherwise leave entries alone and watch exits.csv fill in.
- Exit-policy comparisons are only valid within exits.csv (same entries, same path). The scanner ladders in section 1 are a different, larger sample.
- Gate for anything real is unchanged: 30+ clean closed, positive avg AND median, plus explicit human sign-off.
