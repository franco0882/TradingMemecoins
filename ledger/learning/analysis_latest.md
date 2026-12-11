# Learning-book analysis (2026-12-10 23:29 EST)

Paper only. All nets are after the 3% fee and 2% stop slippage. Judge on CLEAN rows (no >10 min scanner gap while open). Flag rule: clean n>=30, median>0 AND average>0. ROBUST = both chronological halves also median>0. Bucket edges were chosen before looking; with ~100 buckets tested, expect a few false positives, so a flag is a candidate for a separate paper variant, never a live change.

Data: 2002 closed scanner rows (768 clean, 22 artifacts excluded), 4439 exit-policy results (1293 clean), 174 closed learning trades (50 clean), 824 scanner runs.

## 1. Exit policies (clean)

| policy | lane | clean: n / win% / avg / median | stress med (-2%) | all rows: n / median | rugs |
|---|---|---|---|---|---|
| BE15_TR25 | A | n= 58 win   5.2% avg  -62.44% med  -64.82% | -66.82 | 311 / -95.28% | 125 |
| BE15_TR25 | B | n= 70 win   7.1% avg  -62.14% med  -64.82% | -66.82 | 232 / -102.09% | 104 |
| HALF20_RUN | A | n= 63 win   6.3% avg  -56.39% med  -52.72% | -54.72 | 313 / -64.91% | 128 |
| HALF20_RUN | B | n= 73 win   5.5% avg  -58.65% med  -53.27% | -55.27 | 237 / -101.15% | 109 |
| HOLD15 | A | n=107 win  45.8% avg  -12.91% med   -2.32% | -4.32 | 323 / -22.13% | 96 |
| HOLD15 | B | n= 93 win  58.1% avg   +0.38% med   +2.42% | 0.42 | 234 / -89.37% | 74 |
| HOLD60 | A | n= 17 win   0.0% avg -103.00% med -103.00% | -105.0 | 286 / -100.19% | 125 |
| HOLD60 | B | n= 14 win   0.0% avg -103.00% med -103.00% | -105.0 | 190 / -103.00% | 97 |
| LADDER_A | A | n=109 win  31.2% avg  -31.34% med   -8.79% | -10.79 | 339 / -47.00% | 114 |
| LADDER_A | B | n=101 win  27.7% avg  -42.66% med  -34.21% | -36.21 | 262 / -99.89% | 99 |
| LADDER_A(scanner) | A | n=358 win  20.9% avg  -28.27% med  -13.98% | -15.98 | 726 / -27.65% | 223 |
| LADDER_B(scanner) | B | n=226 win  15.0% avg  -57.06% med  -74.32% | -76.32 | 545 / -102.54% | 288 |
| LADDER_R(scanner) | R | n=184 win   2.7% avg  -72.84% med  -83.96% | -85.96 | 724 / -71.78% | 206 |
| QT20_S12 | A | n= 97 win  42.3% avg  -28.49% med  -20.48% | -22.48 | 320 / -38.48% | 110 |
| QT20_S12 | B | n=127 win  45.7% avg  -26.12% med  -19.22% | -21.22 | 251 / -86.81% | 86 |
| TP30_S15_T30 | A | n= 90 win  40.0% avg  -29.39% med  -25.02% | -27.02 | 319 / -44.68% | 108 |
| TP30_S15_T30 | B | n=116 win  43.1% avg  -27.19% med  -22.59% | -24.59 | 246 / -97.50% | 83 |
| TP50_S25 | A | n= 70 win  28.6% avg  -40.00% med  -53.00% | -55.0 | 318 / -88.03% | 123 |
| TP50_S25 | B | n= 88 win  33.0% avg  -35.96% med  -47.22% | -49.22 | 243 / -101.65% | 101 |

## 2. Learning-book strategies (clean closed)

- A-FULLPASS: n= 11 win  36.4% avg   -9.74% med   -3.21%
- A-FULLPASS-F: n=  5 win  20.0% avg   -1.49% med   -3.21%
- A-FULLPASS-V4: n=  1 win 100.0% avg  +27.00% med  +27.00%
- A-NEARMISS: n= 14 win  14.3% avg  -27.45% med  -26.79%
- A-NEARMISS-F: n=  6 win   0.0% avg  -46.79% med  -53.05%
- A-NEARMISS-V4: n=  6 win  33.3% avg  -15.51% med  -29.61%
- B-SHADOW: n=  7 win   0.0% avg  -56.55% med  -49.88%

## 3. Flagged bucket + policy combos (clean n>=30, median>0 and avg>0)

- **HOLD15 lane B | age_h=<1h & source=gt_trend**: n= 43 win  58.1% avg   +6.52% med   +2.88%; halves median (3.71, 2.54); ROBUST; all rows n=112 med -101.62%
- **HOLD15 lane B | liq_mcap=>=.50 & source=gt_trend**: n= 48 win  66.7% avg   +0.22% med   +2.84%; halves median (4.92, 2.54); ROBUST; all rows n=107 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50**: n= 57 win  70.2% avg   +0.66% med   +2.81%; halves median (4.07, 2.46); ROBUST; all rows n=129 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50 & dex=pumpswap**: n= 56 win  71.4% avg   +2.51% med   +2.81%; halves median (4.07, 2.54); ROBUST; all rows n=128 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50 & clone=clone**: n= 43 win  72.1% avg   +3.51% med   +2.81%; halves median (3.71, 2.65); ROBUST; all rows n=98 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50 & filter_pass=F_block**: n= 57 win  70.2% avg   +0.66% med   +2.81%; halves median (4.07, 2.46); ROBUST; all rows n=129 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50 & repeat_veto=no_tag**: n= 57 win  70.2% avg   +0.66% med   +2.81%; halves median (4.07, 2.46); ROBUST; all rows n=129 med -103.00%
- **HOLD15 lane B | dex=pumpswap & source=gt_trend**: n= 63 win  61.9% avg   +1.54% med   +2.81%; halves median (2.88, 2.74); ROBUST; all rows n=160 med -101.30%
- **HOLD15 lane A | liq_mcap=>=.50 & clone=clone**: n= 41 win  70.7% avg   +1.21% med   +2.67%; halves median (4.07, 2.46); ROBUST; all rows n=92 med -103.00%
- **HOLD15 lane B | dex=pumpswap & filter_pass=F_block**: n= 77 win  62.3% avg   +0.29% med   +2.63%; halves median (1.54, 2.67); ROBUST; all rows n=181 med -91.49%
- **HOLD15 lane B | age_h=<1h & filter_pass=F_block**: n= 48 win  54.2% avg   +3.72% med   +2.54%; halves median (1.33, 2.54); ROBUST; all rows n=115 med -100.00%
- **HOLD15 lane B | dex=pumpswap**: n= 92 win  58.7% avg   +1.51% med   +2.44%; halves median (1.54, 2.54); ROBUST; all rows n=231 med -90.26%
- **HOLD15 lane B | dex=pumpswap & repeat_veto=no_tag**: n= 92 win  58.7% avg   +1.51% med   +2.44%; halves median (1.54, 2.54); ROBUST; all rows n=231 med -90.26%
- **HOLD15 lane B | clone=not_clone**: n= 33 win  54.5% avg   +7.50% med   +2.42%; halves median (14.49, 1.32); ROBUST; all rows n=93 med -83.23%
- **HOLD15 lane B | repeat_veto=no_tag**: n= 93 win  58.1% avg   +0.38% med   +2.42%; halves median (1.54, 2.46); ROBUST; all rows n=234 med -89.37%
- **HOLD15 lane B | dex=pumpswap & clone=not_clone**: n= 33 win  54.5% avg   +7.50% med   +2.42%; halves median (14.49, 1.32); ROBUST; all rows n=91 med -85.82%
- **HOLD15 lane B | clone=not_clone & repeat_veto=no_tag**: n= 33 win  54.5% avg   +7.50% med   +2.42%; halves median (14.49, 1.32); ROBUST; all rows n=93 med -83.23%
- **HOLD15 lane B | age_h=<1h & dex=pumpswap**: n= 58 win  53.4% avg   +7.28% med   +2.54%; halves median (-0.8, 2.63); not robust (one half <= 0); all rows n=152 med -95.83%
- **HOLD15 lane B | age_h=<1h**: n= 59 win  52.5% avg   +5.41% med   +2.46%; halves median (-0.8, 2.54); not robust (one half <= 0); all rows n=154 med -95.83%
- **HOLD15 lane B | age_h=<1h & repeat_veto=no_tag**: n= 59 win  52.5% avg   +5.41% med   +2.46%; halves median (-0.8, 2.54); not robust (one half <= 0); all rows n=154 med -95.83%

## 4. Best candidates (clean n>=30, ranked by median; single features and pairs)

By median (beware: a near-zero median with a very negative average = many flat trades plus a rug tail):
- TP30_S15_T30 lane B | liq_mcap=>=.50: n= 37 win  67.6% avg  -16.94% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & dex=pumpswap: n= 36 win  69.4% avg  -14.55% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & source=gt_trend: n= 35 win  65.7% avg  -18.72% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & filter_pass=F_block: n= 37 win  67.6% avg  -16.94% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & repeat_veto=no_tag: n= 37 win  67.6% avg  -16.94% med  +27.00%; halves median (27.0, 27.0)
- QT20_S12 lane B | mcap=<50k: n= 31 win  74.2% avg   -5.90% med  +17.00%; halves median (17.0, 17.0)
- QT20_S12 lane B | liq_mcap=>=.50: n= 39 win  69.2% avg  -17.76% med  +17.00%; halves median (17.0, 17.0)
- QT20_S12 lane B | vol5m=<25k: n= 31 win  51.6% avg   -7.97% med  +17.00%; halves median (17.0, -17.75)
- QT20_S12 lane B | vol5m=25-50k: n= 36 win  52.8% avg  -15.27% med  +17.00%; halves median (17.0, -0.01)
- QT20_S12 lane B | p1h_pct=50-100: n= 31 win  51.6% avg  -17.41% med  +17.00%; halves median (-17.21, 17.0)

By average (what the bankroll actually earns):
- HOLD15 lane B | clone=not_clone: n= 33 win  54.5% avg   +7.50% med   +2.42%; halves median (14.49, 1.32)
- HOLD15 lane B | dex=pumpswap & clone=not_clone: n= 33 win  54.5% avg   +7.50% med   +2.42%; halves median (14.49, 1.32)
- HOLD15 lane B | clone=not_clone & repeat_veto=no_tag: n= 33 win  54.5% avg   +7.50% med   +2.42%; halves median (14.49, 1.32)
- HOLD15 lane B | age_h=<1h & dex=pumpswap: n= 58 win  53.4% avg   +7.28% med   +2.54%; halves median (-0.8, 2.63)
- HOLD15 lane B | age_h=<1h & source=gt_trend: n= 43 win  58.1% avg   +6.52% med   +2.88%; halves median (3.71, 2.54)
- HOLD15 lane B | age_h=<1h: n= 59 win  52.5% avg   +5.41% med   +2.46%; halves median (-0.8, 2.54)
- HOLD15 lane B | age_h=<1h & repeat_veto=no_tag: n= 59 win  52.5% avg   +5.41% med   +2.46%; halves median (-0.8, 2.54)
- HOLD15 lane B | age_h=<1h & filter_pass=F_block: n= 48 win  54.2% avg   +3.72% med   +2.54%; halves median (1.33, 2.54)
- HOLD15 lane B | liq_mcap=>=.50 & clone=clone: n= 43 win  72.1% avg   +3.51% med   +2.81%; halves median (3.71, 2.65)
- HOLD15 lane B | liq_mcap=>=.50 & dex=pumpswap: n= 56 win  71.4% avg   +2.51% med   +2.81%; halves median (4.07, 2.54)

## 5. Single-feature buckets for the lane A ladder (clean, n>=10)

- mcap: >=5M: n=66 med -3.2% avg -4.3%; 1-5M: n=33 med -6.9% avg -14.1%; 250k-1M: n=50 med -25.2% avg -25.7%; 100-250k: n=53 med -29.8% avg -33.8%; 50-100k: n=121 med -30.2% avg -38.9%; <50k: n=35 med -52.7% avg -45.5%
- liq: >=150k: n=107 med -3.2% avg -8.6%; 60-150k: n=117 med -8.8% avg -32.9%; 20-30k: n=39 med -34.1% avg -35.1%; 30-60k: n=43 med -37.7% avg -45.1%; <20k: n=52 med -45.4% avg -39.4%
- liq_mcap: >=.50: n=109 med -3.0% avg -39.8%; <.05: n=31 med -4.0% avg -6.1%; .05-.10: n=36 med -6.6% avg -15.4%; .10-.20: n=78 med -15.1% avg -23.3%; .20-.50: n=104 med -30.3% avg -31.0%
- vol5m: >=250k: n=96 med -2.6% avg -32.8%; 50-100k: n=79 med -8.8% avg -21.8%; 25-50k: n=135 med -14.0% avg -20.2%; 100-250k: n=48 med -46.1% avg -52.7%
- vol1h_liq: <2: n=97 med -3.4% avg -6.8%; >=20: n=102 med -4.9% avg -38.0%; 2-5: n=52 med -29.8% avg -32.3%; 10-20: n=65 med -30.2% avg -36.4%; 5-10: n=42 med -38.6% avg -36.7%
- vol5m_share_1h: <.10: n=86 med -4.3% avg -24.6%; .10-.20: n=110 med -12.4% avg -32.4%; .20-.35: n=65 med -16.0% avg -30.9%; >=.35: n=97 med -25.7% avg -25.1%
- p1h_pct: 0-25: n=103 med -3.2% avg -19.2%; <0: n=64 med -4.3% avg -11.6%; 50-100: n=72 med -26.7% avg -32.0%; 25-50: n=40 med -30.6% avg -39.2%; 100-200: n=79 med -34.1% avg -44.7%
- age_h: 2-6h: n=21 med -2.5% avg -30.0%; >=7d: n=91 med -3.3% avg -4.7%; 1-7d: n=11 med -14.2% avg -13.8%; 6-24h: n=26 med -24.0% avg -25.9%; 1-2h: n=53 med -26.2% avg -39.6%; <1h: n=156 med -36.9% avg -39.4%
- hour_et: 00-06: n=68 med -7.5% avg -34.2%; 06-12: n=101 med -8.8% avg -21.2%; 12-18: n=87 med -16.3% avg -26.6%; 18-24: n=102 med -26.1% avg -32.7%
- dex: meteora: n=12 med -3.2% avg -4.0%; raydium-clmm: n=30 med -3.2% avg -3.4%; raydium: n=17 med -6.5% avg -6.9%; pumpswap: n=293 med -26.2% avg -33.0%
- source: gt_vol24: n=39 med -2.9% avg -21.7%; gt_trend: n=251 med -7.6% avg -28.6%; ds_profiles: n=58 med -37.0% avg -30.0%
- clone: not_clone: n=174 med -6.9% avg -21.0%; clone: n=184 med -25.9% avg -35.1%
- filter_pass: F_pass: n=143 med -6.2% avg -15.8%; F_block: n=215 med -26.5% avg -36.5%
- repeat_veto: repeat: n=91 med -8.7% avg -25.1%; no_tag: n=267 med -14.2% avg -29.3%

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
