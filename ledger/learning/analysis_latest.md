# Learning-book analysis (2026-11-30 21:37 EST)

Paper only. All nets are after the 3% fee and 2% stop slippage. Judge on CLEAN rows (no >10 min scanner gap while open). Flag rule: clean n>=30, median>0 AND average>0. ROBUST = both chronological halves also median>0. Bucket edges were chosen before looking; with ~100 buckets tested, expect a few false positives, so a flag is a candidate for a separate paper variant, never a live change.

Data: 1592 closed scanner rows (661 clean, 17 artifacts excluded), 3151 exit-policy results (913 clean), 154 closed learning trades (49 clean), 724 scanner runs.

## 1. Exit policies (clean)

| policy | lane | clean: n / win% / avg / median | stress med (-2%) | all rows: n / median | rugs |
|---|---|---|---|---|---|
| BE15_TR25 | A | n= 39 win   7.7% avg  -56.76% med  -54.53% | -56.53 | 213 / -87.75% | 79 |
| BE15_TR25 | B | n= 53 win   9.4% avg  -60.97% med  -69.22% | -71.22 | 176 / -101.87% | 77 |
| HALF20_RUN | A | n= 42 win   9.5% avg  -52.35% med  -45.36% | -47.36 | 214 / -50.59% | 81 |
| HALF20_RUN | B | n= 56 win   7.1% avg  -57.16% med  -50.32% | -52.32 | 180 / -100.95% | 81 |
| HOLD15 | A | n= 62 win  45.2% avg   -4.73% med   -2.29% | -4.29 | 214 / -10.04% | 56 |
| HOLD15 | B | n= 60 win  58.3% avg  +10.73% med   +2.84% | 0.84 | 169 / -85.82% | 52 |
| HOLD60 | A | n=  8 win   0.0% avg -103.00% med -103.00% | -105.0 | 194 / -96.56% | 78 |
| HOLD60 | B | n=  9 win   0.0% avg -103.00% med -103.00% | -105.0 | 141 / -103.00% | 70 |
| LADDER_A | A | n= 64 win  29.7% avg  -32.06% med  -25.49% | -27.49 | 224 / -39.97% | 68 |
| LADDER_A | B | n= 66 win  22.7% avg  -48.58% med  -43.52% | -45.52 | 191 / -100.01% | 71 |
| LADDER_A(scanner) | A | n=305 win  19.3% avg  -26.38% med  -13.96% | -15.96 | 588 / -24.88% | 154 |
| LADDER_B(scanner) | B | n=204 win  16.2% avg  -54.29% med  -68.25% | -70.25 | 441 / -101.14% | 211 |
| LADDER_R(scanner) | R | n=152 win   2.6% avg  -71.28% med  -74.13% | -76.13 | 557 / -63.61% | 135 |
| QT20_S12 | A | n= 70 win  48.6% avg  -23.67% med  -18.64% | -20.64 | 220 / -29.66% | 67 |
| QT20_S12 | B | n=102 win  49.0% avg  -24.08% med  -17.70% | -19.7 | 192 / -72.27% | 61 |
| TP30_S15_T30 | A | n= 65 win  46.2% avg  -23.09% med  -20.48% | -22.48 | 219 / -28.04% | 64 |
| TP30_S15_T30 | B | n= 94 win  46.8% avg  -23.84% med  -20.59% | -22.59 | 188 / -79.79% | 57 |
| TP50_S25 | A | n= 51 win  33.3% avg  -31.64% med  -41.48% | -43.48 | 219 / -78.35% | 78 |
| TP50_S25 | B | n= 72 win  37.5% avg  -29.81% med  -41.91% | -43.91 | 186 / -101.55% | 74 |

## 2. Learning-book strategies (clean closed)

- A-FULLPASS: n= 11 win  36.4% avg   -9.74% med   -3.21%
- A-FULLPASS-F: n=  5 win  20.0% avg   -1.49% med   -3.21%
- A-FULLPASS-V4: n=  1 win 100.0% avg  +27.00% med  +27.00%
- A-NEARMISS: n= 14 win  14.3% avg  -27.45% med  -26.79%
- A-NEARMISS-F: n=  6 win   0.0% avg  -46.79% med  -53.05%
- A-NEARMISS-V4: n=  5 win  40.0% avg  -13.58% med  -34.06%
- B-SHADOW: n=  7 win   0.0% avg  -56.55% med  -49.88%

## 3. Flagged bucket + policy combos (clean n>=30, median>0 and avg>0)

- **HOLD15 lane B | dex=pumpswap & source=gt_trend**: n= 38 win  60.5% avg  +16.22% med   +4.81%; halves median (3.71, 5.41); ROBUST; all rows n=113 med -101.60%
- **HOLD15 lane B | liq_mcap=>=.50 & dex=pumpswap**: n= 32 win  75.0% avg  +18.54% med   +4.74%; halves median (4.07, 5.3); ROBUST; all rows n=87 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50**: n= 33 win  72.7% avg  +14.85% med   +4.43%; halves median (4.07, 5.19); ROBUST; all rows n=88 med -103.00%
- **HOLD15 lane B | source=gt_trend**: n= 39 win  59.0% avg  +13.16% med   +4.43%; halves median (3.71, 5.3); ROBUST; all rows n=114 med -101.62%
- **HOLD15 lane B | liq_mcap=>=.50 & filter_pass=F_block**: n= 33 win  72.7% avg  +14.85% med   +4.43%; halves median (4.07, 5.19); ROBUST; all rows n=88 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50 & repeat_veto=no_tag**: n= 33 win  72.7% avg  +14.85% med   +4.43%; halves median (4.07, 5.19); ROBUST; all rows n=88 med -103.00%
- **HOLD15 lane B | source=gt_trend & repeat_veto=no_tag**: n= 39 win  59.0% avg  +13.16% med   +4.43%; halves median (3.71, 5.3); ROBUST; all rows n=114 med -101.62%
- **HOLD15 lane B | age_h=<1h & source=gt_trend**: n= 33 win  57.6% avg  +13.67% med   +3.71%; halves median (4.07, 2.46); ROBUST; all rows n=92 med -101.59%
- **HOLD15 lane B | source=gt_trend & filter_pass=F_block**: n= 35 win  57.1% avg   +3.92% med   +3.71%; halves median (2.88, 5.3); ROBUST; all rows n=97 med -103.00%
- **HOLD15 lane B | dex=pumpswap & clone=clone**: n= 36 win  61.1% avg  +12.25% med   +3.29%; halves median (4.07, 1.56); ROBUST; all rows n=97 med -100.00%
- **HOLD15 lane B | dex=pumpswap & filter_pass=F_block**: n= 46 win  63.0% avg  +12.71% med   +3.29%; halves median (3.71, 2.81); ROBUST; all rows n=123 med -91.49%
- **HOLD15 lane B | dex=pumpswap**: n= 59 win  59.3% avg  +12.66% med   +2.88%; halves median (3.71, 2.63); ROBUST; all rows n=166 med -86.56%
- **HOLD15 lane B | clone=clone**: n= 37 win  59.5% avg   +9.14% med   +2.88%; halves median (4.07, 0.67); ROBUST; all rows n=98 med -100.53%
- **HOLD15 lane B | filter_pass=F_block**: n= 47 win  61.7% avg  +10.25% med   +2.88%; halves median (3.71, 2.63); ROBUST; all rows n=124 med -95.75%
- **HOLD15 lane B | age_h=<1h & dex=pumpswap**: n= 45 win  53.3% avg  +14.24% med   +2.88%; halves median (3.29, 2.46); ROBUST; all rows n=125 med -85.82%
- **HOLD15 lane B | age_h=<1h & filter_pass=F_block**: n= 35 win  54.3% avg  +11.36% med   +2.88%; halves median (3.71, 1.12); ROBUST; all rows n=91 med -91.49%
- **HOLD15 lane B | dex=pumpswap & repeat_veto=no_tag**: n= 59 win  59.3% avg  +12.66% med   +2.88%; halves median (3.71, 2.63); ROBUST; all rows n=166 med -86.56%
- **HOLD15 lane B | clone=clone & filter_pass=F_block**: n= 37 win  59.5% avg   +9.14% med   +2.88%; halves median (4.07, 0.67); ROBUST; all rows n=98 med -100.53%
- **HOLD15 lane B | clone=clone & repeat_veto=no_tag**: n= 37 win  59.5% avg   +9.14% med   +2.88%; halves median (4.07, 0.67); ROBUST; all rows n=98 med -100.53%
- **HOLD15 lane B | filter_pass=F_block & repeat_veto=no_tag**: n= 47 win  61.7% avg  +10.25% med   +2.88%; halves median (3.71, 2.63); ROBUST; all rows n=124 med -95.75%
- **HOLD15 lane B | repeat_veto=no_tag**: n= 60 win  58.3% avg  +10.73% med   +2.84%; halves median (3.29, 2.63); ROBUST; all rows n=169 med -85.82%
- **HOLD15 lane B | age_h=<1h**: n= 46 win  52.2% avg  +11.70% med   +2.67%; halves median (2.88, 2.46); ROBUST; all rows n=127 med -85.82%
- **HOLD15 lane B | age_h=<1h & clone=clone**: n= 30 win  53.3% avg   +7.79% med   +2.67%; halves median (2.88, 2.46); ROBUST; all rows n=74 med -95.75%
- **HOLD15 lane B | age_h=<1h & repeat_veto=no_tag**: n= 46 win  52.2% avg  +11.70% med   +2.67%; halves median (2.88, 2.46); ROBUST; all rows n=127 med -85.82%
- **HOLD15 lane A | dex=pumpswap & clone=clone**: n= 37 win  54.1% avg   +7.13% med   +0.67%; halves median (0.28, 0.67); ROBUST; all rows n=109 med -46.47%
- **HOLD15 lane A | dex=pumpswap & filter_pass=F_block**: n= 44 win  54.5% avg   +1.98% med   +1.54%; halves median (-1.56, 2.63); not robust (one half <= 0); all rows n=131 med -46.47%
- **HOLD15 lane A | filter_pass=F_block**: n= 45 win  53.3% avg   +1.88% med   +0.67%; halves median (-2.42, 2.46); not robust (one half <= 0); all rows n=135 med -44.29%
- **HOLD15 lane A | filter_pass=F_block & repeat_veto=no_tag**: n= 45 win  53.3% avg   +1.88% med   +0.67%; halves median (-2.42, 2.46); not robust (one half <= 0); all rows n=135 med -44.29%
- **HOLD15 lane A | clone=clone**: n= 38 win  52.6% avg   +6.88% med   +0.47%; halves median (-2.32, 0.67); not robust (one half <= 0); all rows n=112 med -44.59%
- **HOLD15 lane A | clone=clone & filter_pass=F_block**: n= 38 win  52.6% avg   +6.88% med   +0.47%; halves median (-2.32, 0.67); not robust (one half <= 0); all rows n=112 med -44.59%
- **HOLD15 lane A | clone=clone & repeat_veto=no_tag**: n= 38 win  52.6% avg   +6.88% med   +0.47%; halves median (-2.32, 0.67); not robust (one half <= 0); all rows n=112 med -44.59%

## 4. Best candidates (clean n>=30, ranked by median; single features and pairs)

By median (beware: a near-zero median with a very negative average = many flat trades plus a rug tail):
- TP30_S15_T30 lane B | liq_mcap=>=.50: n= 30 win  76.7% avg   -5.52% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | filter_pass=F_block: n= 61 win  55.7% avg  -17.78% med  +27.00%; halves median (27.0, -20.82)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & filter_pass=F_block: n= 30 win  76.7% avg   -5.52% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & repeat_veto=no_tag: n= 30 win  76.7% avg   -5.52% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | age_h=<1h & filter_pass=F_block: n= 51 win  54.9% avg  -18.49% med  +27.00%; halves median (27.0, -30.71)
- TP30_S15_T30 lane B | dex=pumpswap & filter_pass=F_block: n= 60 win  56.7% avg  -16.35% med  +27.00%; halves median (27.0, -20.65)
- TP30_S15_T30 lane B | filter_pass=F_block & repeat_veto=no_tag: n= 61 win  55.7% avg  -17.78% med  +27.00%; halves median (27.0, -20.82)
- TP30_S15_T30 lane B | source=gt_trend & filter_pass=F_block: n= 48 win  54.2% avg  -21.74% med  +18.77%; halves median (27.0, -24.5)
- QT20_S12 lane B | liq_mcap=>=.50: n= 31 win  77.4% avg   -7.38% med  +17.00%; halves median (17.0, 17.0)
- QT20_S12 lane B | source=gt_trend: n= 70 win  52.9% avg  -28.17% med  +17.00%; halves median (17.0, -33.26)

By average (what the bankroll actually earns):
- HOLD15 lane B | liq_mcap=>=.50 & dex=pumpswap: n= 32 win  75.0% avg  +18.54% med   +4.74%; halves median (4.07, 5.3)
- HOLD15 lane B | dex=pumpswap & source=gt_trend: n= 38 win  60.5% avg  +16.22% med   +4.81%; halves median (3.71, 5.41)
- HOLD15 lane B | liq_mcap=>=.50: n= 33 win  72.7% avg  +14.85% med   +4.43%; halves median (4.07, 5.19)
- HOLD15 lane B | liq_mcap=>=.50 & filter_pass=F_block: n= 33 win  72.7% avg  +14.85% med   +4.43%; halves median (4.07, 5.19)
- HOLD15 lane B | liq_mcap=>=.50 & repeat_veto=no_tag: n= 33 win  72.7% avg  +14.85% med   +4.43%; halves median (4.07, 5.19)
- HOLD15 lane B | age_h=<1h & dex=pumpswap: n= 45 win  53.3% avg  +14.24% med   +2.88%; halves median (3.29, 2.46)
- HOLD15 lane B | age_h=<1h & source=gt_trend: n= 33 win  57.6% avg  +13.67% med   +3.71%; halves median (4.07, 2.46)
- HOLD15 lane B | source=gt_trend: n= 39 win  59.0% avg  +13.16% med   +4.43%; halves median (3.71, 5.3)
- HOLD15 lane B | source=gt_trend & repeat_veto=no_tag: n= 39 win  59.0% avg  +13.16% med   +4.43%; halves median (3.71, 5.3)
- HOLD15 lane B | dex=pumpswap & filter_pass=F_block: n= 46 win  63.0% avg  +12.71% med   +3.29%; halves median (3.71, 2.81)

## 5. Single-feature buckets for the lane A ladder (clean, n>=10)

- mcap: >=5M: n=58 med -3.2% avg -4.2%; 1-5M: n=33 med -6.9% avg -14.1%; 250k-1M: n=46 med -25.4% avg -26.5%; 100-250k: n=39 med -29.7% avg -29.0%; 50-100k: n=97 med -30.2% avg -36.6%; <50k: n=32 med -51.1% avg -44.9%
- liq: >=150k: n=87 med -3.2% avg -6.7%; 60-150k: n=97 med -7.2% avg -29.0%; 20-30k: n=34 med -31.3% avg -33.0%; 30-60k: n=41 med -37.7% avg -43.9%; <20k: n=46 med -44.4% avg -37.8%
- liq_mcap: >=.50: n=79 med -3.3% avg -38.4%; <.05: n=29 med -3.4% avg -5.6%; .05-.10: n=35 med -6.9% avg -16.0%; .10-.20: n=68 med -15.1% avg -23.3%; .20-.50: n=94 med -30.1% avg -28.9%
- vol5m: >=250k: n=68 med -2.9% avg -30.1%; 50-100k: n=75 med -8.8% avg -21.4%; 25-50k: n=119 med -12.6% avg -18.3%; 100-250k: n=43 med -44.7% avg -51.7%
- vol1h_liq: <2: n=88 med -3.3% avg -6.4%; >=20: n=71 med -7.3% avg -36.2%; 10-20: n=58 med -28.7% avg -35.9%; 2-5: n=48 med -29.8% avg -30.1%; 5-10: n=40 med -35.9% avg -34.7%
- vol5m_share_1h: <.10: n=67 med -4.4% avg -20.4%; .10-.20: n=87 med -7.3% avg -30.7%; .20-.35: n=57 med -16.0% avg -30.1%; >=.35: n=94 med -25.3% avg -24.3%
- p1h_pct: 0-25: n=84 med -3.7% avg -18.6%; <0: n=62 med -4.1% avg -11.5%; 50-100: n=65 med -26.6% avg -29.9%; 25-50: n=24 med -31.1% avg -35.8%; 100-200: n=70 med -32.2% avg -42.4%
- age_h: >=7d: n=83 med -3.3% avg -4.8%; 2-6h: n=14 med -9.3% avg -24.0%; 6-24h: n=23 med -14.0% avg -19.2%; 1-7d: n=11 med -14.2% avg -13.8%; 1-2h: n=40 med -29.0% avg -41.0%; <1h: n=134 med -35.0% avg -37.9%
- hour_et: 00-06: n=60 med -6.2% avg -30.7%; 06-12: n=93 med -8.7% avg -19.1%; 12-18: n=70 med -22.4% avg -28.6%; 18-24: n=82 med -23.8% avg -29.6%
- dex: raydium-clmm: n=27 med -3.2% avg -3.4%; meteora: n=11 med -3.2% avg -4.0%; raydium: n=14 med -6.8% avg -7.8%; pumpswap: n=247 med -25.8% avg -30.8%
- source: gt_vol24: n=33 med -3.1% avg -19.6%; gt_trend: n=208 med -7.3% avg -26.4%; ds_profiles: n=55 med -34.2% avg -28.2%
- clone: not_clone: n=155 med -7.6% avg -19.6%; clone: n=150 med -25.5% avg -33.4%
- filter_pass: F_pass: n=134 med -6.4% avg -16.1%; F_block: n=171 med -26.1% avg -34.5%
- repeat_veto: repeat: n=91 med -8.7% avg -25.1%; no_tag: n=214 med -14.1% avg -26.9%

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
