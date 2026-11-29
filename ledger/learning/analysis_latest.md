# Learning-book analysis (2026-11-28 22:58 EST)

Paper only. All nets are after the 3% fee and 2% stop slippage. Judge on CLEAN rows (no >10 min scanner gap while open). Flag rule: clean n>=30, median>0 AND average>0. ROBUST = both chronological halves also median>0. Bucket edges were chosen before looking; with ~100 buckets tested, expect a few false positives, so a flag is a candidate for a separate paper variant, never a live change.

Data: 1449 closed scanner rows (638 clean, 17 artifacts excluded), 2717 exit-policy results (790 clean), 149 closed learning trades (48 clean), 700 scanner runs.

## 1. Exit policies (clean)

| policy | lane | clean: n / win% / avg / median | stress med (-2%) | all rows: n / median | rugs |
|---|---|---|---|---|---|
| BE15_TR25 | A | n= 35 win   8.6% avg  -56.19% med  -54.53% | -56.53 | 182 / -81.97% | 66 |
| BE15_TR25 | B | n= 47 win  10.6% avg  -60.31% med  -69.22% | -71.22 | 155 / -102.14% | 70 |
| HALF20_RUN | A | n= 36 win   8.3% avg  -55.12% med  -53.45% | -55.45 | 183 / -53.27% | 68 |
| HALF20_RUN | B | n= 50 win   6.0% avg  -56.34% med  -50.32% | -52.32 | 158 / -101.03% | 74 |
| HOLD15 | A | n= 49 win  36.7% avg  -10.69% med   -3.15% | -5.15 | 179 / -9.35% | 44 |
| HOLD15 | B | n= 48 win  52.1% avg  +11.15% med   +0.47% | -1.53 | 144 / -76.27% | 45 |
| HOLD60 | A | n=  8 win   0.0% avg -103.00% med -103.00% | -105.0 | 165 / -88.47% | 65 |
| HOLD60 | B | n=  7 win   0.0% avg -103.00% med -103.00% | -105.0 | 122 / -103.00% | 63 |
| LADDER_A | A | n= 54 win  25.9% avg  -34.92% med  -30.24% | -32.24 | 191 / -32.88% | 55 |
| LADDER_A | B | n= 56 win  17.9% avg  -50.72% med  -46.55% | -48.55 | 165 / -99.98% | 64 |
| LADDER_A(scanner) | A | n=295 win  18.3% avg  -26.72% med  -14.15% | -16.15 | 543 / -20.50% | 129 |
| LADDER_B(scanner) | B | n=199 win  16.6% avg  -53.70% med  -67.27% | -69.27 | 401 / -100.10% | 185 |
| LADDER_R(scanner) | R | n=144 win   2.8% avg  -71.19% med  -78.58% | -80.58 | 499 / -59.60% | 112 |
| QT20_S12 | A | n= 61 win  47.5% avg  -25.68% med  -20.48% | -22.48 | 188 / -29.66% | 55 |
| QT20_S12 | B | n= 88 win  47.7% avg  -24.83% med  -18.71% | -20.71 | 168 / -72.27% | 54 |
| TP30_S15_T30 | A | n= 58 win  46.6% avg  -24.26% med  -21.00% | -23.0 | 187 / -24.89% | 51 |
| TP30_S15_T30 | B | n= 84 win  46.4% avg  -23.67% med  -20.59% | -22.59 | 166 / -66.92% | 50 |
| TP50_S25 | A | n= 46 win  32.6% avg  -31.96% med  -43.08% | -45.08 | 188 / -72.12% | 65 |
| TP50_S25 | B | n= 63 win  36.5% avg  -30.91% med  -44.68% | -46.68 | 165 / -101.60% | 67 |

## 2. Learning-book strategies (clean closed)

- A-FULLPASS: n= 11 win  36.4% avg   -9.74% med   -3.21%
- A-FULLPASS-F: n=  5 win  20.0% avg   -1.49% med   -3.21%
- A-FULLPASS-V4: n=  1 win 100.0% avg  +27.00% med  +27.00%
- A-NEARMISS: n= 14 win  14.3% avg  -27.45% med  -26.79%
- A-NEARMISS-F: n=  6 win   0.0% avg  -46.79% med  -53.05%
- A-NEARMISS-V4: n=  4 win  50.0% avg   -8.46% med   -3.61%
- B-SHADOW: n=  7 win   0.0% avg  -56.55% med  -49.88%

## 3. Flagged bucket + policy combos (clean n>=30, median>0 and avg>0)

- **HOLD15 lane B | filter_pass=F_block**: n= 36 win  55.6% avg  +11.34% med   +1.54%; halves median (4.74, -0.51); not robust (one half <= 0); all rows n=106 med -96.28%
- **HOLD15 lane B | dex=pumpswap & filter_pass=F_block**: n= 36 win  55.6% avg  +11.34% med   +1.54%; halves median (4.74, -0.51); not robust (one half <= 0); all rows n=106 med -96.28%
- **HOLD15 lane B | filter_pass=F_block & repeat_veto=no_tag**: n= 36 win  55.6% avg  +11.34% med   +1.54%; halves median (4.74, -0.51); not robust (one half <= 0); all rows n=106 med -96.28%
- **HOLD15 lane B | dex=pumpswap**: n= 48 win  52.1% avg  +11.15% med   +0.47%; halves median (4.74, -0.51); not robust (one half <= 0); all rows n=142 med -80.50%
- **HOLD15 lane B | repeat_veto=no_tag**: n= 48 win  52.1% avg  +11.15% med   +0.47%; halves median (4.74, -0.51); not robust (one half <= 0); all rows n=144 med -76.27%
- **HOLD15 lane B | dex=pumpswap & repeat_veto=no_tag**: n= 48 win  52.1% avg  +11.15% med   +0.47%; halves median (4.74, -0.51); not robust (one half <= 0); all rows n=142 med -80.50%

## 4. Best candidates (clean n>=30, ranked by median; single features and pairs)

By median (beware: a near-zero median with a very negative average = many flat trades plus a rug tail):
- TP30_S15_T30 lane B | filter_pass=F_block: n= 55 win  56.4% avg  -16.67% med  +27.00%; halves median (27.0, -20.65)
- TP30_S15_T30 lane B | age_h=<1h & filter_pass=F_block: n= 45 win  55.6% avg  -17.23% med  +27.00%; halves median (27.0, -28.17)
- TP30_S15_T30 lane B | dex=pumpswap & filter_pass=F_block: n= 55 win  56.4% avg  -16.67% med  +27.00%; halves median (27.0, -20.65)
- TP30_S15_T30 lane B | filter_pass=F_block & repeat_veto=no_tag: n= 55 win  56.4% avg  -16.67% med  +27.00%; halves median (27.0, -20.65)
- TP30_S15_T30 lane B | source=gt_trend & filter_pass=F_block: n= 44 win  54.5% avg  -20.26% med  +18.77%; halves median (27.0, -30.71)
- QT20_S12 lane B | source=gt_trend: n= 60 win  51.7% avg  -28.81% med  +17.00%; halves median (17.0, -49.61)
- QT20_S12 lane B | clone=clone: n= 43 win  53.5% avg  -21.99% med  +17.00%; halves median (17.0, -1.74)
- QT20_S12 lane B | filter_pass=F_block: n= 56 win  57.1% avg  -18.73% med  +17.00%; halves median (17.0, 17.0)
- QT20_S12 lane B | age_h=<1h & source=gt_trend: n= 51 win  52.9% avg  -26.86% med  +17.00%; halves median (17.0, -49.61)
- QT20_S12 lane B | age_h=<1h & clone=clone: n= 37 win  54.1% avg  -22.21% med  +17.00%; halves median (17.0, -20.48)

By average (what the bankroll actually earns):
- HOLD15 lane B | age_h=<1h: n= 36 win  44.4% avg  +12.14% med   -1.90%; halves median (4.07, -16.79)
- HOLD15 lane B | age_h=<1h & dex=pumpswap: n= 36 win  44.4% avg  +12.14% med   -1.90%; halves median (4.07, -16.79)
- HOLD15 lane B | age_h=<1h & repeat_veto=no_tag: n= 36 win  44.4% avg  +12.14% med   -1.90%; halves median (4.07, -16.79)
- HOLD15 lane B | filter_pass=F_block: n= 36 win  55.6% avg  +11.34% med   +1.54%; halves median (4.74, -0.51)
- HOLD15 lane B | dex=pumpswap & filter_pass=F_block: n= 36 win  55.6% avg  +11.34% med   +1.54%; halves median (4.74, -0.51)
- HOLD15 lane B | filter_pass=F_block & repeat_veto=no_tag: n= 36 win  55.6% avg  +11.34% med   +1.54%; halves median (4.74, -0.51)
- HOLD15 lane B | dex=pumpswap: n= 48 win  52.1% avg  +11.15% med   +0.47%; halves median (4.74, -0.51)
- HOLD15 lane B | repeat_veto=no_tag: n= 48 win  52.1% avg  +11.15% med   +0.47%; halves median (4.74, -0.51)
- HOLD15 lane B | dex=pumpswap & repeat_veto=no_tag: n= 48 win  52.1% avg  +11.15% med   +0.47%; halves median (4.74, -0.51)
- LADDER_A(scanner) lane A | age_h=>=7d & repeat_veto=no_tag: n= 48 win  16.7% avg   -1.97% med   -3.21%; halves median (-3.21, -3.61)

## 5. Single-feature buckets for the lane A ladder (clean, n>=10)

- mcap: >=5M: n=58 med -3.2% avg -4.2%; 1-5M: n=32 med -7.8% avg -14.4%; 250k-1M: n=45 med -25.6% avg -27.0%; 100-250k: n=36 med -28.6% avg -29.3%; 50-100k: n=92 med -30.7% avg -37.7%; <50k: n=32 med -51.1% avg -44.9%
- liq: >=150k: n=84 med -3.2% avg -6.9%; 60-150k: n=93 med -14.0% avg -30.4%; 20-30k: n=32 med -30.9% avg -32.5%; 30-60k: n=41 med -37.7% avg -43.9%; <20k: n=45 med -44.1% avg -36.4%
- liq_mcap: <.05: n=29 med -3.4% avg -5.6%; >=.50: n=74 med -4.9% avg -41.2%; .05-.10: n=35 med -6.9% avg -16.0%; .10-.20: n=65 med -14.0% avg -23.0%; .20-.50: n=92 med -30.1% avg -28.4%
- vol5m: >=250k: n=63 med -3.3% avg -32.8%; 50-100k: n=74 med -9.8% avg -21.6%; 25-50k: n=118 med -11.1% avg -18.1%; 100-250k: n=40 med -44.5% avg -51.9%
- vol1h_liq: <2: n=88 med -3.3% avg -6.4%; >=20: n=67 med -21.8% avg -38.6%; 10-20: n=54 med -28.7% avg -35.9%; 2-5: n=47 med -30.0% avg -30.6%; 5-10: n=39 med -37.7% avg -34.7%
- vol5m_share_1h: <.10: n=63 med -8.4% avg -21.8%; .10-.20: n=83 med -10.7% avg -32.0%; .20-.35: n=57 med -16.0% avg -30.1%; >=.35: n=92 med -24.9% avg -23.3%
- p1h_pct: <0: n=61 med -4.2% avg -11.6%; 0-25: n=82 med -4.3% avg -19.1%; 50-100: n=64 med -26.6% avg -28.8%; 100-200: n=68 med -31.6% avg -42.4%; 25-50: n=20 med -36.8% avg -43.9%
- age_h: >=7d: n=82 med -3.3% avg -4.8%; 6-24h: n=23 med -14.0% avg -19.2%; 1-7d: n=11 med -14.2% avg -13.8%; 2-6h: n=12 med -23.1% avg -28.1%; 1-2h: n=38 med -29.0% avg -42.4%; <1h: n=129 med -35.9% avg -38.3%
- hour_et: 00-06: n=60 med -6.2% avg -30.7%; 06-12: n=88 med -9.2% avg -19.7%; 12-18: n=69 med -22.1% avg -27.6%; 18-24: n=78 med -26.1% avg -30.8%
- dex: raydium-clmm: n=27 med -3.2% avg -3.4%; meteora: n=11 med -3.2% avg -4.0%; raydium: n=14 med -6.8% avg -7.8%; pumpswap: n=237 med -26.2% avg -31.4%
- source: gt_vol24: n=31 med -3.2% avg -20.9%; gt_trend: n=200 med -7.5% avg -26.6%; ds_profiles: n=55 med -34.2% avg -28.2%
- clone: not_clone: n=150 med -7.3% avg -19.0%; clone: n=145 med -26.1% avg -34.7%
- filter_pass: F_pass: n=130 med -6.2% avg -15.2%; F_block: n=165 med -26.7% avg -35.8%
- repeat_veto: repeat: n=91 med -8.7% avg -25.1%; no_tag: n=204 med -15.3% avg -27.4%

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
