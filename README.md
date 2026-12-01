# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-01 02:29 UTC  
**Availability scope:** user-confirmed OKX EEA Stock Futures / X-Perp  
**OKX stock/ETF markets in configured universe:** 72  
**Public companies analysed:** 55  
**SHORT CORE:** 3  
**LONG CORE:** 6

## Model

Profitable companies use a PEG-like valuation framework plus growth and free-cash-flow quality. Loss-making/speculative-growth companies use **P/S, EV/Sales, operating margin and FCF** as the primary valuation lens, because huge EPS-growth percentages can be distorted by a tiny or negative base. Asset-proxy companies such as MSTR are excluded from the sales-multiple model and need a separate NAV/premium framework.

### SHORT CORE

Two routes: (1) classic expensive/slow-growth companies, or (2) loss-making companies with extreme sales multiples and weak margins/cash generation. A loss-making company at >=40x P/S or EV/Sales gets a minimum short-risk score of 80.

### LONG CORE

Requires established profitability, reasonable forward valuation, strong growth and positive FCF yield. Speculative/loss-making names cannot qualify for LONG CORE from PEG alone.

Scores are 0-100 heuristics. Revenue acceleration helps LONG and penalizes SHORT; deceleration does the opposite. Funding is not applicable to these Spot xStocks markets.

### Separate P/E trend model

This second ranking does **not replace** the main model. It compares trailing P/E with forward P/E and then checks whether expected EPS and revenue direction support the move. Falling forward P/E with positive growth raises the P/E-trend LONG score; rising forward P/E with weakening growth raises the P/E-trend SHORT score. Extreme absolute forward P/E is penalized on the LONG side.

### Price Timing / Dislocation layer

The final ranking adds entry timing without allowing price momentum to create a thesis by itself. Price move = **50% 24h return + 50% 7-day return**. A 25% absolute weighted move is maximum timing stress and can adjust the final score by up to 20 points. If a name is already LONG-qualified now or was LONG-qualified in the previous hourly run, a fall boosts LONG and a rally reduces it. If it is already SHORT-qualified, a rally boosts SHORT and a fall reduces it.

## Final model + Price Timing — LONG

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base LONG | Timing adj. | Final | Signal | Prev. LONG? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Marvell Technology, Inc. | MRVL | 3.1% | 0.1% | 1.6% | 90 | -1 | **89** | **CORE** | yes |
| 2 | NVIDIA Corporation | NVDA | 1.4% | -7.6% | -3.1% | 85 | +2 | **87** | **CORE** | yes |
| 3 | Taiwan Semiconductor Manufactur | TSM | 3.4% | 0.5% | 1.9% | 88 | -2 | **86** | **CORE** | yes |
| 4 | QUALCOMM Incorporated | QCOM | -4.8% | 3.2% | -0.8% | 85 | +1 | **86** | **CORE** | yes |
| 5 | Advanced Micro Devices, Inc. | AMD | 0.8% | -5.7% | -2.4% | 84 | +2 | **86** | **CORE** | yes |
| 6 | Sandisk Corporation | SNDK | -4.8% | -4.8% | -4.8% | 82 | +4 | **86** | **CORE** | yes |
| 7 | Credo Technology Group Holding  | CRDO | 4.2% | -1.7% | 1.3% | 82 | -1 | **81** | **CORE** | yes |
| 8 | AXT Inc | AXT | 4.4% | -0.2% | 2.1% | 82 | -2 | **80** | **CORE** | yes |
| 9 | Broadcom Inc. | AVGO | 3.8% | 3.4% | 3.6% | 82 | -3 | **79** | **CORE** | yes |
| 10 | Corning Incorporated | GLW | 3.3% | 0.3% | 1.8% | 80 | -1 | **79** | **CORE** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Rocket Lab Corporation | RKLB | 6.7% | 9.3% | 8.0% | 100 | +6 | **100** | **CORE** | yes |
| 2 | Moderna, Inc. | MRNA | 6.6% | 15.0% | 10.8% | 94 | +9 | **100** | **CORE** | yes |
| 3 | AST SpaceMobile, Inc. | ASTS | 6.5% | 11.4% | 8.9% | 80 | +7 | **87** | **CORE** | yes |
| 4 | USA Rare Earth, Inc. | USAR | 0.7% | -3.8% | -1.6% | 86 | -1 | **85** | **CORE** | yes |
| 5 | IonQ, Inc. | IONQ | 5.2% | 12.5% | 8.8% | 75 | +7 | **82** | **CORE** | yes |
| 6 | Cerebras Systems Inc. | CBRS | 5.6% | 1.1% | 3.4% | 71 | +3 | **74** | **WATCH** | yes |
| 7 | Okta, Inc. | OKTA | 4.2% | 4.8% | 4.5% | 60 | +4 | **64** | **WATCH** | yes |
| 8 | IREN LIMITED | IREN | 9.4% | 1.7% | 5.6% | 55 | +4 | **59** | **WATCH** | no |

## Combined model — LONG

Weighted score: **70% fundamental + 30% P/E trend**.

| Rank | Company | OKX | Fundamental LONG | P/E trend LONG | Combined | Signal |
|---:|---|---|---:|---:|---:|---|
| 1 | Marvell Technology, Inc. | `MRVL` | 85 | 100 | **90** | **CORE** |
| 2 | Taiwan Semiconductor Manufactur | `TSM` | 90 | 85 | **88** | **CORE** |
| 3 | QUALCOMM Incorporated | `QCOM` | 100 | 50 | **85** | **CORE** |
| 4 | NVIDIA Corporation | `NVDA` | 83 | 90 | **85** | **CORE** |
| 5 | Advanced Micro Devices, Inc. | `AMD` | 77 | 100 | **84** | **CORE** |
| 6 | Sandisk Corporation | `SNDK` | 82 | 82 | **82** | **CORE** |
| 7 | Credo Technology Group Holding  | `CRDO` | 75 | 100 | **82** | **CORE** |
| 8 | AXT Inc | `AXT` | 75 | 100 | **82** | **CORE** |
| 9 | Broadcom Inc. | `AVGO` | 75 | 100 | **82** | **CORE** |
| 10 | Corning Incorporated | `GLW` | 77 | 86 | **80** | **CORE** |

## Combined model — SHORT

Weighted score: **70% fundamental + 30% P/E trend**.

| Rank | Company | OKX | Fundamental SHORT | P/E trend SHORT | Combined | Signal |
|---:|---|---|---:|---:|---:|---|
| 1 | Rocket Lab Corporation | `RKLB` | 100 | 0 | **100** | **CORE** |
| 2 | Moderna, Inc. | `MRNA` | 94 | 0 | **94** | **WATCH** |
| 3 | USA Rare Earth, Inc. | `USAR` | 86 | 0 | **86** | **CORE** |
| 4 | AST SpaceMobile, Inc. | `ASTS` | 80 | 0 | **80** | **WATCH** |
| 5 | IonQ, Inc. | `IONQ` | 75 | 0 | **75** | **WATCH** |
| 6 | Cerebras Systems Inc. | `CBRS` | 71 | 0 | **71** | **WATCH** |
| 7 | Okta, Inc. | `OKTA` | 80 | 13 | **60** | **WATCH** |

## P/E Compression + Growth — LONG

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | LONG score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Marvell Technology, Inc. | `MRVL` | 47.7 | 19.6 | -58.9% | 74.8% | 63.9% | accelerating | **100** | **CORE** |
| 2 | Advanced Micro Devices, Inc. | `AMD` | 91.4 | 24.3 | -73.5% | 117.7% | 83.3% | accelerating | **100** | **CORE** |
| 3 | Credo Technology Group Holding  | `CRDO` | 39.5 | 12.4 | -68.6% | 53.9% | 55.0% | decelerating | **100** | **CORE** |
| 4 | AXT Inc | `AXT` | 67.8 | 14.9 | -78.0% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 5 | Broadcom Inc. | `AVGO` | 41.4 | 16.8 | -59.5% | 65.7% | 64.7% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 44.0 | 15.4 | -65.0% | 51.8% | 38.8% | decelerating | **100** | **CORE** |
| 7 | Oracle Corporation | `ORCL` | 16.8 | 10.0 | -40.5% | 35.7% | 45.7% | accelerating | **95** | **CORE** |
| 8 | Arm Holdings plc | `ARM` | 196.9 | 55.5 | -71.8% | 36.5% | 37.3% | accelerating | **95** | **CORE** |
| 9 | Bloom Energy Corporation | `BE` | 116.6 | 35.9 | -69.2% | 63.8% | 58.8% | decelerating | **92** | **CORE** |
| 10 | NVIDIA Corporation | `NVDA` | 16.3 | 9.2 | -43.5% | 71.7% | 71.1% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.1 | 37.8 | 1109.8% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Alphabet Inc. | `GOOGL` | 15.4 | 19.3 | 25.2% | -23.8% | 27.4% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 41.4 | 33.8 | -27.6% | 758.2 | 36.5% | -0.6% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **94** | **WATCH** | 39.1 | 38.7 | -80.8% | -58.2 | 11.3% | -0.6% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 156.7 | 130.3 | -984.3% | 28.7 | 872.0% | -10.1% |
| 4 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 12.3 | 11.6 | 7.7% | 49.4 | 10.1% | 2.7% |
| 5 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 80.2 | 72.5 | -393.3% | -21.0 | 241.4% | -16.5% |
| 6 | IonQ, Inc. | `IONQ-USDT-SWAP` | **75** | **WATCH** | 32.0 | 27.5 | -306.3% | -18.5 | 71.2% | -1.0% |
| 7 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **71** | **WATCH** | 32.0 | 24.2 | -99.3% | 53.6 | 214.4% | — |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 4.2 | 4.4 | 20.8% | 14.0 | 15.4% | 5.0% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.4 | 2.5 | 58.0% | 15.6 | 38.1% | 55.0% |
| 3 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **85** | **WATCH** | 13.8 | 13.6 | 16.8% | 19.6 | 63.9% | 1.8% |
| 4 | Applovin Corporation | `APP-USDT-SWAP` | **83** | **CORE** | 17.8 | 17.9 | 77.8% | 19.6 | 25.7% | 2.7% |
| 5 | NVIDIA Corporation | `NVDA-USDT-SWAP` | **83** | **CORE** | 10.2 | 10.0 | 66.1% | 9.2 | 71.1% | 2.7% |
| 6 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.5 | 3.4 | 72.7% | 2.5 | 22.6% | 11.0% |
| 7 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 5.3 | 5.7 | 16.8% | 23.9 | 21.2% | 0.9% |
| 8 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **77** | **WATCH** | 12.3 | 11.8 | 45.7% | 20.3 | 29.4% | — |
| 9 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 15.6 | 15.3 | 17.8% | 24.3 | 83.3% | 1.0% |
| 10 | Applied Materials, Inc. | `AMAT-USDT-SWAP` | **75** | **WATCH** | 7.6 | 7.5 | 32.9% | 13.4 | 21.2% | 1.0% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Strategy Inc | `MSTR` | 79.55 | 233.27 | **193.2%** | 15 | USD |
| 2 | Hyperliquid Strategies Inc | `PURR` | 7.74 | 22.50 | **190.7%** | 4 | USD |
| 3 | Sandisk Corporation | `SNDK` | 89.83 | 238.92 | **166.0%** | 24 | USD |
| 4 | Applied Optoelectronics, Inc. | `AAOI` | 42.08 | 109.00 | **159.0%** | 5 | USD |
| 5 | Nebius Group N.V. | `NBIS` | 95.33 | 231.60 | **142.9%** | 20 | USD |
| 6 | CoreWeave, Inc. | `CRWV` | 47.96 | 114.45 | **138.6%** | 38 | USD |
| 7 | SamsungElec | `SAMSUNG` | 195200.00 | 454611.12 | **132.9%** | 36 | KRW |
| 8 | SK hynix | `SKHYNIX` | 1294000.00 | 2898178.00 | **124.0%** | 39 | KRW |
| 9 | Credo Technology Group Holding  | `CRDO` | 120.43 | 269.05 | **123.4%** | 19 | USD |
| 10 | AXT Inc | `AXT` | 37.96 | 82.77 | **118.0%** | 7 | USD |
| 11 | Micron Technology, Inc. | `MU` | 690.46 | 1503.02 | **117.7%** | 45 | USD |
| 12 | Oracle Corporation | `ORCL` | 110.44 | 236.18 | **113.9%** | 40 | USD |
| 13 | Cerebras Systems Inc. | `CBRS` | 99.56 | 210.18 | **111.1%** | 11 | USD |
| 14 | IonQ, Inc. | `IONQ` | 26.26 | 54.27 | **106.7%** | 14 | USD |
| 15 | SOFTBANK GROUP CORP | `SOFTBANK` | 3258.00 | 6667.36 | **104.6%** | 18 | JPY |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 243.80 | 163.74 | **-32.8%** | 19 | USD |
| 2 | Apple Inc. | `AAPL` | 354.00 | 347.36 | **-1.9%** | 38 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 4.2 | 4.4 | 20.8% | 14.0 | 26.6% | 15.4% | 5.0% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 41.4 | 33.8 | -27.6% | 758.2 | 77.8% | 36.5% | -0.6% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 39.1 | 38.7 | -80.8% | -58.2 | 39.0% | 11.3% | -0.6% | **0** | **94 WATCH** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.4 | 2.5 | 58.0% | 15.6 | 33.8% | 38.1% | 55.0% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 156.7 | 130.3 | -984.3% | 28.7 | 77.7% | 872.0% | -10.1% | **0** | **86 CORE** |
| Marvell Technology, Inc. | `MRVL` | 13.8 | 13.6 | 16.8% | 19.6 | 74.8% | 63.9% | 1.8% | **85 WATCH** | **13** |
| NVIDIA Corporation | `NVDA` | 10.2 | 10.0 | 66.1% | 9.2 | 71.7% | 71.1% | 2.7% | **83 CORE** | **10** |
| Applovin Corporation | `APP` | 17.8 | 17.9 | 77.8% | 19.6 | 27.6% | 25.7% | 2.7% | **83 CORE** | **10** |
| Sandisk Corporation | `SNDK` | 3.5 | 3.4 | 72.7% | 2.5 | 24.9% | 22.6% | 11.0% | **82 CORE** | **10** |
| Okta, Inc. | `OKTA` | 12.3 | 11.6 | 7.7% | 49.4 | 11.5% | 10.1% | 2.7% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 80.2 | 72.5 | -393.3% | -21.0 | 24.2% | 241.4% | -16.5% | **0** | **80 WATCH** |
| Advanced Micro Devices, Inc. | `AMD` | 15.6 | 15.3 | 17.8% | 24.3 | 117.7% | 83.3% | 1.0% | **77 WATCH** | **13** |
| Corning Incorporated | `GLW` | 5.3 | 5.7 | 16.8% | 23.9 | 34.8% | 21.2% | 0.9% | **77 WATCH** | **13** |
| Robinhood Markets, Inc. | `HOOD` | 12.3 | 11.8 | 45.7% | 20.3 | 39.9% | 29.4% | — | **77 WATCH** | **0** |
| Credo Technology Group Holding  | `CRDO` | 14.2 | 13.8 | 31.7% | 12.4 | 53.9% | 55.0% | 1.1% | **75 WATCH** | **18** |
| AXT Inc | `AXT` | 14.6 | 12.2 | 19.6% | 14.9 | 116.3% | 111.5% | 0.7% | **75 WATCH** | **28** |
| Broadcom Inc. | `AVGO` | 17.4 | 17.8 | 48.8% | 16.8 | 65.7% | 64.7% | 2.0% | **75 WATCH** | **28** |
| Applied Materials, Inc. | `AMAT` | 7.6 | 7.5 | 32.9% | 13.4 | 28.5% | 21.2% | 1.0% | **75 WATCH** | **18** |
| Western Digital Corporation | `WDC` | 8.3 | 8.3 | 40.9% | 8.1 | 60.8% | 39.1% | 2.3% | **75 WATCH** | **18** |
| IonQ, Inc. | `IONQ` | 32.0 | 27.5 | -306.3% | -18.5 | -41.0% | 71.2% | -1.0% | **0** | **75 WATCH** |
| Cerebras Systems Inc. | `CBRS` | 32.0 | 24.2 | -99.3% | 53.6 | 543.0% | 214.4% | — | **0** | **71 WATCH** |
| Oracle Corporation | `ORCL` | 4.8 | 6.6 | 34.3% | 10.0 | 35.7% | 45.7% | -13.3% | **70 WATCH** | **10** |
| Micron Technology, Inc. | `MU` | 5.9 | 5.6 | 74.6% | 3.4 | 16.7% | 14.7% | 3.7% | **70 CORE** | **30** |
| XIAOMI-W | `XIAOMI` | 1.5 | 1.4 | 3.3% | 18.2 | 39.3% | 15.9% | -5.4% | **70 WATCH** | **10** |
| Microsoft Corporation | `MSFT` | 10.4 | 10.6 | 47.1% | 20.1 | 20.8% | 20.8% | 0.1% | **69 WATCH** | **3** |
| Adobe Inc. | `ADBE` | 3.4 | 3.4 | 36.3% | 8.3 | 12.0% | 9.1% | 10.6% | **65 WATCH** | **30** |
| Tesla, Inc. | `TSLA` | 15.8 | 15.5 | 3.4% | 191.6 | 25.2% | 14.1% | 0.3% | **30** | **63** |
| Coherent Corp. | `COHR` | 6.0 | 6.4 | 14.1% | 15.4 | 51.8% | 38.8% | -3.5% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 10.7 | 10.8 | 33.0% | 33.5 | 12.4% | 8.1% | 2.1% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 8.1 | 8.6 | 32.2% | 27.2 | 5.5% | -3.0% | 1.1% | **0** | **58** |
| Meta Platforms, Inc. | `META` | 6.7 | 6.8 | 37.8% | 17.8 | 16.5% | 21.9% | 1.0% | **57 WATCH** | **38** |
| IREN LIMITED | `IREN` | 9.1 | 18.7 | -72.9% | 55.1 | 116.3% | 200.8% | — | **0** | **55** |
| Netflix, Inc. | `NFLX` | 5.1 | 5.3 | 31.3% | 16.3 | 5.4% | 10.7% | 10.1% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.4 | 0.4 | -14.8% | -9.9 | 85.7% | 24.3% | -46.7% | **0** | **50** |
| Palantir Technologies Inc. | `PLTR` | 55.7 | 54.3 | 45.6% | 66.2 | 49.3% | 54.1% | 0.7% | **45** | **48** |
| Bloom Energy Corporation | `BE` | 14.9 | 14.9 | 14.3% | 35.9 | 63.8% | 58.8% | -0.0% | **45** | **35** |
| SamsungElec | `SAMSUNG` | 2.1 | 1.8 | 46.1% | 2.5 | 62.6% | 40.9% | 9.3% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.4 | 6.5% | 11.3% | -52.3% | **35** | **45** |
| Dell Technologies Inc. | `DELL` | 1.2 | 1.3 | 11.2% | 10.7 | 7.6% | 21.2% | -0.2% | **30** | **45** |
| Arm Holdings plc | `ARM` | 33.5 | 33.0 | 17.0% | 55.5 | 36.5% | 37.3% | 0.6% | **43** | **33** |
| Circle Internet Group, Inc. | `CRCL` | 4.1 | 3.5 | 11.3% | 33.9 | 3.2% | 24.2% | 2.1% | **20** | **43** |
| Nebius Group N.V. | `NBIS` | 12.8 | 16.7 | -18.7% | -31.3 | -1706.3% | 289.8% | -73.0% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 2.7 | 9.0 | -0.5% | -26.9 | 24.0% | 106.9% | -73.7% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 2.2 | 5.7 | -6.3% | 11.0 | 175.4% | 5.8% | -5.5% | **0** | **40** |
| Coinbase Global, Inc. | `COIN` | 5.1 | 4.7 | 0.1% | 41.0 | 1094.3% | 25.0% | 13.4% | **35** | **25** |
| SK hynix | `SKHYNIX` | 3.4 | 2.9 | 74.5% | 2.4 | 50.0% | 60.7% | — | **30** | **5** |
| Lumentum Holdings Inc. | `LITE` | 13.3 | 13.2 | 23.4% | 13.7 | 59.8% | 58.4% | 0.3% | **30** | **23** |
| SK hynix | `SKHY` | 3.4 | 2.9 | 74.5% | 2.4 | 50.0% | 60.7% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.7 | 7.5 | 33.3% | 19.3 | -23.8% | 27.4% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.5 | 3.7 | 13.1% | 23.7 | -16.6% | 15.8% | -1.2% | **0** | **30** |
| Intel Corporation | `INTC` | 5.3 | 5.5 | 10.3% | 33.1 | 20.4% | 11.9% | 0.3% | **5** | **28** |
| Strategy Inc | `MSTR` | 68.4 | 96.1 | -1100.1% | 4.6 | 417.1% | 3.1% | -9.6% | **25** | **25** |
| BitMine Immersion Technologies, | `BMNR` | 67.6 | 65.4 | -216.3% | 14.3 | 105.7% | 197.6% | -1.2% | **25** | **25** |
| Applied Optoelectronics, Inc. | `AAOI` | 5.1 | 4.8 | -6.8% | 12.5 | 383.4% | 135.1% | -34.3% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 98.8 | 87.0 | 6252.0% | 37.8 | -79.8% | 22.8% | — | **0** | **25** |

## Files

- `scanner.py` — scanner and scoring logic
- `hk_btc_correlation.py` — BTC/Hong Kong correlation scanner
- `reports/latest.md` — latest full report
- `reports/hk_btc_latest.md` — BTC vs Hang Seng/HSTECH/Xiaomi correlation report
- `data/latest.csv` — latest machine-readable snapshot, including analyst targets/gap
- `data/history.csv` — hourly history of **all companies** for later backtests
- `data/hk_btc_history.csv` — rolling BTC/Hong Kong correlation history
- `.github/workflows/hourly-okx-scanner.yml` — hourly GitHub Action

## Data

The configured universe can be pinned to the exact OKX EEA xStocks/USDC markets confirmed in the user's app. When that allowlist is present it overrides the broader public catalogue. Yahoo Finance/yfinance supplies company valuation, cash-flow and analyst-growth estimates. ETFs can exist in the OKX universe but are excluded from the company-fundamentals ranking.

### Optional account-accurate filter

Add read-only GitHub Actions secrets `OKX_API_KEY`, `OKX_API_SECRET`, and `OKX_API_PASSPHRASE`. The scanner will then query the authenticated OKX EEA account-instruments endpoint and only score contracts available to that account. Do not grant Trade or Withdraw permission for this scanner.

This is a quantitative research screen, not an automatic trading system. It does not place orders or select leverage.
