# Learning-book analysis (2026-12-06 21:41 EST)

Paper only. All nets are after the 3% fee and 2% stop slippage. Judge on CLEAN rows (no >10 min scanner gap while open). Flag rule: clean n>=30, median>0 AND average>0. ROBUST = both chronological halves also median>0. Bucket edges were chosen before looking; with ~100 buckets tested, expect a few false positives, so a flag is a candidate for a separate paper variant, never a live change.

Data: 1827 closed scanner rows (713 clean, 17 artifacts excluded), 3852 exit-policy results (1115 clean), 168 closed learning trades (50 clean), 786 scanner runs.

## 1. Exit policies (clean)

| policy | lane | clean: n / win% / avg / median | stress med (-2%) | all rows: n / median | rugs |
|---|---|---|---|---|---|
| BE15_TR25 | A | n= 48 win   6.2% avg  -60.10% med  -64.68% | -66.68 | 268 / -88.03% | 102 |
| BE15_TR25 | B | n= 61 win   8.2% avg  -61.39% med  -64.73% | -66.73 | 204 / -101.81% | 87 |
| HALF20_RUN | A | n= 51 win   7.8% avg  -54.65% med  -52.72% | -54.72 | 270 / -59.25% | 105 |
| HALF20_RUN | B | n= 64 win   6.2% avg  -57.45% med  -53.00% | -55.0 | 209 / -101.05% | 92 |
| HOLD15 | A | n= 89 win  47.2% avg   -9.29% med   -2.03% | -4.03 | 278 / -14.23% | 76 |
| HOLD15 | B | n= 80 win  60.0% avg   +4.72% med   +2.54% | 0.54 | 204 / -80.50% | 60 |
| HOLD60 | A | n= 12 win   0.0% avg -103.00% med -103.00% | -105.0 | 245 / -96.36% | 101 |
| HOLD60 | B | n= 11 win   0.0% avg -103.00% med -103.00% | -105.0 | 164 / -103.00% | 80 |
| LADDER_A | A | n= 90 win  33.3% avg  -29.56% med   -6.91% | -8.91 | 288 / -43.08% | 89 |
| LADDER_A | B | n= 85 win  28.2% avg  -43.56% med  -35.27% | -37.27 | 226 / -99.53% | 80 |
| LADDER_A(scanner) | A | n=333 win  21.3% avg  -26.26% med   -9.57% | -11.57 | 670 / -26.50% | 193 |
| LADDER_B(scanner) | B | n=214 win  15.9% avg  -54.92% med  -68.25% | -70.25 | 497 / -101.75% | 251 |
| LADDER_R(scanner) | R | n=166 win   3.0% avg  -71.33% med  -73.00% | -75.0 | 654 / -67.96% | 177 |
| QT20_S12 | A | n= 84 win  47.6% avg  -25.15% med  -18.86% | -20.86 | 278 / -33.69% | 89 |
| QT20_S12 | B | n=115 win  47.8% avg  -24.86% med  -18.20% | -20.2 | 223 / -81.90% | 71 |
| TP30_S15_T30 | A | n= 77 win  45.5% avg  -24.75% med  -20.71% | -22.71 | 276 / -33.69% | 86 |
| TP30_S15_T30 | B | n=105 win  45.7% avg  -24.79% med  -20.71% | -22.71 | 218 / -87.22% | 67 |
| TP50_S25 | A | n= 61 win  32.8% avg  -34.27% med  -46.03% | -48.03 | 275 / -78.35% | 100 |
| TP50_S25 | B | n= 82 win  35.4% avg  -32.21% med  -43.52% | -45.52 | 215 / -101.60% | 84 |

## 2. Learning-book strategies (clean closed)

- A-FULLPASS: n= 11 win  36.4% avg   -9.74% med   -3.21%
- A-FULLPASS-F: n=  5 win  20.0% avg   -1.49% med   -3.21%
- A-FULLPASS-V4: n=  1 win 100.0% avg  +27.00% med  +27.00%
- A-NEARMISS: n= 14 win  14.3% avg  -27.45% med  -26.79%
- A-NEARMISS-F: n=  6 win   0.0% avg  -46.79% med  -53.05%
- A-NEARMISS-V4: n=  6 win  33.3% avg  -15.51% med  -29.61%
- B-SHADOW: n=  7 win   0.0% avg  -56.55% med  -49.88%

## 3. Flagged bucket + policy combos (clean n>=30, median>0 and avg>0)

- **HOLD15 lane B | clone=not_clone**: n= 30 win  56.7% avg   +8.65% med   +4.14%; halves median (2.42, 5.47); ROBUST; all rows n=83 med -62.70%
- **HOLD15 lane B | dex=pumpswap & clone=not_clone**: n= 30 win  56.7% avg   +8.65% med   +4.14%; halves median (2.42, 5.47); ROBUST; all rows n=81 med -74.76%
- **HOLD15 lane B | clone=not_clone & repeat_veto=no_tag**: n= 30 win  56.7% avg   +8.65% med   +4.14%; halves median (2.42, 5.47); ROBUST; all rows n=83 med -62.70%
- **HOLD15 lane B | liq_mcap=>=.50 & source=gt_trend**: n= 38 win  71.1% avg   +7.79% med   +3.17%; halves median (4.43, 2.67); ROBUST; all rows n=91 med -103.00%
- **HOLD15 lane B | age_h=<1h & source=gt_trend**: n= 38 win  57.9% avg   +9.92% med   +3.17%; halves median (3.71, 2.63); ROBUST; all rows n=101 med -101.60%
- **HOLD15 lane B | dex=pumpswap & source=gt_trend**: n= 52 win  65.4% avg   +9.30% med   +3.17%; halves median (4.07, 2.74); ROBUST; all rows n=138 med -101.27%
- **HOLD15 lane B | source=gt_trend**: n= 53 win  64.2% avg   +7.18% med   +2.88%; halves median (4.07, 2.67); ROBUST; all rows n=139 med -101.47%
- **HOLD15 lane B | source=gt_trend & repeat_veto=no_tag**: n= 53 win  64.2% avg   +7.18% med   +2.88%; halves median (4.07, 2.67); ROBUST; all rows n=139 med -101.47%
- **HOLD15 lane B | liq_mcap=>=.50 & dex=pumpswap**: n= 46 win  76.1% avg   +9.27% med   +2.84%; halves median (3.71, 2.81); ROBUST; all rows n=107 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50**: n= 47 win  74.5% avg   +6.88% med   +2.81%; halves median (3.71, 2.74); ROBUST; all rows n=108 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50 & clone=clone**: n= 35 win  77.1% avg  +12.42% med   +2.81%; halves median (3.71, 2.65); ROBUST; all rows n=83 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50 & filter_pass=F_block**: n= 47 win  74.5% avg   +6.88% med   +2.81%; halves median (3.71, 2.74); ROBUST; all rows n=108 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50 & repeat_veto=no_tag**: n= 47 win  74.5% avg   +6.88% med   +2.81%; halves median (3.71, 2.74); ROBUST; all rows n=108 med -103.00%
- **HOLD15 lane B | source=gt_trend & filter_pass=F_block**: n= 49 win  63.3% avg   +0.10% med   +2.81%; halves median (3.29, 2.67); ROBUST; all rows n=121 med -101.87%
- **HOLD15 lane A | liq_mcap=>=.50 & clone=clone**: n= 33 win  75.8% avg  +10.11% med   +2.67%; halves median (1.77, 2.67); ROBUST; all rows n=76 med -103.00%
- **HOLD15 lane B | dex=pumpswap & filter_pass=F_block**: n= 65 win  64.6% avg   +5.45% med   +2.67%; halves median (2.65, 2.67); ROBUST; all rows n=155 med -77.77%
- **HOLD15 lane B | filter_pass=F_block**: n= 66 win  63.6% avg   +3.80% med   +2.65%; halves median (2.88, 2.63); ROBUST; all rows n=156 med -83.12%
- **HOLD15 lane B | filter_pass=F_block & repeat_veto=no_tag**: n= 66 win  63.6% avg   +3.80% med   +2.65%; halves median (2.88, 2.63); ROBUST; all rows n=156 med -83.12%
- **HOLD15 lane A | liq_mcap=>=.50**: n= 45 win  71.1% avg   +1.51% med   +2.63%; halves median (1.54, 2.67); ROBUST; all rows n=106 med -103.00%
- **HOLD15 lane A | liq_mcap=>=.50 & dex=pumpswap**: n= 45 win  71.1% avg   +1.51% med   +2.63%; halves median (1.54, 2.67); ROBUST; all rows n=104 med -103.00%
- **HOLD15 lane A | liq_mcap=>=.50 & filter_pass=F_block**: n= 45 win  71.1% avg   +1.51% med   +2.63%; halves median (1.54, 2.67); ROBUST; all rows n=106 med -103.00%
- **HOLD15 lane A | liq_mcap=>=.50 & repeat_veto=no_tag**: n= 45 win  71.1% avg   +1.51% med   +2.63%; halves median (1.54, 2.67); ROBUST; all rows n=106 med -103.00%
- **HOLD15 lane B | dex=pumpswap**: n= 79 win  60.8% avg   +6.09% med   +2.63%; halves median (2.88, 2.54); ROBUST; all rows n=201 med -83.23%
- **HOLD15 lane B | dex=pumpswap & repeat_veto=no_tag**: n= 79 win  60.8% avg   +6.09% med   +2.63%; halves median (2.88, 2.54); ROBUST; all rows n=201 med -83.23%
- **HOLD15 lane B | vol1h_liq=>=20**: n= 38 win  68.4% avg   +8.21% med   +2.54%; halves median (2.42, 2.63); ROBUST; all rows n=89 med -68.21%
- **HOLD15 lane B | repeat_veto=no_tag**: n= 80 win  60.0% avg   +4.72% med   +2.54%; halves median (2.65, 2.54); ROBUST; all rows n=204 med -80.50%
- **HOLD15 lane B | vol1h_liq=>=20 & dex=pumpswap**: n= 38 win  68.4% avg   +8.21% med   +2.54%; halves median (2.42, 2.63); ROBUST; all rows n=89 med -68.21%
- **HOLD15 lane B | vol1h_liq=>=20 & filter_pass=F_block**: n= 38 win  68.4% avg   +8.21% med   +2.54%; halves median (2.42, 2.63); ROBUST; all rows n=89 med -68.21%
- **HOLD15 lane B | vol1h_liq=>=20 & repeat_veto=no_tag**: n= 38 win  68.4% avg   +8.21% med   +2.54%; halves median (2.42, 2.63); ROBUST; all rows n=89 med -68.21%
- **HOLD15 lane B | age_h=<1h & dex=pumpswap**: n= 52 win  51.9% avg   +8.91% med   +2.54%; halves median (1.04, 2.54); ROBUST; all rows n=139 med -91.49%
- **HOLD15 lane B | age_h=<1h & filter_pass=F_block**: n= 42 win  52.4% avg   +5.23% med   +2.54%; halves median (2.88, 2.46); ROBUST; all rows n=104 med -98.75%
- **HOLD15 lane A | age_h=<1h & clone=clone**: n= 33 win  51.5% avg   +0.44% med   +2.46%; halves median (1.04, 2.46); ROBUST; all rows n=65 med -47.80%
- **HOLD15 lane B | age_h=<1h**: n= 53 win  50.9% avg   +6.80% med   +2.46%; halves median (1.04, 2.46); ROBUST; all rows n=141 med -91.49%
- **HOLD15 lane B | age_h=<1h & repeat_veto=no_tag**: n= 53 win  50.9% avg   +6.80% med   +2.46%; halves median (1.04, 2.46); ROBUST; all rows n=141 med -91.49%
- **HOLD15 lane B | dex=pumpswap & clone=clone**: n= 49 win  63.3% avg   +4.52% med   +2.46%; halves median (1.77, 2.46); ROBUST; all rows n=120 med -89.37%
- **HOLD15 lane B | clone=clone**: n= 50 win  62.0% avg   +2.37% med   +2.41%; halves median (0.67, 2.46); ROBUST; all rows n=121 med -90.26%
- **HOLD15 lane B | clone=clone & filter_pass=F_block**: n= 50 win  62.0% avg   +2.37% med   +2.41%; halves median (0.67, 2.46); ROBUST; all rows n=121 med -90.26%
- **HOLD15 lane B | clone=clone & repeat_veto=no_tag**: n= 50 win  62.0% avg   +2.37% med   +2.41%; halves median (0.67, 2.46); ROBUST; all rows n=121 med -90.26%
- **HOLD15 lane A | liq_mcap=>=.50 & source=gt_trend**: n= 34 win  67.6% avg   +4.16% med   +2.74%; halves median (-0.8, 2.81); not robust (one half <= 0); all rows n=78 med -103.00%
- **HOLD15 lane B | source=gt_trend & clone=clone**: n= 38 win  63.2% avg   +3.88% med   +2.65%; halves median (-0.8, 2.67); not robust (one half <= 0); all rows n=95 med -102.93%
- **HOLD15 lane B | vol1h_liq=>=20 & source=gt_trend**: n= 30 win  63.3% avg   +0.79% med   +2.54%; halves median (-0.8, 2.63); not robust (one half <= 0); all rows n=74 med -102.30%

## 4. Best candidates (clean n>=30, ranked by median; single features and pairs)

By median (beware: a near-zero median with a very negative average = many flat trades plus a rug tail):
- TP30_S15_T30 lane B | liq_mcap=>=.50: n= 33 win  72.7% avg  -10.45% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & dex=pumpswap: n= 32 win  75.0% avg   -7.55% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & source=gt_trend: n= 31 win  71.0% avg  -12.04% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & filter_pass=F_block: n= 33 win  72.7% avg  -10.45% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & repeat_veto=no_tag: n= 33 win  72.7% avg  -10.45% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | source=gt_trend & clone=not_clone: n= 33 win  51.5% avg  -27.00% med  +27.00%; halves median (27.0, -81.9)
- TP30_S15_T30 lane B | age_h=<1h & filter_pass=F_block: n= 60 win  53.3% avg  -19.40% med  +18.77%; halves median (27.0, -24.5)
- TP30_S15_T30 lane B | dex=pumpswap & filter_pass=F_block: n= 70 win  54.3% avg  -18.65% med  +18.77%; halves median (27.0, -20.82)
- TP30_S15_T30 lane B | source=gt_trend & filter_pass=F_block: n= 56 win  53.6% avg  -21.90% med  +18.77%; halves median (27.0, -20.52)
- QT20_S12 lane B | liq_mcap=>=.50: n= 34 win  73.5% avg  -12.29% med  +17.00%; halves median (17.0, 17.0)

By average (what the bankroll actually earns):
- HOLD15 lane B | liq_mcap=>=.50 & clone=clone: n= 35 win  77.1% avg  +12.42% med   +2.81%; halves median (3.71, 2.65)
- HOLD15 lane A | liq_mcap=>=.50 & clone=clone: n= 33 win  75.8% avg  +10.11% med   +2.67%; halves median (1.77, 2.67)
- HOLD15 lane B | age_h=<1h & source=gt_trend: n= 38 win  57.9% avg   +9.92% med   +3.17%; halves median (3.71, 2.63)
- HOLD15 lane B | dex=pumpswap & source=gt_trend: n= 52 win  65.4% avg   +9.30% med   +3.17%; halves median (4.07, 2.74)
- HOLD15 lane B | liq_mcap=>=.50 & dex=pumpswap: n= 46 win  76.1% avg   +9.27% med   +2.84%; halves median (3.71, 2.81)
- HOLD15 lane B | age_h=<1h & dex=pumpswap: n= 52 win  51.9% avg   +8.91% med   +2.54%; halves median (1.04, 2.54)
- HOLD15 lane B | clone=not_clone: n= 30 win  56.7% avg   +8.65% med   +4.14%; halves median (2.42, 5.47)
- HOLD15 lane B | dex=pumpswap & clone=not_clone: n= 30 win  56.7% avg   +8.65% med   +4.14%; halves median (2.42, 5.47)
- HOLD15 lane B | clone=not_clone & repeat_veto=no_tag: n= 30 win  56.7% avg   +8.65% med   +4.14%; halves median (2.42, 5.47)
- HOLD15 lane B | vol1h_liq=>=20: n= 38 win  68.4% avg   +8.21% med   +2.54%; halves median (2.42, 2.63)

## 5. Single-feature buckets for the lane A ladder (clean, n>=10)

- mcap: >=5M: n=63 med -3.1% avg -4.1%; 1-5M: n=33 med -6.9% avg -14.1%; 250k-1M: n=49 med -25.2% avg -25.5%; 100-250k: n=46 med -27.1% avg -27.7%; 50-100k: n=109 med -30.0% avg -36.8%; <50k: n=33 med -52.7% avg -45.2%
- liq: >=150k: n=102 med -3.1% avg -6.7%; 60-150k: n=104 med -8.0% avg -30.2%; 20-30k: n=36 med -31.3% avg -32.1%; 30-60k: n=41 med -37.7% avg -43.9%; <20k: n=50 med -45.4% avg -39.4%
- liq_mcap: >=.50: n=94 med -2.2% avg -36.3%; <.05: n=30 med -3.7% avg -5.6%; .05-.10: n=36 med -6.6% avg -15.4%; .10-.20: n=73 med -14.0% avg -22.8%; .20-.50: n=100 med -30.1% avg -29.4%
- vol5m: >=250k: n=82 med -0.9% avg -28.4%; 50-100k: n=78 med -8.0% avg -21.3%; 25-50k: n=128 med -11.1% avg -18.6%; 100-250k: n=45 med -46.0% avg -52.8%
- vol1h_liq: >=20: n=86 med -3.2% avg -33.9%; <2: n=94 med -3.3% avg -6.7%; 10-20: n=61 med -28.1% avg -35.2%; 2-5: n=51 med -29.7% avg -30.9%; 5-10: n=41 med -37.7% avg -36.0%
- vol5m_share_1h: <.10: n=77 med -3.8% avg -19.0%; .10-.20: n=97 med -7.3% avg -31.0%; .20-.35: n=62 med -15.0% avg -29.6%; >=.35: n=97 med -25.7% avg -25.1%
- p1h_pct: 0-25: n=96 med -3.3% avg -17.9%; <0: n=64 med -4.3% avg -11.6%; 50-100: n=68 med -26.7% avg -30.5%; 25-50: n=32 med -28.7% avg -32.8%; 100-200: n=73 med -32.8% avg -43.4%
- age_h: 2-6h: n=18 med -2.4% avg -23.9%; >=7d: n=89 med -3.3% avg -4.7%; 1-7d: n=11 med -14.2% avg -13.8%; 6-24h: n=24 med -18.4% avg -19.5%; 1-2h: n=47 med -25.2% avg -36.9%; <1h: n=144 med -36.1% avg -38.5%
- hour_et: 00-06: n=65 med -7.3% avg -32.6%; 06-12: n=96 med -8.8% avg -19.6%; 18-24: n=85 med -14.2% avg -28.6%; 12-18: n=87 med -16.3% avg -26.6%
- dex: raydium-clmm: n=30 med -3.2% avg -3.4%; meteora: n=11 med -3.2% avg -4.0%; raydium: n=16 med -6.8% avg -7.0%; pumpswap: n=270 med -25.6% avg -30.7%
- source: gt_vol24: n=37 med -2.9% avg -20.0%; gt_trend: n=229 med -7.0% avg -26.0%; ds_profiles: n=57 med -36.3% avg -29.7%
- clone: not_clone: n=165 med -6.8% avg -19.2%; clone: n=168 med -24.0% avg -33.2%
- filter_pass: F_pass: n=140 med -6.2% avg -15.6%; F_block: n=193 med -25.7% avg -34.0%
- repeat_veto: repeat: n=91 med -8.7% avg -25.1%; no_tag: n=242 med -10.1% avg -26.7%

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
