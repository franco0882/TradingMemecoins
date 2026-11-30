# Learning-book analysis (2026-11-29 21:41 EST)

Paper only. All nets are after the 3% fee and 2% stop slippage. Judge on CLEAN rows (no >10 min scanner gap while open). Flag rule: clean n>=30, median>0 AND average>0. ROBUST = both chronological halves also median>0. Bucket edges were chosen before looking; with ~100 buckets tested, expect a few false positives, so a flag is a candidate for a separate paper variant, never a live change.

Data: 1533 closed scanner rows (652 clean, 17 artifacts excluded), 3012 exit-policy results (876 clean), 153 closed learning trades (48 clean), 715 scanner runs.

## 1. Exit policies (clean)

| policy | lane | clean: n / win% / avg / median | stress med (-2%) | all rows: n / median | rugs |
|---|---|---|---|---|---|
| BE15_TR25 | A | n= 38 win   7.9% avg  -57.36% med  -59.58% | -61.58 | 204 / -84.39% | 73 |
| BE15_TR25 | B | n= 52 win   9.6% avg  -61.40% med  -73.45% | -75.45 | 170 / -102.34% | 76 |
| HALF20_RUN | A | n= 41 win   9.8% avg  -52.79% med  -46.03% | -48.03 | 205 / -44.68% | 75 |
| HALF20_RUN | B | n= 55 win   7.3% avg  -57.49% med  -53.27% | -55.27 | 174 / -101.03% | 80 |
| HOLD15 | A | n= 55 win  41.8% avg   -5.80% med   -2.92% | -4.92 | 201 / -9.35% | 51 |
| HOLD15 | B | n= 56 win  55.4% avg  +10.70% med   +2.62% | 0.62 | 159 / -83.23% | 51 |
| HOLD60 | A | n=  8 win   0.0% avg -103.00% med -103.00% | -105.0 | 185 / -92.61% | 72 |
| HOLD60 | B | n=  9 win   0.0% avg -103.00% med -103.00% | -105.0 | 135 / -103.00% | 69 |
| LADDER_A | A | n= 59 win  27.1% avg  -34.38% med  -30.23% | -32.23 | 211 / -38.45% | 62 |
| LADDER_A | B | n= 62 win  19.4% avg  -51.31% med  -46.55% | -48.55 | 182 / -100.19% | 70 |
| LADDER_A(scanner) | A | n=300 win  18.7% avg  -26.75% med  -14.07% | -16.07 | 571 / -22.81% | 144 |
| LADDER_B(scanner) | B | n=203 win  16.3% avg  -54.36% med  -69.22% | -71.22 | 425 / -101.02% | 200 |
| LADDER_R(scanner) | R | n=149 win   2.7% avg  -71.00% med  -73.00% | -75.0 | 531 / -61.42% | 122 |
| QT20_S12 | A | n= 68 win  48.5% avg  -24.11% med  -18.64% | -20.64 | 210 / -24.93% | 61 |
| QT20_S12 | B | n= 99 win  48.5% avg  -24.76% med  -18.20% | -20.2 | 185 / -69.22% | 60 |
| TP30_S15_T30 | A | n= 63 win  46.0% avg  -23.71% med  -20.48% | -22.48 | 209 / -23.74% | 58 |
| TP30_S15_T30 | B | n= 91 win  46.2% avg  -24.80% med  -20.71% | -22.71 | 181 / -77.68% | 56 |
| TP50_S25 | A | n= 50 win  34.0% avg  -31.59% med  -43.08% | -45.08 | 210 / -72.12% | 72 |
| TP50_S25 | B | n= 70 win  37.1% avg  -30.79% med  -43.52% | -45.52 | 180 / -101.60% | 73 |

## 2. Learning-book strategies (clean closed)

- A-FULLPASS: n= 11 win  36.4% avg   -9.74% med   -3.21%
- A-FULLPASS-F: n=  5 win  20.0% avg   -1.49% med   -3.21%
- A-FULLPASS-V4: n=  1 win 100.0% avg  +27.00% med  +27.00%
- A-NEARMISS: n= 14 win  14.3% avg  -27.45% med  -26.79%
- A-NEARMISS-F: n=  6 win   0.0% avg  -46.79% med  -53.05%
- A-NEARMISS-V4: n=  4 win  50.0% avg   -8.46% med   -3.61%
- B-SHADOW: n=  7 win   0.0% avg  -56.55% med  -49.88%

## 3. Flagged bucket + policy combos (clean n>=30, median>0 and avg>0)

- **HOLD15 lane B | dex=pumpswap & filter_pass=F_block**: n= 42 win  59.5% avg  +12.86% med   +2.84%; halves median (4.43, 0.27); ROBUST; all rows n=117 med -101.07%
- **HOLD15 lane B | dex=pumpswap**: n= 55 win  56.4% avg  +12.77% med   +2.81%; halves median (4.43, 0.03); ROBUST; all rows n=156 med -85.27%
- **HOLD15 lane B | filter_pass=F_block**: n= 43 win  58.1% avg  +10.17% med   +2.81%; halves median (4.43, 0.03); ROBUST; all rows n=118 med -101.33%
- **HOLD15 lane B | dex=pumpswap & repeat_veto=no_tag**: n= 55 win  56.4% avg  +12.77% med   +2.81%; halves median (4.43, 0.03); ROBUST; all rows n=156 med -85.27%
- **HOLD15 lane B | filter_pass=F_block & repeat_veto=no_tag**: n= 43 win  58.1% avg  +10.17% med   +2.81%; halves median (4.43, 0.03); ROBUST; all rows n=118 med -101.33%
- **HOLD15 lane B | repeat_veto=no_tag**: n= 56 win  55.4% avg  +10.70% med   +2.62%; halves median (4.07, 0.03); ROBUST; all rows n=159 med -83.23%
- **HOLD15 lane B | dex=pumpswap & clone=clone**: n= 32 win  56.2% avg  +12.39% med   +1.77%; halves median (4.07, 0.03); ROBUST; all rows n=91 med -101.59%
- **HOLD15 lane B | dex=pumpswap & source=gt_trend**: n= 34 win  55.9% avg  +16.81% med   +4.07%; halves median (4.43, -3.0); not robust (one half <= 0); all rows n=106 med -101.62%
- **HOLD15 lane B | source=gt_trend**: n= 35 win  54.3% avg  +13.39% med   +3.71%; halves median (4.43, -53.0); not robust (one half <= 0); all rows n=107 med -101.65%
- **HOLD15 lane B | source=gt_trend & repeat_veto=no_tag**: n= 35 win  54.3% avg  +13.39% med   +3.71%; halves median (4.43, -53.0); not robust (one half <= 0); all rows n=107 med -101.65%
- **HOLD15 lane B | age_h=<1h & source=gt_trend**: n= 30 win  53.3% avg  +13.72% med   +3.29%; halves median (4.43, -103.0); not robust (one half <= 0); all rows n=88 med -101.62%
- **HOLD15 lane B | source=gt_trend & filter_pass=F_block**: n= 31 win  51.6% avg   +2.99% med   +2.88%; halves median (3.71, -53.0); not robust (one half <= 0); all rows n=92 med -103.00%
- **HOLD15 lane B | age_h=<1h & dex=pumpswap**: n= 42 win  50.0% avg  +14.32% med   +1.33%; halves median (3.71, -3.0); not robust (one half <= 0); all rows n=118 med -85.85%
- **HOLD15 lane B | age_h=<1h & filter_pass=F_block**: n= 32 win  50.0% avg  +11.20% med   +1.33%; halves median (4.07, -53.0); not robust (one half <= 0); all rows n=87 med -101.07%
- **HOLD15 lane B | clone=clone**: n= 33 win  54.5% avg   +8.90% med   +0.67%; halves median (4.07, -0.21); not robust (one half <= 0); all rows n=92 med -101.73%
- **HOLD15 lane B | clone=clone & filter_pass=F_block**: n= 33 win  54.5% avg   +8.90% med   +0.67%; halves median (4.07, -0.21); not robust (one half <= 0); all rows n=92 med -101.73%
- **HOLD15 lane B | clone=clone & repeat_veto=no_tag**: n= 33 win  54.5% avg   +8.90% med   +0.67%; halves median (4.07, -0.21); not robust (one half <= 0); all rows n=92 med -101.73%
- **HOLD15 lane A | dex=pumpswap & filter_pass=F_block**: n= 39 win  51.3% avg   +1.15% med   +0.27%; halves median (2.42, -0.27); not robust (one half <= 0); all rows n=121 med -46.47%

## 4. Best candidates (clean n>=30, ranked by median; single features and pairs)

By median (beware: a near-zero median with a very negative average = many flat trades plus a rug tail):
- TP30_S15_T30 lane B | dex=pumpswap & filter_pass=F_block: n= 59 win  55.9% avg  -17.09% med  +27.00%; halves median (27.0, -20.65)
- TP30_S15_T30 lane B | filter_pass=F_block: n= 60 win  55.0% avg  -18.52% med  +18.77%; halves median (27.0, -24.5)
- TP30_S15_T30 lane B | age_h=<1h & filter_pass=F_block: n= 50 win  54.0% avg  -19.40% med  +18.77%; halves median (27.0, -33.26)
- TP30_S15_T30 lane B | filter_pass=F_block & repeat_veto=no_tag: n= 60 win  55.0% avg  -18.52% med  +18.77%; halves median (27.0, -24.5)
- QT20_S12 lane B | liq_mcap=>=.50: n= 30 win  76.7% avg   -8.19% med  +17.00%; halves median (17.0, 17.0)
- QT20_S12 lane B | source=gt_trend: n= 68 win  52.9% avg  -28.68% med  +17.00%; halves median (17.0, -38.97)
- QT20_S12 lane B | clone=clone: n= 49 win  55.1% avg  -22.11% med  +17.00%; halves median (17.0, 17.0)
- QT20_S12 lane B | filter_pass=F_block: n= 63 win  57.1% avg  -19.51% med  +17.00%; halves median (17.0, 17.0)
- QT20_S12 lane B | liq_mcap=>=.50 & filter_pass=F_block: n= 30 win  76.7% avg   -8.19% med  +17.00%; halves median (17.0, 17.0)
- QT20_S12 lane B | liq_mcap=>=.50 & repeat_veto=no_tag: n= 30 win  76.7% avg   -8.19% med  +17.00%; halves median (17.0, 17.0)

By average (what the bankroll actually earns):
- HOLD15 lane B | dex=pumpswap & source=gt_trend: n= 34 win  55.9% avg  +16.81% med   +4.07%; halves median (4.43, -3.0)
- HOLD15 lane B | age_h=<1h & dex=pumpswap: n= 42 win  50.0% avg  +14.32% med   +1.33%; halves median (3.71, -3.0)
- HOLD15 lane B | age_h=<1h & source=gt_trend: n= 30 win  53.3% avg  +13.72% med   +3.29%; halves median (4.43, -103.0)
- HOLD15 lane B | source=gt_trend: n= 35 win  54.3% avg  +13.39% med   +3.71%; halves median (4.43, -53.0)
- HOLD15 lane B | source=gt_trend & repeat_veto=no_tag: n= 35 win  54.3% avg  +13.39% med   +3.71%; halves median (4.43, -53.0)
- HOLD15 lane B | dex=pumpswap & filter_pass=F_block: n= 42 win  59.5% avg  +12.86% med   +2.84%; halves median (4.43, 0.27)
- HOLD15 lane B | dex=pumpswap: n= 55 win  56.4% avg  +12.77% med   +2.81%; halves median (4.43, 0.03)
- HOLD15 lane B | dex=pumpswap & repeat_veto=no_tag: n= 55 win  56.4% avg  +12.77% med   +2.81%; halves median (4.43, 0.03)
- HOLD15 lane B | dex=pumpswap & clone=clone: n= 32 win  56.2% avg  +12.39% med   +1.77%; halves median (4.07, 0.03)
- HOLD15 lane B | age_h=<1h: n= 43 win  48.8% avg  +11.60% med   -0.21%; halves median (3.71, -16.79)

## 5. Single-feature buckets for the lane A ladder (clean, n>=10)

- mcap: >=5M: n=58 med -3.2% avg -4.2%; 1-5M: n=33 med -6.9% avg -14.1%; 250k-1M: n=45 med -25.6% avg -27.0%; 100-250k: n=38 med -28.6% avg -28.9%; 50-100k: n=94 med -30.7% avg -37.9%; <50k: n=32 med -51.1% avg -44.9%
- liq: >=150k: n=87 med -3.2% avg -6.7%; 60-150k: n=93 med -14.0% avg -30.4%; 20-30k: n=33 med -31.1% avg -32.9%; 30-60k: n=41 med -37.7% avg -43.9%; <20k: n=46 med -44.4% avg -37.8%
- liq_mcap: <.05: n=29 med -3.4% avg -5.6%; >=.50: n=76 med -3.9% avg -40.0%; .05-.10: n=35 med -6.9% avg -16.0%; .10-.20: n=67 med -14.0% avg -23.1%; .20-.50: n=93 med -30.2% avg -29.1%
- vol5m: >=250k: n=65 med -3.1% avg -31.7%; 50-100k: n=75 med -8.8% avg -21.4%; 25-50k: n=118 med -11.1% avg -18.1%; 100-250k: n=42 med -45.4% avg -52.9%
- vol1h_liq: <2: n=88 med -3.3% avg -6.4%; >=20: n=68 med -18.5% avg -38.0%; 2-5: n=48 med -29.8% avg -30.1%; 10-20: n=57 med -30.2% avg -36.5%; 5-10: n=39 med -37.7% avg -34.7%
- vol5m_share_1h: <.10: n=65 med -7.2% avg -21.1%; .10-.20: n=84 med -9.0% avg -31.5%; .20-.35: n=57 med -16.0% avg -30.1%; >=.35: n=94 med -25.3% avg -24.3%
- p1h_pct: 0-25: n=83 med -4.1% avg -18.8%; <0: n=62 med -4.1% avg -11.5%; 50-100: n=65 med -26.6% avg -29.9%; 100-200: n=69 med -31.9% avg -42.5%; 25-50: n=21 med -34.2% avg -41.6%
- age_h: >=7d: n=83 med -3.3% avg -4.8%; 6-24h: n=23 med -14.0% avg -19.2%; 1-7d: n=11 med -14.2% avg -13.8%; 2-6h: n=13 med -16.0% avg -25.7%; 1-2h: n=38 med -29.0% avg -42.4%; <1h: n=132 med -36.1% avg -38.5%
- hour_et: 00-06: n=60 med -6.2% avg -30.7%; 06-12: n=92 med -8.8% avg -19.3%; 12-18: n=70 med -22.4% avg -28.6%; 18-24: n=78 med -26.1% avg -30.8%
- dex: raydium-clmm: n=27 med -3.2% avg -3.4%; meteora: n=11 med -3.2% avg -4.0%; raydium: n=14 med -6.8% avg -7.8%; pumpswap: n=242 med -26.1% avg -31.4%
- source: gt_vol24: n=32 med -3.2% avg -20.1%; gt_trend: n=204 med -7.5% avg -26.9%; ds_profiles: n=55 med -34.2% avg -28.2%
- clone: not_clone: n=154 med -7.3% avg -19.5%; clone: n=146 med -25.9% avg -34.4%
- filter_pass: F_pass: n=133 med -6.2% avg -15.9%; F_block: n=167 med -26.5% avg -35.4%
- repeat_veto: repeat: n=91 med -8.7% avg -25.1%; no_tag: n=209 med -15.0% avg -27.5%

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
