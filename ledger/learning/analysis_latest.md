# Learning-book analysis (2026-12-12 22:00 EST)

Paper only. All nets are after the 3% fee and 2% stop slippage. Judge on CLEAN rows (no >10 min scanner gap while open). Flag rule: clean n>=30, median>0 AND average>0. ROBUST = both chronological halves also median>0. Bucket edges were chosen before looking; with ~100 buckets tested, expect a few false positives, so a flag is a candidate for a separate paper variant, never a live change.

Data: 2069 closed scanner rows (774 clean, 22 artifacts excluded), 4645 exit-policy results (1331 clean), 176 closed learning trades (50 clean), 838 scanner runs.

## 1. Exit policies (clean)

| policy | lane | clean: n / win% / avg / median | stress med (-2%) | all rows: n / median | rugs |
|---|---|---|---|---|---|
| BE15_TR25 | A | n= 59 win   5.1% avg  -61.82% med  -64.73% | -66.73 | 330 / -89.82% | 129 |
| BE15_TR25 | B | n= 71 win   7.0% avg  -62.01% med  -64.73% | -66.73 | 238 / -102.08% | 106 |
| HALF20_RUN | A | n= 64 win   6.2% avg  -55.92% med  -50.58% | -52.58 | 332 / -64.30% | 132 |
| HALF20_RUN | B | n= 74 win   5.4% avg  -58.57% med  -53.27% | -55.27 | 243 / -101.14% | 111 |
| HOLD15 | A | n=110 win  46.4% avg  -12.42% med   -2.29% | -4.29 | 343 / -20.50% | 100 |
| HOLD15 | B | n= 94 win  58.5% avg   +0.52% med   +2.44% | 0.44 | 239 / -88.47% | 76 |
| HOLD60 | A | n= 17 win   0.0% avg -103.00% med -103.00% | -105.0 | 305 / -99.73% | 129 |
| HOLD60 | B | n= 14 win   0.0% avg -103.00% med -103.00% | -105.0 | 195 / -103.00% | 99 |
| LADDER_A | A | n=112 win  31.2% avg  -30.71% med   -7.89% | -9.89 | 354 / -47.00% | 118 |
| LADDER_A | B | n=102 win  27.5% avg  -42.77% med  -34.50% | -36.5 | 267 / -99.80% | 101 |
| LADDER_A(scanner) | A | n=361 win  21.1% avg  -28.10% med  -13.96% | -15.96 | 751 / -29.21% | 237 |
| LADDER_B(scanner) | B | n=227 win  15.0% avg  -57.04% med  -73.69% | -75.69 | 562 / -102.86% | 302 |
| LADDER_R(scanner) | R | n=186 win   2.7% avg  -72.85% med  -83.96% | -85.96 | 749 / -72.14% | 218 |
| QT20_S12 | A | n=100 win  43.0% avg  -27.56% med  -20.45% | -22.45 | 340 / -34.47% | 114 |
| QT20_S12 | B | n=134 win  47.8% avg  -24.40% med  -17.31% | -19.31 | 261 / -81.90% | 88 |
| TP30_S15_T30 | A | n= 93 win  40.9% avg  -28.14% med  -24.89% | -26.89 | 339 / -34.76% | 112 |
| TP30_S15_T30 | B | n=122 win  45.1% avg  -25.18% med  -21.05% | -23.05 | 255 / -88.76% | 85 |
| TP50_S25 | A | n= 72 win  30.6% avg  -37.58% med  -50.58% | -52.58 | 338 / -84.39% | 127 |
| TP50_S25 | B | n= 93 win  35.5% avg  -32.58% med  -46.03% | -48.03 | 251 / -101.61% | 103 |

## 2. Learning-book strategies (clean closed)

- A-FULLPASS: n= 11 win  36.4% avg   -9.74% med   -3.21%
- A-FULLPASS-F: n=  5 win  20.0% avg   -1.49% med   -3.21%
- A-FULLPASS-V4: n=  1 win 100.0% avg  +27.00% med  +27.00%
- A-NEARMISS: n= 14 win  14.3% avg  -27.45% med  -26.79%
- A-NEARMISS-F: n=  6 win   0.0% avg  -46.79% med  -53.05%
- A-NEARMISS-V4: n=  6 win  33.3% avg  -15.51% med  -29.61%
- B-SHADOW: n=  7 win   0.0% avg  -56.55% med  -49.88%

## 3. Flagged bucket + policy combos (clean n>=30, median>0 and avg>0)

- **HOLD15 lane B | age_h=<1h & source=gt_trend**: n= 43 win  58.1% avg   +6.52% med   +2.88%; halves median (3.71, 2.54); ROBUST; all rows n=115 med -101.60%
- **HOLD15 lane B | liq_mcap=>=.50 & source=gt_trend**: n= 48 win  66.7% avg   +0.22% med   +2.84%; halves median (4.92, 2.54); ROBUST; all rows n=109 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50**: n= 57 win  70.2% avg   +0.66% med   +2.81%; halves median (4.07, 2.46); ROBUST; all rows n=132 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50 & dex=pumpswap**: n= 56 win  71.4% avg   +2.51% med   +2.81%; halves median (4.07, 2.54); ROBUST; all rows n=131 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50 & clone=clone**: n= 43 win  72.1% avg   +3.51% med   +2.81%; halves median (3.71, 2.65); ROBUST; all rows n=99 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50 & filter_pass=F_block**: n= 57 win  70.2% avg   +0.66% med   +2.81%; halves median (4.07, 2.46); ROBUST; all rows n=132 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50 & repeat_veto=no_tag**: n= 57 win  70.2% avg   +0.66% med   +2.81%; halves median (4.07, 2.46); ROBUST; all rows n=132 med -103.00%
- **HOLD15 lane B | dex=pumpswap & source=gt_trend**: n= 63 win  61.9% avg   +1.54% med   +2.81%; halves median (2.88, 2.74); ROBUST; all rows n=163 med -101.14%
- **HOLD15 lane A | liq_mcap=>=.50 & clone=clone**: n= 41 win  70.7% avg   +1.21% med   +2.67%; halves median (4.07, 2.46); ROBUST; all rows n=94 med -103.00%
- **HOLD15 lane B | dex=pumpswap & filter_pass=F_block**: n= 78 win  62.8% avg   +0.46% med   +2.65%; halves median (2.42, 2.67); ROBUST; all rows n=185 med -91.49%
- **HOLD15 lane B | age_h=<1h & filter_pass=F_block**: n= 49 win  55.1% avg   +3.92% med   +2.63%; halves median (1.33, 2.63); ROBUST; all rows n=118 med -98.75%
- **HOLD15 lane B | dex=pumpswap**: n= 93 win  59.1% avg   +1.63% med   +2.46%; halves median (1.54, 2.63); ROBUST; all rows n=236 med -89.37%
- **HOLD15 lane B | dex=pumpswap & repeat_veto=no_tag**: n= 93 win  59.1% avg   +1.63% med   +2.46%; halves median (1.54, 2.63); ROBUST; all rows n=236 med -89.37%
- **HOLD15 lane B | repeat_veto=no_tag**: n= 94 win  58.5% avg   +0.52% med   +2.44%; halves median (0.67, 2.63); ROBUST; all rows n=239 med -88.47%
- **HOLD15 lane B | clone=not_clone**: n= 33 win  54.5% avg   +7.50% med   +2.42%; halves median (14.49, 1.32); ROBUST; all rows n=96 med -84.53%
- **HOLD15 lane B | dex=pumpswap & clone=not_clone**: n= 33 win  54.5% avg   +7.50% med   +2.42%; halves median (14.49, 1.32); ROBUST; all rows n=94 med -86.56%
- **HOLD15 lane B | clone=not_clone & repeat_veto=no_tag**: n= 33 win  54.5% avg   +7.50% med   +2.42%; halves median (14.49, 1.32); ROBUST; all rows n=96 med -84.53%
- **HOLD15 lane B | age_h=<1h & dex=pumpswap**: n= 59 win  54.2% avg   +7.38% med   +2.63%; halves median (-0.8, 2.85); not robust (one half <= 0); all rows n=156 med -93.39%
- **HOLD15 lane B | age_h=<1h**: n= 60 win  53.3% avg   +5.54% med   +2.54%; halves median (-1.9, 2.85); not robust (one half <= 0); all rows n=158 med -93.39%
- **HOLD15 lane B | age_h=<1h & repeat_veto=no_tag**: n= 60 win  53.3% avg   +5.54% med   +2.54%; halves median (-1.9, 2.85); not robust (one half <= 0); all rows n=158 med -93.39%

## 4. Best candidates (clean n>=30, ranked by median; single features and pairs)

By median (beware: a near-zero median with a very negative average = many flat trades plus a rug tail):
- TP30_S15_T30 lane B | liq_mcap=>=.50: n= 39 win  69.2% avg  -14.68% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & age_h=<1h: n= 30 win  73.3% avg   -9.00% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & dex=pumpswap: n= 38 win  71.1% avg  -12.36% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & source=gt_trend: n= 37 win  67.6% avg  -16.25% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & filter_pass=F_block: n= 39 win  69.2% avg  -14.68% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & repeat_veto=no_tag: n= 39 win  69.2% avg  -14.68% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | vol5m_share_1h=.10-.20 & filter_pass=F_block: n= 30 win  53.3% avg  -19.76% med  +27.00%; halves median (27.0, -27.05)
- TP30_S15_T30 lane B | p1h_pct=>=200 & source=gt_trend: n= 31 win  51.6% avg  -19.33% med  +27.00%; halves median (27.0, -27.04)
- TP30_S15_T30 lane B | age_h=<1h & filter_pass=F_block: n= 68 win  54.4% avg  -17.75% med  +27.00%; halves median (27.0, -23.94)
- QT20_S12 lane B | mcap=<50k: n= 33 win  75.8% avg   -4.51% med  +17.00%; halves median (17.0, 17.0)

By average (what the bankroll actually earns):
- HOLD15 lane B | clone=not_clone: n= 33 win  54.5% avg   +7.50% med   +2.42%; halves median (14.49, 1.32)
- HOLD15 lane B | dex=pumpswap & clone=not_clone: n= 33 win  54.5% avg   +7.50% med   +2.42%; halves median (14.49, 1.32)
- HOLD15 lane B | clone=not_clone & repeat_veto=no_tag: n= 33 win  54.5% avg   +7.50% med   +2.42%; halves median (14.49, 1.32)
- HOLD15 lane B | age_h=<1h & dex=pumpswap: n= 59 win  54.2% avg   +7.38% med   +2.63%; halves median (-0.8, 2.85)
- HOLD15 lane B | age_h=<1h & source=gt_trend: n= 43 win  58.1% avg   +6.52% med   +2.88%; halves median (3.71, 2.54)
- HOLD15 lane B | age_h=<1h: n= 60 win  53.3% avg   +5.54% med   +2.54%; halves median (-1.9, 2.85)
- HOLD15 lane B | age_h=<1h & repeat_veto=no_tag: n= 60 win  53.3% avg   +5.54% med   +2.54%; halves median (-1.9, 2.85)
- HOLD15 lane B | age_h=<1h & filter_pass=F_block: n= 49 win  55.1% avg   +3.92% med   +2.63%; halves median (1.33, 2.63)
- HOLD15 lane B | liq_mcap=>=.50 & clone=clone: n= 43 win  72.1% avg   +3.51% med   +2.81%; halves median (3.71, 2.65)
- HOLD15 lane B | liq_mcap=>=.50 & dex=pumpswap: n= 56 win  71.4% avg   +2.51% med   +2.81%; halves median (4.07, 2.54)

## 5. Single-feature buckets for the lane A ladder (clean, n>=10)

- mcap: >=5M: n=66 med -3.2% avg -4.3%; 1-5M: n=35 med -6.2% avg -13.2%; 250k-1M: n=50 med -25.2% avg -25.7%; 100-250k: n=54 med -29.7% avg -33.6%; 50-100k: n=121 med -30.2% avg -38.9%; <50k: n=35 med -52.7% avg -45.5%
- liq: >=150k: n=108 med -3.2% avg -8.5%; 60-150k: n=118 med -8.0% avg -32.6%; 20-30k: n=39 med -34.1% avg -35.1%; 30-60k: n=44 med -37.1% avg -44.7%; <20k: n=52 med -45.4% avg -39.4%
- liq_mcap: >=.50: n=110 med -3.0% avg -39.4%; <.05: n=32 med -3.7% avg -5.8%; .05-.10: n=36 med -6.6% avg -15.4%; .10-.20: n=79 med -16.2% avg -23.4%; .20-.50: n=104 med -30.3% avg -31.0%
- vol5m: >=250k: n=96 med -2.6% avg -32.8%; 50-100k: n=80 med -9.8% avg -21.9%; 25-50k: n=136 med -14.0% avg -20.0%; 100-250k: n=49 med -46.0% avg -51.5%
- vol1h_liq: <2: n=98 med -3.3% avg -6.7%; >=20: n=102 med -4.9% avg -38.0%; 10-20: n=66 med -29.2% avg -36.2%; 2-5: n=52 med -29.8% avg -32.3%; 5-10: n=43 med -37.7% avg -35.7%
- vol5m_share_1h: <.10: n=87 med -4.3% avg -24.3%; .10-.20: n=112 med -12.4% avg -32.0%; .20-.35: n=65 med -16.0% avg -30.9%; >=.35: n=97 med -25.7% avg -25.1%
- p1h_pct: 0-25: n=105 med -3.2% avg -18.8%; <0: n=64 med -4.3% avg -11.6%; 50-100: n=72 med -26.7% avg -32.0%; 25-50: n=40 med -30.6% avg -39.2%; 100-200: n=80 med -34.0% avg -44.4%
- age_h: 2-6h: n=21 med -2.5% avg -30.0%; >=7d: n=92 med -3.3% avg -4.6%; 1-7d: n=11 med -14.2% avg -13.8%; 6-24h: n=27 med -22.8% avg -24.8%; 1-2h: n=54 med -26.2% avg -39.4%; <1h: n=156 med -36.9% avg -39.4%
- hour_et: 00-06: n=68 med -7.5% avg -34.2%; 06-12: n=102 med -8.8% avg -20.9%; 12-18: n=88 med -15.6% avg -26.4%; 18-24: n=103 med -26.1% avg -32.6%
- dex: meteora: n=13 med -3.1% avg -3.9%; raydium-clmm: n=30 med -3.2% avg -3.4%; raydium: n=17 med -6.5% avg -6.9%; pumpswap: n=295 med -26.1% avg -32.8%
- source: gt_vol24: n=39 med -2.9% avg -21.7%; gt_trend: n=254 med -7.5% avg -28.4%; ds_profiles: n=58 med -37.0% avg -30.0%
- clone: not_clone: n=177 med -6.8% avg -20.8%; clone: n=184 med -25.9% avg -35.1%
- filter_pass: F_pass: n=145 med -6.2% avg -15.7%; F_block: n=216 med -26.4% avg -36.4%
- repeat_veto: repeat: n=91 med -8.7% avg -25.1%; no_tag: n=270 med -14.1% avg -29.1%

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

## 7. Notes for the 9 PM review

- Make at most one change. Prefer: (a) add a separately tracked paper variant for a ROBUST flagged combo; (b) otherwise leave entries alone and watch exits.csv fill in.
- Exit-policy comparisons are only valid within exits.csv (same entries, same path). The scanner ladders in section 1 are a different, larger sample.
- Gate for anything real is unchanged: 30+ clean closed, positive avg AND median, plus explicit human sign-off.
