# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-01 21:26 UTC  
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
| 1 | NVIDIA Corporation | NVDA | 2.7% | 0.8% | 1.8% | 85 | -1 | **84** | **CORE** | yes |
| 2 | QUALCOMM Incorporated | QCOM | -0.0% | 3.5% | 1.7% | 85 | -1 | **84** | **CORE** | yes |
| 3 | Taiwan Semiconductor Manufactur | TSM | 3.5% | 8.3% | 5.9% | 88 | -5 | **83** | **CORE** | yes |
| 4 | Credo Technology Group Holding  | CRDO | -2.8% | 9.9% | 3.5% | 82 | -3 | **79** | **CORE** | yes |
| 5 | Oracle Corporation | ORCL | -1.1% | -0.2% | -0.7% | 78 | +1 | **79** | **CORE** | yes |
| 6 | Microsoft Corporation | MSFT | -2.4% | -4.2% | -3.3% | 76 | +3 | **79** | **CORE** | yes |
| 7 | Advanced Micro Devices, Inc. | AMD | 8.4% | 12.2% | 10.3% | 84 | -8 | **76** | **CORE** | yes |
| 8 | Marvell Technology, Inc. | MRVL | 6.0% | 16.8% | 11.4% | 84 | -9 | **75** | **CORE** | yes |
| 9 | Broadcom Inc. | AVGO | 5.4% | 13.5% | 9.5% | 82 | -8 | **74** | **WATCH** | yes |
| 10 | Robinhood Markets, Inc. | HOOD | 6.5% | 12.5% | 9.5% | 80 | -8 | **72** | **WATCH** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Rocket Lab Corporation | RKLB | 7.2% | 26.6% | 16.9% | 100 | +14 | **100** | **CORE** | yes |
| 2 | Moderna, Inc. | MRNA | -2.2% | 4.9% | 1.4% | 94 | +1 | **95** | **CORE** | yes |
| 3 | USA Rare Earth, Inc. | USAR | 8.0% | 9.1% | 8.6% | 86 | +7 | **93** | **CORE** | yes |
| 4 | AST SpaceMobile, Inc. | ASTS | 3.4% | 25.2% | 14.3% | 80 | +11 | **91** | **CORE** | yes |
| 5 | Cerebras Systems Inc. | CBRS | 17.3% | 31.5% | 24.4% | 71 | +20 | **91** | **CORE** | yes |
| 6 | IonQ, Inc. | IONQ | 6.2% | 24.5% | 15.4% | 75 | +12 | **87** | **CORE** | yes |
| 7 | IREN LIMITED | IREN | 6.0% | 21.9% | 13.9% | 55 | +11 | **66** | **WATCH** | yes |
| 8 | Okta, Inc. | OKTA | -4.6% | 4.1% | -0.2% | 60 | +0 | **60** | **WATCH** | yes |

## Combined model — LONG

Weighted score: **70% fundamental + 30% P/E trend**.

| Rank | Company | OKX | Fundamental LONG | P/E trend LONG | Combined | Signal |
|---:|---|---|---:|---:|---:|---|
| 1 | Taiwan Semiconductor Manufactur | `TSM` | 90 | 85 | **88** | **CORE** |
| 2 | QUALCOMM Incorporated | `QCOM` | 100 | 50 | **85** | **CORE** |
| 3 | NVIDIA Corporation | `NVDA` | 83 | 90 | **85** | **CORE** |
| 4 | Advanced Micro Devices, Inc. | `AMD` | 77 | 100 | **84** | **CORE** |
| 5 | Marvell Technology, Inc. | `MRVL` | 77 | 100 | **84** | **CORE** |
| 6 | Credo Technology Group Holding  | `CRDO` | 75 | 100 | **82** | **CORE** |
| 7 | Broadcom Inc. | `AVGO` | 75 | 100 | **82** | **CORE** |
| 8 | AXT Inc | `AXT` | 75 | 100 | **82** | **CORE** |
| 9 | Robinhood Markets, Inc. | `HOOD` | 77 | 86 | **80** | **CORE** |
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
| 1 | Credo Technology Group Holding  | `CRDO` | 41.5 | 12.0 | -71.0% | 53.9% | 55.0% | decelerating | **100** | **CORE** |
| 2 | Advanced Micro Devices, Inc. | `AMD` | 99.1 | 26.3 | -73.4% | 117.7% | 83.3% | accelerating | **100** | **CORE** |
| 3 | Marvell Technology, Inc. | `MRVL` | 50.5 | 20.8 | -58.8% | 74.8% | 63.9% | accelerating | **100** | **CORE** |
| 4 | Broadcom Inc. | `AVGO` | 43.7 | 17.7 | -59.5% | 65.7% | 64.7% | decelerating | **100** | **CORE** |
| 5 | AXT Inc | `AXT` | 81.7 | 15.7 | -80.8% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 55.0 | 16.9 | -69.3% | 51.8% | 38.8% | decelerating | **100** | **CORE** |
| 7 | Oracle Corporation | `ORCL` | 17.1 | 9.9 | -42.3% | 35.7% | 45.7% | accelerating | **95** | **CORE** |
| 8 | Arm Holdings plc | `ARM` | 195.1 | 58.0 | -70.3% | 36.5% | 37.3% | accelerating | **95** | **CORE** |
| 9 | Bloom Energy Corporation | `BE` | 129.1 | 42.4 | -67.1% | 63.8% | 58.8% | decelerating | **92** | **CORE** |
| 10 | NVIDIA Corporation | `NVDA` | 16.8 | 9.4 | -43.9% | 71.7% | 71.1% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.5 | 40.5 | 1051.2% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Alphabet Inc. | `GOOGL` | 15.6 | 19.5 | 25.1% | -23.8% | 27.4% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 44.4 | 33.8 | -27.6% | 812.9 | 36.5% | -0.6% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **94** | **WATCH** | 38.2 | 38.7 | -80.8% | -56.9 | 11.3% | -0.6% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 169.3 | 130.8 | -984.3% | -34.7 | 872.0% | -9.3% |
| 4 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 11.7 | 11.6 | 7.7% | 47.1 | 10.1% | 2.9% |
| 5 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 82.9 | 72.5 | -393.3% | -18.3 | 241.4% | -16.0% |
| 6 | IonQ, Inc. | `IONQ-USDT-SWAP` | **75** | **WATCH** | 33.9 | 27.5 | -306.3% | -19.6 | 71.2% | -0.9% |
| 7 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **71** | **WATCH** | 37.5 | 24.2 | -99.3% | 62.9 | 214.4% | — |
| 8 | Hyperliquid Strategies Inc | `PURR-USDT-SWAP` | **25** | **WATCH** | 105.9 | 87.0 | 6252.0% | 40.5 | 22.8% | — |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 4.2 | 4.4 | 20.8% | 14.0 | 15.4% | 5.0% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.4 | 2.5 | 58.0% | 16.2 | 38.1% | 53.1% |
| 3 | NVIDIA Corporation | `NVDA-USDT-SWAP` | **83** | **CORE** | 10.5 | 10.0 | 66.1% | 9.4 | 71.1% | 2.6% |
| 4 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.7 | 3.4 | 72.7% | 2.6 | 22.6% | 10.5% |
| 5 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 10.2 | 10.6 | 47.1% | 19.6 | 20.8% | 0.1% |
| 6 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 5.7 | 5.7 | 16.8% | 26.0 | 21.2% | 0.9% |
| 7 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **77** | **WATCH** | 13.1 | 11.8 | 45.7% | 21.6 | 29.4% | — |
| 8 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **77** | **WATCH** | 14.6 | 13.6 | 16.8% | 20.8 | 63.9% | 1.7% |
| 9 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 16.9 | 15.3 | 17.8% | 26.3 | 83.3% | 1.0% |
| 10 | Applovin Corporation | `APP-USDT-SWAP` | **75** | **CORE** | 18.6 | 17.9 | 77.8% | 20.4 | 25.7% | 2.6% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 8.30 | 22.50 | **171.1%** | 4 | USD |
| 2 | Strategy Inc | `MSTR` | 85.39 | 222.38 | **160.4%** | 16 | USD |
| 3 | Sandisk Corporation | `SNDK` | 93.87 | 238.92 | **154.5%** | 24 | USD |
| 4 | Applied Optoelectronics, Inc. | `AAOI` | 43.80 | 109.00 | **148.9%** | 5 | USD |
| 5 | SamsungElec | `SAMSUNG` | 193200.00 | 446694.44 | **131.2%** | 36 | KRW |
| 6 | Credo Technology Group Holding  | `CRDO` | 117.02 | 269.05 | **129.9%** | 19 | USD |
| 7 | SK hynix | `SKHYNIX` | 1260000.00 | 2875101.00 | **128.2%** | 39 | KRW |
| 8 | Nebius Group N.V. | `NBIS` | 103.64 | 231.60 | **123.5%** | 20 | USD |
| 9 | CoreWeave, Inc. | `CRWV` | 51.03 | 112.67 | **120.8%** | 39 | USD |
| 10 | Oracle Corporation | `ORCL` | 109.23 | 236.18 | **116.2%** | 40 | USD |
| 11 | AXT Inc | `AXT` | 40.03 | 82.77 | **106.8%** | 7 | USD |
| 12 | SOFTBANK GROUP CORP | `SOFTBANK` | 3235.00 | 6667.36 | **106.1%** | 18 | JPY |
| 13 | Micron Technology, Inc. | `MU` | 731.58 | 1503.02 | **105.4%** | 45 | USD |
| 14 | IonQ, Inc. | `IONQ` | 27.89 | 54.27 | **94.6%** | 14 | USD |
| 15 | Circle Internet Group, Inc. | `CRCL` | 49.52 | 95.30 | **92.4%** | 26 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 238.53 | 163.74 | **-31.4%** | 19 | USD |
| 2 | Apple Inc. | `AAPL` | 351.19 | 347.36 | **-1.1%** | 38 | USD |
| 3 | Tesla, Inc. | `TSLA` | 424.46 | 421.98 | **-0.6%** | 41 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 4.2 | 4.4 | 20.8% | 14.0 | 26.6% | 15.4% | 5.0% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 44.4 | 33.8 | -27.6% | 812.9 | 77.8% | 36.5% | -0.6% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 38.2 | 38.7 | -80.8% | -56.9 | 39.0% | 11.3% | -0.6% | **0** | **94 WATCH** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.4 | 2.5 | 58.0% | 16.2 | 33.8% | 38.1% | 53.1% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 169.3 | 130.8 | -984.3% | -34.7 | 77.7% | 872.0% | -9.3% | **0** | **86 CORE** |
| NVIDIA Corporation | `NVDA` | 10.5 | 10.0 | 66.1% | 9.4 | 71.7% | 71.1% | 2.6% | **83 CORE** | **10** |
| Sandisk Corporation | `SNDK` | 3.7 | 3.4 | 72.7% | 2.6 | 24.9% | 22.6% | 10.5% | **82 CORE** | **10** |
| Okta, Inc. | `OKTA` | 11.7 | 11.6 | 7.7% | 47.1 | 11.5% | 10.1% | 2.9% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 82.9 | 72.5 | -393.3% | -18.3 | 24.2% | 241.4% | -16.0% | **0** | **80 WATCH** |
| Microsoft Corporation | `MSFT` | 10.2 | 10.6 | 47.1% | 19.6 | 20.8% | 20.8% | 0.1% | **77 WATCH** | **3** |
| Advanced Micro Devices, Inc. | `AMD` | 16.9 | 15.3 | 17.8% | 26.3 | 117.7% | 83.3% | 1.0% | **77 WATCH** | **13** |
| Marvell Technology, Inc. | `MRVL` | 14.6 | 13.6 | 16.8% | 20.8 | 74.8% | 63.9% | 1.7% | **77 WATCH** | **13** |
| Robinhood Markets, Inc. | `HOOD` | 13.1 | 11.8 | 45.7% | 21.6 | 39.9% | 29.4% | — | **77 WATCH** | **0** |
| Corning Incorporated | `GLW` | 5.7 | 5.7 | 16.8% | 26.0 | 34.8% | 21.2% | 0.9% | **77 WATCH** | **13** |
| Credo Technology Group Holding  | `CRDO` | 13.8 | 13.8 | 31.7% | 12.0 | 53.9% | 55.0% | 1.1% | **75 WATCH** | **28** |
| Broadcom Inc. | `AVGO` | 18.3 | 17.8 | 48.8% | 17.7 | 65.7% | 64.7% | 1.9% | **75 WATCH** | **28** |
| Applied Materials, Inc. | `AMAT` | 8.0 | 7.6 | 32.9% | 13.9 | 28.5% | 21.2% | 0.9% | **75 WATCH** | **18** |
| AXT Inc | `AXT` | 15.4 | 12.2 | 19.6% | 15.7 | 116.3% | 111.5% | 0.7% | **75 WATCH** | **28** |
| Western Digital Corporation | `WDC` | 8.7 | 8.3 | 40.9% | 8.5 | 60.8% | 39.1% | 2.2% | **75 WATCH** | **18** |
| Applovin Corporation | `APP` | 18.6 | 17.9 | 77.8% | 20.4 | 27.6% | 25.7% | 2.6% | **75 CORE** | **10** |
| IonQ, Inc. | `IONQ` | 33.9 | 27.5 | -306.3% | -19.6 | -41.0% | 71.2% | -0.9% | **0** | **75 WATCH** |
| Cerebras Systems Inc. | `CBRS` | 37.5 | 24.2 | -99.3% | 62.9 | 543.0% | 214.4% | — | **0** | **71 WATCH** |
| Oracle Corporation | `ORCL` | 4.7 | 6.6 | 34.3% | 9.9 | 35.7% | 45.7% | -13.5% | **70 WATCH** | **10** |
| XIAOMI-W | `XIAOMI` | 1.5 | 1.4 | 3.3% | 17.7 | 39.3% | 15.9% | -5.5% | **70 WATCH** | **10** |
| Micron Technology, Inc. | `MU` | 6.2 | 5.6 | 74.6% | 3.6 | 16.7% | 14.7% | 3.5% | **70 CORE** | **30** |
| Adobe Inc. | `ADBE` | 3.3 | 3.4 | 36.3% | 8.1 | 12.0% | 9.1% | 10.8% | **65 WATCH** | **30** |
| Tesla, Inc. | `TSLA` | 16.2 | 15.5 | 3.4% | 196.2 | 25.2% | 14.1% | 0.3% | **30** | **63** |
| Coherent Corp. | `COHR` | 6.6 | 6.4 | 14.1% | 16.9 | 51.8% | 38.8% | -3.2% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 10.7 | 10.8 | 33.0% | 33.2 | 12.4% | 8.1% | 2.1% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 7.9 | 8.6 | 32.2% | 26.6 | 5.5% | -3.0% | 1.1% | **0** | **58** |
| Meta Platforms, Inc. | `META` | 6.9 | 6.8 | 37.8% | 18.2 | 16.5% | 21.9% | 1.0% | **57 WATCH** | **38** |
| Bloom Energy Corporation | `BE` | 17.5 | 14.9 | 14.3% | 42.4 | 63.8% | 58.8% | -0.0% | **40** | **55** |
| IREN LIMITED | `IREN` | 9.6 | 18.7 | -72.9% | 58.4 | 116.3% | 200.8% | — | **0** | **55** |
| Netflix, Inc. | `NFLX` | 5.0 | 5.3 | 31.3% | 16.2 | 5.4% | 10.7% | 10.2% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.5 | 0.4 | -14.8% | -11.0 | 86.1% | 24.3% | -42.1% | **0** | **50** |
| Palantir Technologies Inc. | `PLTR` | 59.7 | 54.3 | 45.6% | 70.9 | 50.2% | 54.5% | 0.6% | **45** | **48** |
| SamsungElec | `SAMSUNG` | 2.1 | 1.8 | 46.1% | 2.5 | 61.8% | 40.9% | 9.4% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.7 | 6.5% | 11.3% | -48.5% | **35** | **45** |
| Dell Technologies Inc. | `DELL` | 1.3 | 1.3 | 11.2% | 10.2 | 7.6% | 21.8% | -0.2% | **30** | **45** |
| Arm Holdings plc | `ARM` | 35.1 | 33.0 | 17.0% | 58.0 | 36.5% | 37.3% | 0.6% | **43** | **33** |
| Circle Internet Group, Inc. | `CRCL` | 4.2 | 3.5 | 11.3% | 34.9 | 3.6% | 24.2% | 2.1% | **20** | **43** |
| Nebius Group N.V. | `NBIS` | 13.9 | 16.7 | -18.7% | -34.0 | -3930.8% | 291.4% | -67.2% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 2.9 | 9.0 | -0.5% | -28.6 | 25.0% | 107.0% | -69.2% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 2.2 | 5.8 | -6.3% | 11.0 | 175.4% | 5.8% | -5.6% | **0** | **40** |
| Coinbase Global, Inc. | `COIN` | 5.3 | 4.7 | 0.1% | 43.0 | 1094.3% | 25.0% | 12.7% | **35** | **25** |
| SK hynix | `SKHYNIX` | 3.3 | 3.0 | 74.5% | 2.3 | 50.1% | 60.3% | — | **30** | **5** |
| Lumentum Holdings Inc. | `LITE` | 14.1 | 13.2 | 23.4% | 14.5 | 59.8% | 58.4% | 0.3% | **30** | **23** |
| SK hynix | `SKHY` | 3.3 | 3.0 | 74.5% | 2.3 | 50.1% | 60.3% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.8 | 7.5 | 33.3% | 19.5 | -23.8% | 27.4% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.6 | 3.7 | 13.1% | 24.0 | -16.6% | 15.8% | -1.2% | **0** | **30** |
| Intel Corporation | `INTC` | 5.5 | 5.5 | 10.3% | 35.0 | 20.4% | 11.9% | 0.2% | **5** | **28** |
| BitMine Immersion Technologies, | `BMNR` | 71.3 | 65.4 | -216.3% | 15.1 | 105.7% | 197.6% | -1.1% | **25** | **25** |
| Strategy Inc | `MSTR` | 73.4 | 96.0 | -1100.1% | 5.0 | 457.6% | 3.1% | -8.9% | **25** | **25** |
| Applied Optoelectronics, Inc. | `AAOI` | 5.3 | 4.8 | -6.8% | 13.0 | 383.4% | 135.1% | -32.9% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 105.9 | 87.0 | 6252.0% | 40.5 | -79.8% | 22.8% | — | **0** | **25 WATCH** |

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
