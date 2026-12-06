# Learning-book analysis (2026-12-05 23:10 EST)

Paper only. All nets are after the 3% fee and 2% stop slippage. Judge on CLEAN rows (no >10 min scanner gap while open). Flag rule: clean n>=30, median>0 AND average>0. ROBUST = both chronological halves also median>0. Bucket edges were chosen before looking; with ~100 buckets tested, expect a few false positives, so a flag is a candidate for a separate paper variant, never a live change.

Data: 1781 closed scanner rows (703 clean, 17 artifacts excluded), 3695 exit-policy results (1063 clean), 167 closed learning trades (50 clean), 772 scanner runs.

## 1. Exit policies (clean)

| policy | lane | clean: n / win% / avg / median | stress med (-2%) | all rows: n / median | rugs |
|---|---|---|---|---|---|
| BE15_TR25 | A | n= 46 win   6.5% avg  -58.23% med  -59.58% | -61.58 | 256 / -85.79% | 96 |
| BE15_TR25 | B | n= 59 win   8.5% avg  -61.08% med  -64.73% | -66.73 | 198 / -101.87% | 85 |
| HALF20_RUN | A | n= 49 win   8.2% avg  -53.90% med  -52.72% | -54.72 | 257 / -54.53% | 98 |
| HALF20_RUN | B | n= 62 win   6.5% avg  -57.02% med  -53.00% | -55.0 | 202 / -101.09% | 89 |
| HOLD15 | A | n= 82 win  45.1% avg   -8.01% med   -2.29% | -4.29 | 263 / -12.67% | 70 |
| HOLD15 | B | n= 74 win  59.5% avg   +6.58% med   +2.56% | 0.56 | 195 / -85.82% | 58 |
| HOLD60 | A | n= 10 win   0.0% avg -103.00% med -103.00% | -105.0 | 233 / -95.86% | 95 |
| HOLD60 | B | n= 10 win   0.0% avg -103.00% med -103.00% | -105.0 | 159 / -103.00% | 78 |
| LADDER_A | A | n= 85 win  31.8% avg  -29.65% med   -6.99% | -8.99 | 275 / -34.73% | 82 |
| LADDER_A | B | n= 81 win  27.2% avg  -44.02% med  -35.27% | -37.27 | 219 / -99.80% | 77 |
| LADDER_A(scanner) | A | n=328 win  20.7% avg  -26.24% med  -10.14% | -12.14 | 654 / -25.77% | 183 |
| LADDER_B(scanner) | B | n=212 win  16.0% avg  -54.77% med  -68.25% | -70.25 | 485 / -101.68% | 241 |
| LADDER_R(scanner) | R | n=163 win   3.1% avg  -71.27% med  -73.00% | -75.0 | 636 / -67.78% | 169 |
| QT20_S12 | A | n= 79 win  46.8% avg  -25.86% med  -20.41% | -22.41 | 265 / -34.06% | 84 |
| QT20_S12 | B | n=111 win  47.7% avg  -24.79% med  -18.20% | -20.2 | 215 / -83.63% | 69 |
| TP30_S15_T30 | A | n= 74 win  44.6% avg  -25.09% med  -21.00% | -23.0 | 264 / -33.10% | 81 |
| TP30_S15_T30 | B | n=102 win  46.1% avg  -24.40% med  -20.59% | -22.59 | 211 / -87.63% | 65 |
| TP50_S25 | A | n= 59 win  32.2% avg  -34.48% med  -46.03% | -48.03 | 263 / -75.32% | 95 |
| TP50_S25 | B | n= 80 win  36.2% avg  -31.25% med  -43.52% | -45.52 | 209 / -101.60% | 82 |

## 2. Learning-book strategies (clean closed)

- A-FULLPASS: n= 11 win  36.4% avg   -9.74% med   -3.21%
- A-FULLPASS-F: n=  5 win  20.0% avg   -1.49% med   -3.21%
- A-FULLPASS-V4: n=  1 win 100.0% avg  +27.00% med  +27.00%
- A-NEARMISS: n= 14 win  14.3% avg  -27.45% med  -26.79%
- A-NEARMISS-F: n=  6 win   0.0% avg  -46.79% med  -53.05%
- A-NEARMISS-V4: n=  6 win  33.3% avg  -15.51% med  -29.61%
- B-SHADOW: n=  7 win   0.0% avg  -56.55% med  -49.88%

## 3. Flagged bucket + policy combos (clean n>=30, median>0 and avg>0)

- **HOLD15 lane B | liq_mcap=>=.50 & source=gt_trend**: n= 34 win  70.6% avg  +11.37% med   +3.59%; halves median (4.43, 2.81); ROBUST; all rows n=86 med -103.00%
- **HOLD15 lane B | age_h=<1h & source=gt_trend**: n= 36 win  58.3% avg  +13.26% med   +3.59%; halves median (4.07, 2.96); ROBUST; all rows n=99 med -101.60%
- **HOLD15 lane B | dex=pumpswap & source=gt_trend**: n= 47 win  63.8% avg  +11.86% med   +3.47%; halves median (4.43, 2.74); ROBUST; all rows n=130 med -101.59%
- **HOLD15 lane B | source=gt_trend**: n= 48 win  62.5% avg   +9.46% med   +3.17%; halves median (4.07, 2.74); ROBUST; all rows n=131 med -101.60%
- **HOLD15 lane B | liq_mcap=>=.50 & dex=pumpswap**: n= 42 win  76.2% avg  +12.31% med   +3.17%; halves median (4.43, 2.81); ROBUST; all rows n=102 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50 & clone=clone**: n= 32 win  78.1% avg  +16.67% med   +3.17%; halves median (4.07, 2.74); ROBUST; all rows n=79 med -103.00%
- **HOLD15 lane B | source=gt_trend & repeat_veto=no_tag**: n= 48 win  62.5% avg   +9.46% med   +3.17%; halves median (4.07, 2.74); ROBUST; all rows n=131 med -101.60%
- **HOLD15 lane B | liq_mcap=>=.50**: n= 43 win  74.4% avg   +9.62% med   +2.88%; halves median (4.43, 2.74); ROBUST; all rows n=103 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50 & filter_pass=F_block**: n= 43 win  74.4% avg   +9.62% med   +2.88%; halves median (4.43, 2.74); ROBUST; all rows n=103 med -103.00%
- **HOLD15 lane B | liq_mcap=>=.50 & repeat_veto=no_tag**: n= 43 win  74.4% avg   +9.62% med   +2.88%; halves median (4.43, 2.74); ROBUST; all rows n=103 med -103.00%
- **HOLD15 lane A | liq_mcap=>=.50 & clone=clone**: n= 30 win  76.7% avg  +14.42% med   +2.84%; halves median (2.88, 2.81); ROBUST; all rows n=71 med -103.00%
- **HOLD15 lane B | mcap=50-100k & filter_pass=F_block**: n= 32 win  62.5% avg   +1.90% med   +2.84%; halves median (3.29, 2.74); ROBUST; all rows n=77 med -48.63%
- **HOLD15 lane B | source=gt_trend & filter_pass=F_block**: n= 44 win  61.4% avg   +1.78% med   +2.84%; halves median (3.29, 2.74); ROBUST; all rows n=113 med -103.00%
- **HOLD15 lane B | source=gt_trend & clone=clone**: n= 35 win  62.9% avg   +7.04% med   +2.81%; halves median (2.88, 2.74); ROBUST; all rows n=89 med -103.00%
- **HOLD15 lane B | dex=pumpswap & filter_pass=F_block**: n= 60 win  63.3% avg   +7.13% med   +2.74%; halves median (3.29, 2.56); ROBUST; all rows n=147 med -88.47%
- **HOLD15 lane A | liq_mcap=>=.50**: n= 41 win  70.7% avg   +3.87% med   +2.67%; halves median (1.54, 2.81); ROBUST; all rows n=100 med -103.00%
- **HOLD15 lane A | liq_mcap=>=.50 & dex=pumpswap**: n= 41 win  70.7% avg   +3.87% med   +2.67%; halves median (1.54, 2.81); ROBUST; all rows n=98 med -103.00%
- **HOLD15 lane A | liq_mcap=>=.50 & filter_pass=F_block**: n= 41 win  70.7% avg   +3.87% med   +2.67%; halves median (1.54, 2.81); ROBUST; all rows n=100 med -103.00%
- **HOLD15 lane A | liq_mcap=>=.50 & repeat_veto=no_tag**: n= 41 win  70.7% avg   +3.87% med   +2.67%; halves median (1.54, 2.81); ROBUST; all rows n=100 med -103.00%
- **HOLD15 lane B | dex=pumpswap**: n= 73 win  60.3% avg   +8.08% med   +2.67%; halves median (3.29, 2.46); ROBUST; all rows n=192 med -86.56%
- **HOLD15 lane B | filter_pass=F_block**: n= 61 win  62.3% avg   +5.32% med   +2.67%; halves median (3.29, 2.46); ROBUST; all rows n=148 med -89.98%
- **HOLD15 lane B | age_h=<1h & dex=pumpswap**: n= 50 win  52.0% avg  +11.27% med   +2.67%; halves median (2.88, 2.46); ROBUST; all rows n=137 med -91.49%
- **HOLD15 lane B | age_h=<1h & filter_pass=F_block**: n= 40 win  52.5% avg   +8.01% med   +2.67%; halves median (3.29, 1.12); ROBUST; all rows n=102 med -98.75%
- **HOLD15 lane B | dex=pumpswap & repeat_veto=no_tag**: n= 73 win  60.3% avg   +8.08% med   +2.67%; halves median (3.29, 2.46); ROBUST; all rows n=192 med -86.56%
- **HOLD15 lane B | filter_pass=F_block & repeat_veto=no_tag**: n= 61 win  62.3% avg   +5.32% med   +2.67%; halves median (3.29, 2.46); ROBUST; all rows n=148 med -89.98%
- **HOLD15 lane B | repeat_veto=no_tag**: n= 74 win  59.5% avg   +6.58% med   +2.56%; halves median (3.71, 2.35); ROBUST; all rows n=195 med -85.82%
- **HOLD15 lane B | dex=pumpswap & clone=clone**: n= 46 win  63.0% avg   +6.96% med   +2.56%; halves median (2.88, 2.46); ROBUST; all rows n=114 med -89.98%
- **HOLD15 lane B | vol1h_liq=>=20**: n= 33 win  66.7% avg  +11.68% med   +2.46%; halves median (1.34, 2.67); ROBUST; all rows n=83 med -101.07%
- **HOLD15 lane B | age_h=<1h**: n= 51 win  51.0% avg   +9.03% med   +2.46%; halves median (2.88, 1.12); ROBUST; all rows n=139 med -91.49%
- **HOLD15 lane B | clone=clone**: n= 47 win  61.7% avg   +4.62% med   +2.46%; halves median (2.88, 2.41); ROBUST; all rows n=115 med -91.49%
- **HOLD15 lane B | vol1h_liq=>=20 & dex=pumpswap**: n= 33 win  66.7% avg  +11.68% med   +2.46%; halves median (1.34, 2.67); ROBUST; all rows n=83 med -101.07%
- **HOLD15 lane B | vol1h_liq=>=20 & filter_pass=F_block**: n= 33 win  66.7% avg  +11.68% med   +2.46%; halves median (1.34, 2.67); ROBUST; all rows n=83 med -101.07%
- **HOLD15 lane B | vol1h_liq=>=20 & repeat_veto=no_tag**: n= 33 win  66.7% avg  +11.68% med   +2.46%; halves median (1.34, 2.67); ROBUST; all rows n=83 med -101.07%
- **HOLD15 lane B | age_h=<1h & repeat_veto=no_tag**: n= 51 win  51.0% avg   +9.03% med   +2.46%; halves median (2.88, 1.12); ROBUST; all rows n=139 med -91.49%
- **HOLD15 lane B | clone=clone & filter_pass=F_block**: n= 47 win  61.7% avg   +4.62% med   +2.46%; halves median (2.88, 2.41); ROBUST; all rows n=115 med -91.49%
- **HOLD15 lane B | clone=clone & repeat_veto=no_tag**: n= 47 win  61.7% avg   +4.62% med   +2.46%; halves median (2.88, 2.41); ROBUST; all rows n=115 med -91.49%
- **HOLD15 lane A | liq_mcap=>=.50 & source=gt_trend**: n= 30 win  66.7% avg   +7.73% med   +2.84%; halves median (-0.8, 3.47); not robust (one half <= 0); all rows n=73 med -103.00%
- **HOLD15 lane A | age_h=<1h & clone=clone**: n= 30 win  53.3% avg   +7.26% med   +2.67%; halves median (-0.8, 3.47); not robust (one half <= 0); all rows n=62 med -46.35%
- **HOLD15 lane A | age_h=<1h & filter_pass=F_block**: n= 32 win  53.1% avg   +4.84% med   +2.67%; halves median (-1.9, 4.44); not robust (one half <= 0); all rows n=75 med -47.80%
- **HOLD15 lane A | vol1h_liq=>=20**: n= 31 win  64.5% avg   +1.45% med   +2.35%; halves median (-0.8, 2.56); not robust (one half <= 0); all rows n=92 med -103.00%
- **HOLD15 lane A | vol1h_liq=>=20 & dex=pumpswap**: n= 31 win  64.5% avg   +1.45% med   +2.35%; halves median (-0.8, 2.56); not robust (one half <= 0); all rows n=92 med -103.00%
- **HOLD15 lane A | vol1h_liq=>=20 & filter_pass=F_block**: n= 31 win  64.5% avg   +1.45% med   +2.35%; halves median (-0.8, 2.56); not robust (one half <= 0); all rows n=92 med -103.00%
- **HOLD15 lane A | vol1h_liq=>=20 & repeat_veto=no_tag**: n= 31 win  64.5% avg   +1.45% med   +2.35%; halves median (-0.8, 2.56); not robust (one half <= 0); all rows n=92 med -103.00%
- **HOLD15 lane A | source=gt_trend & clone=clone**: n= 37 win  54.1% avg   +4.40% med   +2.35%; halves median (-2.42, 2.67); not robust (one half <= 0); all rows n=94 med -36.25%
- **HOLD15 lane A | dex=pumpswap & clone=clone**: n= 47 win  57.4% avg   +0.98% med   +2.28%; halves median (-2.32, 2.41); not robust (one half <= 0); all rows n=128 med -54.20%
- **HOLD15 lane A | clone=clone**: n= 49 win  55.1% avg   +0.71% med   +2.01%; halves median (-2.42, 2.35); not robust (one half <= 0); all rows n=133 med -46.47%
- **HOLD15 lane A | clone=clone & filter_pass=F_block**: n= 49 win  55.1% avg   +0.71% med   +2.01%; halves median (-2.42, 2.35); not robust (one half <= 0); all rows n=133 med -46.47%
- **HOLD15 lane A | clone=clone & repeat_veto=no_tag**: n= 49 win  55.1% avg   +0.71% med   +2.01%; halves median (-2.42, 2.35); not robust (one half <= 0); all rows n=133 med -46.47%
- **HOLD15 lane B | age_h=<1h & clone=clone**: n= 34 win  50.0% avg   +2.73% med   +1.12%; halves median (2.88, -0.21); not robust (one half <= 0); all rows n=82 med -98.75%

## 4. Best candidates (clean n>=30, ranked by median; single features and pairs)

By median (beware: a near-zero median with a very negative average = many flat trades plus a rug tail):
- TP30_S15_T30 lane B | liq_mcap=>=.50: n= 31 win  74.2% avg   -8.67% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & dex=pumpswap: n= 30 win  76.7% avg   -5.52% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & filter_pass=F_block: n= 31 win  74.2% avg   -8.67% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | liq_mcap=>=.50 & repeat_veto=no_tag: n= 31 win  74.2% avg   -8.67% med  +27.00%; halves median (27.0, 27.0)
- TP30_S15_T30 lane B | mcap=50-100k & filter_pass=F_block: n= 32 win  59.4% avg  -12.74% med  +18.77%; halves median (27.0, -32.75)
- TP30_S15_T30 lane B | age_h=<1h & filter_pass=F_block: n= 58 win  53.4% avg  -18.76% med  +18.77%; halves median (27.0, -28.17)
- TP30_S15_T30 lane B | dex=pumpswap & filter_pass=F_block: n= 68 win  54.4% avg  -18.08% med  +18.77%; halves median (27.0, -24.5)
- TP30_S15_T30 lane B | source=gt_trend & filter_pass=F_block: n= 54 win  53.7% avg  -21.30% med  +18.77%; halves median (27.0, -20.23)
- QT20_S12 lane B | liq_mcap=>=.50: n= 32 win  75.0% avg  -10.37% med  +17.00%; halves median (17.0, 17.0)
- QT20_S12 lane B | vol5m=25-50k: n= 32 win  56.2% avg  -15.13% med  +17.00%; halves median (-1.86, 17.0)

By average (what the bankroll actually earns):
- HOLD15 lane B | liq_mcap=>=.50 & clone=clone: n= 32 win  78.1% avg  +16.67% med   +3.17%; halves median (4.07, 2.74)
- HOLD15 lane A | liq_mcap=>=.50 & clone=clone: n= 30 win  76.7% avg  +14.42% med   +2.84%; halves median (2.88, 2.81)
- HOLD15 lane B | age_h=<1h & source=gt_trend: n= 36 win  58.3% avg  +13.26% med   +3.59%; halves median (4.07, 2.96)
- HOLD15 lane B | liq_mcap=>=.50 & dex=pumpswap: n= 42 win  76.2% avg  +12.31% med   +3.17%; halves median (4.43, 2.81)
- HOLD15 lane B | dex=pumpswap & source=gt_trend: n= 47 win  63.8% avg  +11.86% med   +3.47%; halves median (4.43, 2.74)
- HOLD15 lane B | vol1h_liq=>=20: n= 33 win  66.7% avg  +11.68% med   +2.46%; halves median (1.34, 2.67)
- HOLD15 lane B | vol1h_liq=>=20 & dex=pumpswap: n= 33 win  66.7% avg  +11.68% med   +2.46%; halves median (1.34, 2.67)
- HOLD15 lane B | vol1h_liq=>=20 & filter_pass=F_block: n= 33 win  66.7% avg  +11.68% med   +2.46%; halves median (1.34, 2.67)
- HOLD15 lane B | vol1h_liq=>=20 & repeat_veto=no_tag: n= 33 win  66.7% avg  +11.68% med   +2.46%; halves median (1.34, 2.67)
- HOLD15 lane B | liq_mcap=>=.50 & source=gt_trend: n= 34 win  70.6% avg  +11.37% med   +3.59%; halves median (4.43, 2.81)

## 5. Single-feature buckets for the lane A ladder (clean, n>=10)

- mcap: >=5M: n=62 med -3.2% avg -4.2%; 1-5M: n=33 med -6.9% avg -14.1%; 250k-1M: n=49 med -25.2% avg -25.5%; 100-250k: n=44 med -27.1% avg -27.9%; 50-100k: n=107 med -30.0% avg -36.6%; <50k: n=33 med -52.7% avg -45.2%
- liq: >=150k: n=99 med -3.2% avg -7.0%; 60-150k: n=103 med -7.2% avg -29.5%; 20-30k: n=35 med -31.1% avg -31.6%; 30-60k: n=41 med -37.7% avg -43.9%; <20k: n=50 med -45.4% avg -39.4%
- liq_mcap: >=.50: n=91 med -2.3% avg -36.5%; <.05: n=30 med -3.7% avg -5.6%; .05-.10: n=35 med -6.9% avg -16.0%; .10-.20: n=72 med -13.3% avg -22.4%; .20-.50: n=100 med -30.1% avg -29.4%
- vol5m: >=250k: n=79 med -0.9% avg -28.2%; 50-100k: n=78 med -8.0% avg -21.3%; 25-50k: n=127 med -12.6% avg -18.8%; 100-250k: n=44 med -45.4% avg -52.9%
- vol1h_liq: >=20: n=83 med -3.3% avg -33.9%; <2: n=93 med -3.4% avg -6.8%; 10-20: n=60 med -27.6% avg -35.0%; 2-5: n=51 med -29.7% avg -30.9%; 5-10: n=41 med -37.7% avg -36.0%
- vol5m_share_1h: <.10: n=75 med -4.2% avg -19.6%; .10-.20: n=95 med -7.3% avg -30.6%; .20-.35: n=61 med -14.0% avg -29.3%; >=.35: n=97 med -25.7% avg -25.1%
- p1h_pct: 0-25: n=94 med -3.3% avg -18.3%; <0: n=64 med -4.3% avg -11.6%; 50-100: n=67 med -26.6% avg -29.4%; 25-50: n=31 med -30.4% avg -33.9%; 100-200: n=72 med -32.6% avg -43.3%
- age_h: 2-6h: n=18 med -2.4% avg -23.9%; >=7d: n=88 med -3.3% avg -4.8%; 1-7d: n=11 med -14.2% avg -13.8%; 6-24h: n=24 med -18.4% avg -19.5%; 1-2h: n=46 med -25.7% avg -37.7%; <1h: n=141 med -35.9% avg -38.3%
- hour_et: 00-06: n=65 med -7.3% avg -32.6%; 06-12: n=96 med -8.8% avg -19.6%; 18-24: n=85 med -14.2% avg -28.6%; 12-18: n=82 med -18.0% avg -26.6%
- dex: raydium-clmm: n=30 med -3.2% avg -3.4%; meteora: n=11 med -3.2% avg -4.0%; raydium: n=15 med -7.0% avg -7.9%; pumpswap: n=266 med -25.6% avg -30.6%
- source: gt_vol24: n=37 med -2.9% avg -20.0%; gt_trend: n=224 med -7.0% avg -26.0%; ds_profiles: n=57 med -36.3% avg -29.7%
- clone: not_clone: n=164 med -6.9% avg -19.3%; clone: n=164 med -24.0% avg -33.1%
- filter_pass: F_pass: n=139 med -6.2% avg -15.8%; F_block: n=189 med -25.7% avg -33.9%
- repeat_veto: repeat: n=91 med -8.7% avg -25.1%; no_tag: n=237 med -10.7% avg -26.7%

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
