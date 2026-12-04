# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-04 19:46 UTC  
**Availability scope:** user-confirmed OKX EEA Stock Futures / X-Perp  
**OKX stock/ETF markets in configured universe:** 72  
**Public companies analysed:** 55  
**SHORT CORE:** 4  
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
| 1 | NVIDIA Corporation | NVDA | -7.4% | -7.3% | -7.4% | 85 | +6 | **91** | **CORE** | yes |
| 2 | Taiwan Semiconductor Manufactur | TSM | -4.2% | 2.0% | -1.1% | 88 | +1 | **89** | **CORE** | yes |
| 3 | QUALCOMM Incorporated | QCOM | -1.8% | -7.4% | -4.6% | 85 | +4 | **89** | **CORE** | yes |
| 4 | Credo Technology Group Holding  | CRDO | -7.8% | -9.4% | -8.6% | 82 | +7 | **89** | **CORE** | yes |
| 5 | Marvell Technology, Inc. | MRVL | -4.2% | 10.1% | 2.9% | 90 | -2 | **88** | **CORE** | yes |
| 6 | Oracle Corporation | ORCL | -8.7% | -8.2% | -8.5% | 78 | +7 | **85** | **CORE** | yes |
| 7 | Advanced Micro Devices, Inc. | AMD | -7.2% | 7.2% | 0.0% | 84 | +0 | **84** | **CORE** | yes |
| 8 | AXT Inc | AXT | -9.3% | 3.1% | -3.1% | 82 | +2 | **84** | **CORE** | yes |
| 9 | Broadcom Inc. | AVGO | -7.5% | 1.9% | -2.8% | 82 | +2 | **84** | **CORE** | yes |
| 10 | Applovin Corporation | APP | -3.5% | -3.1% | -3.3% | 79 | +3 | **82** | **CORE** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Rocket Lab Corporation | RKLB | -4.7% | 12.7% | 4.0% | 100 | +3 | **100** | **CORE** | yes |
| 2 | Moderna, Inc. | MRNA | 4.7% | 12.7% | 8.7% | 97 | +7 | **100** | **CORE** | yes |
| 3 | IonQ, Inc. | IONQ | -2.3% | 35.6% | 16.7% | 82 | +13 | **95** | **CORE** | yes |
| 4 | USA Rare Earth, Inc. | USAR | -5.1% | 13.2% | 4.0% | 86 | +3 | **89** | **CORE** | yes |
| 5 | AST SpaceMobile, Inc. | ASTS | -6.6% | 5.7% | -0.5% | 80 | +0 | **80** | **CORE** | yes |
| 6 | Cerebras Systems Inc. | CBRS | -15.4% | 14.9% | -0.3% | 79 | +0 | **79** | **CORE** | yes |
| 7 | Okta, Inc. | OKTA | -2.4% | 9.2% | 3.4% | 61 | +3 | **64** | **WATCH** | yes |
| 8 | IREN LIMITED | IREN | -9.4% | 8.5% | -0.5% | 55 | +0 | **55** | **WATCH** | yes |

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
| 10 | Robinhood Markets, Inc. | `HOOD` | 77 | 86 | **80** | **CORE** |

## Combined model — SHORT

Weighted score: **70% fundamental + 30% P/E trend**.

| Rank | Company | OKX | Fundamental SHORT | P/E trend SHORT | Combined | Signal |
|---:|---|---|---:|---:|---:|---|
| 1 | Rocket Lab Corporation | `RKLB` | 100 | 0 | **100** | **CORE** |
| 2 | Moderna, Inc. | `MRNA` | 97 | 0 | **97** | **CORE** |
| 3 | USA Rare Earth, Inc. | `USAR` | 86 | 0 | **86** | **CORE** |
| 4 | IonQ, Inc. | `IONQ` | 82 | 0 | **82** | **WATCH** |
| 5 | AST SpaceMobile, Inc. | `ASTS` | 80 | 0 | **80** | **WATCH** |
| 6 | Cerebras Systems Inc. | `CBRS` | 79 | 0 | **79** | **WATCH** |
| 7 | Okta, Inc. | `OKTA` | 80 | 18 | **61** | **WATCH** |

## P/E Compression + Growth — LONG

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | LONG score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Credo Technology Group Holding  | `CRDO` | 32.9 | 10.5 | -68.0% | 56.7% | 58.1% | decelerating | **100** | **CORE** |
| 2 | Marvell Technology, Inc. | `MRVL` | 96.7 | 17.9 | -81.5% | 99.7% | 80.3% | accelerating | **100** | **CORE** |
| 3 | Advanced Micro Devices, Inc. | `AMD` | 97.3 | 25.8 | -73.5% | 117.7% | 83.3% | accelerating | **100** | **CORE** |
| 4 | AXT Inc | `AXT` | 76.6 | 14.7 | -80.8% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 5 | Broadcom Inc. | `AVGO` | 38.6 | 16.5 | -57.3% | 65.4% | 64.5% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 51.9 | 15.9 | -69.3% | 51.8% | 38.8% | decelerating | **100** | **CORE** |
| 7 | Oracle Corporation | `ORCL` | 15.4 | 8.9 | -42.3% | 35.7% | 45.7% | accelerating | **95** | **CORE** |
| 8 | Arm Holdings plc | `ARM` | 187.7 | 52.8 | -71.9% | 36.5% | 37.3% | accelerating | **95** | **CORE** |
| 9 | Bloom Energy Corporation | `BE` | 131.7 | 40.6 | -69.2% | 64.8% | 59.8% | decelerating | **92** | **CORE** |
| 10 | NVIDIA Corporation | `NVDA` | 15.0 | 8.4 | -43.9% | 72.0% | 71.1% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.1 | 35.9 | 1051.2% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Alphabet Inc. | `GOOGL` | 14.9 | 18.7 | 25.2% | -23.8% | 27.4% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 43.7 | 38.0 | -27.6% | 800.9 | 36.5% | -0.6% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **97** | **CORE** | 41.3 | 39.0 | -80.8% | -61.5 | 11.7% | -0.6% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 176.2 | 159.8 | -984.3% | -36.1 | 812.5% | -9.0% |
| 4 | IonQ, Inc. | `IONQ-USDT-SWAP` | **82** | **WATCH** | 41.2 | 37.1 | -306.3% | -23.8 | 71.2% | -0.8% |
| 5 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 12.5 | 12.1 | 10.0% | 51.8 | 11.1% | 2.6% |
| 6 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 79.6 | 76.3 | -393.3% | -20.8 | 241.4% | -16.6% |
| 7 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **79** | **WATCH** | 34.8 | 33.3 | -99.3% | 58.3 | 214.4% | — |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 4.1 | 4.4 | 20.8% | 13.6 | 15.4% | 5.1% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.4 | 2.6 | 58.0% | 15.4 | 38.1% | 55.8% |
| 3 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **85** | **WATCH** | 13.2 | 13.6 | 18.0% | 17.9 | 80.3% | 1.1% |
| 4 | Applovin Corporation | `APP-USDT-SWAP` | **83** | **CORE** | 16.8 | 17.5 | 77.8% | 18.5 | 25.7% | 2.9% |
| 5 | NVIDIA Corporation | `NVDA-USDT-SWAP` | **83** | **CORE** | 9.3 | 9.9 | 66.1% | 8.4 | 71.1% | 2.9% |
| 6 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 4.1 | 3.8 | 72.7% | 3.0 | 22.7% | 9.4% |
| 7 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 9.7 | 10.2 | 47.1% | 18.6 | 20.8% | 0.1% |
| 8 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 5.5 | 6.2 | 16.8% | 25.0 | 21.2% | 0.9% |
| 9 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **77** | **WATCH** | 12.4 | 12.5 | 45.7% | 20.5 | 29.4% | — |
| 10 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 16.6 | 17.6 | 17.8% | 25.8 | 83.3% | 1.0% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Applied Optoelectronics, Inc. | `AAOI` | 39.88 | 109.00 | **173.3%** | 5 | USD |
| 2 | Oracle Corporation | `ORCL` | 98.32 | 236.18 | **140.2%** | 40 | USD |
| 3 | SamsungElec | `SAMSUNG` | 188800.00 | 444472.22 | **135.4%** | 36 | KRW |
| 4 | CoreWeave, Inc. | `CRWV` | 48.55 | 111.22 | **129.1%** | 40 | USD |
| 5 | SK hynix | `SKHYNIX` | 1253000.00 | 2852024.20 | **127.6%** | 39 | KRW |
| 6 | Sandisk Corporation | `SNDK` | 105.16 | 236.00 | **124.4%** | 24 | USD |
| 7 | AXT Inc | `AXT` | 37.51 | 82.77 | **120.7%** | 7 | USD |
| 8 | Nebius Group N.V. | `NBIS` | 104.32 | 226.62 | **117.2%** | 21 | USD |
| 9 | SOFTBANK GROUP CORP | `SOFTBANK` | 3169.00 | 6667.36 | **110.4%** | 18 | JPY |
| 10 | Circle Internet Group, Inc. | `CRCL` | 44.93 | 93.63 | **108.4%** | 25 | USD |
| 11 | Credo Technology Group Holding  | `CRDO` | 104.66 | 213.10 | **103.6%** | 19 | USD |
| 12 | Micron Technology, Inc. | `MU` | 739.06 | 1499.69 | **102.9%** | 45 | USD |
| 13 | Coinbase Global, Inc. | `COIN` | 92.54 | 187.74 | **102.9%** | 36 | USD |
| 14 | AST SpaceMobile, Inc. | `ASTS` | 28.37 | 55.68 | **96.3%** | 12 | USD |
| 15 | Cerebras Systems Inc. | `CBRS` | 108.26 | 210.18 | **94.1%** | 11 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 257.63 | 166.37 | **-35.4%** | 19 | USD |
| 2 | Okta, Inc. | `OKTA` | 226.60 | 224.83 | **-0.8%** | 42 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 4.1 | 4.4 | 20.8% | 13.6 | 26.6% | 15.4% | 5.1% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 43.7 | 38.0 | -27.6% | 800.9 | 77.8% | 36.5% | -0.6% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 41.3 | 39.0 | -80.8% | -61.5 | 40.2% | 11.7% | -0.6% | **0** | **97 CORE** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.4 | 2.6 | 58.0% | 15.4 | 33.8% | 38.1% | 55.8% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 176.2 | 159.8 | -984.3% | -36.1 | 77.7% | 812.5% | -9.0% | **0** | **86 CORE** |
| Marvell Technology, Inc. | `MRVL` | 13.2 | 13.6 | 18.0% | 17.9 | 99.7% | 80.3% | 1.1% | **85 WATCH** | **13** |
| NVIDIA Corporation | `NVDA` | 9.3 | 9.9 | 66.1% | 8.4 | 72.0% | 71.1% | 2.9% | **83 CORE** | **10** |
| Applovin Corporation | `APP` | 16.8 | 17.5 | 77.8% | 18.5 | 27.4% | 25.7% | 2.9% | **83 CORE** | **10** |
| Sandisk Corporation | `SNDK` | 4.1 | 3.8 | 72.7% | 3.0 | 24.9% | 22.7% | 9.4% | **82 CORE** | **10** |
| IonQ, Inc. | `IONQ` | 41.2 | 37.1 | -306.3% | -23.8 | -41.0% | 71.2% | -0.8% | **0** | **82 WATCH** |
| Okta, Inc. | `OKTA` | 12.5 | 12.1 | 10.0% | 51.8 | 11.8% | 11.1% | 2.6% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 79.6 | 76.3 | -393.3% | -20.8 | 24.2% | 241.4% | -16.6% | **0** | **80 WATCH** |
| Cerebras Systems Inc. | `CBRS` | 34.8 | 33.3 | -99.3% | 58.3 | 543.0% | 214.4% | — | **0** | **79 WATCH** |
| Advanced Micro Devices, Inc. | `AMD` | 16.6 | 17.6 | 17.8% | 25.8 | 117.7% | 83.3% | 1.0% | **77 WATCH** | **13** |
| Microsoft Corporation | `MSFT` | 9.7 | 10.2 | 47.1% | 18.6 | 20.8% | 20.8% | 0.1% | **77 WATCH** | **3** |
| Robinhood Markets, Inc. | `HOOD` | 12.4 | 12.5 | 45.7% | 20.5 | 39.9% | 29.4% | — | **77 WATCH** | **0** |
| Corning Incorporated | `GLW` | 5.5 | 6.2 | 16.8% | 25.0 | 34.8% | 21.2% | 0.9% | **77 WATCH** | **13** |
| Credo Technology Group Holding  | `CRDO` | 10.6 | 11.1 | 30.6% | 10.5 | 56.7% | 58.1% | 1.7% | **75 WATCH** | **18** |
| AXT Inc | `AXT` | 14.4 | 13.5 | 19.6% | 14.7 | 116.3% | 111.5% | 0.8% | **75 WATCH** | **28** |
| Broadcom Inc. | `AVGO` | 17.1 | 18.8 | 48.8% | 16.5 | 65.4% | 64.5% | 2.0% | **75 WATCH** | **18** |
| Applied Materials, Inc. | `AMAT` | 7.5 | 7.8 | 32.9% | 13.2 | 28.4% | 21.1% | 1.0% | **75 WATCH** | **18** |
| Western Digital Corporation | `WDC` | 8.3 | 8.5 | 40.9% | 8.1 | 60.8% | 39.1% | 2.3% | **75 WATCH** | **18** |
| Oracle Corporation | `ORCL` | 4.3 | 6.5 | 34.3% | 8.9 | 35.7% | 45.7% | -15.0% | **70 WATCH** | **10** |
| XIAOMI-W | `XIAOMI` | 1.4 | 1.3 | 3.3% | 16.9 | 39.0% | 15.8% | -5.8% | **70 WATCH** | **10** |
| Micron Technology, Inc. | `MU` | 6.3 | 6.2 | 74.6% | 3.6 | 16.8% | 14.7% | 3.5% | **70 CORE** | **30** |
| Adobe Inc. | `ADBE` | 3.3 | 3.3 | 36.3% | 8.0 | 12.4% | 9.1% | 11.0% | **65 WATCH** | **30** |
| Tesla, Inc. | `TSLA` | 15.7 | 15.9 | 3.4% | 190.9 | 25.2% | 14.1% | 0.3% | **30** | **63** |
| Coherent Corp. | `COHR` | 6.2 | 7.1 | 14.1% | 15.9 | 51.8% | 38.8% | -3.4% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 10.5 | 10.6 | 33.0% | 32.7 | 12.4% | 8.1% | 2.1% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 8.0 | 8.5 | 32.2% | 26.9 | 5.5% | -3.0% | 1.1% | **0** | **58** |
| Meta Platforms, Inc. | `META` | 6.6 | 6.8 | 37.8% | 17.7 | 16.5% | 21.9% | 1.0% | **57 WATCH** | **38** |
| Arm Holdings plc | `ARM` | 32.0 | 34.6 | 17.0% | 52.8 | 36.5% | 37.3% | 0.7% | **55 WATCH** | **33** |
| Bloom Energy Corporation | `BE` | 16.8 | 17.6 | 14.3% | 40.6 | 64.8% | 59.8% | -0.0% | **40** | **55** |
| IREN LIMITED | `IREN` | 9.0 | 19.6 | -72.9% | 54.7 | 115.5% | 207.7% | — | **0** | **55** |
| Netflix, Inc. | `NFLX` | 4.8 | 5.1 | 31.3% | 15.6 | 5.4% | 10.7% | 10.6% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.4 | 0.4 | -14.8% | -9.9 | 96.4% | 24.6% | -46.7% | **0** | **50** |
| Palantir Technologies Inc. | `PLTR` | 59.2 | 58.7 | 45.6% | 70.4 | 50.3% | 54.5% | 0.6% | **45** | **48** |
| SamsungElec | `SAMSUNG` | 2.1 | 1.8 | 46.1% | 2.5 | 61.4% | 40.6% | 9.6% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.6 | 6.5% | 11.3% | -50.3% | **35** | **45** |
| Dell Technologies Inc. | `DELL` | 1.3 | 1.5 | 11.2% | 11.8 | 7.6% | 21.8% | -0.2% | **18** | **45** |
| Circle Internet Group, Inc. | `CRCL` | 3.8 | 3.3 | 11.3% | 31.8 | 1.3% | 22.8% | 2.3% | **20** | **43** |
| Coinbase Global, Inc. | `COIN` | 4.5 | 4.4 | 0.1% | 36.6 | 1094.3% | 25.0% | 15.0% | **40** | **5** |
| Nebius Group N.V. | `NBIS` | 14.0 | 19.3 | -18.7% | -34.3 | -3930.8% | 290.1% | -66.7% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 2.7 | 9.3 | -0.5% | -26.9 | 25.0% | 107.6% | -72.8% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 2.2 | 5.7 | -6.3% | 10.7 | 175.4% | 5.8% | -5.7% | **0** | **40** |
| SK hynix | `SKHYNIX` | 3.3 | 3.0 | 74.5% | 2.3 | 49.9% | 60.2% | — | **30** | **5** |
| Lumentum Holdings Inc. | `LITE` | 14.3 | 14.7 | 23.4% | 14.7 | 60.1% | 58.4% | 0.3% | **30** | **23** |
| SK hynix | `SKHY` | 3.3 | 3.0 | 74.5% | 2.3 | 49.9% | 60.2% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.5 | 7.4 | 33.3% | 18.7 | -23.8% | 27.4% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.5 | 3.7 | 13.1% | 23.3 | -16.6% | 15.8% | -1.3% | **0** | **30** |
| Intel Corporation | `INTC` | 5.3 | 5.8 | 10.3% | 33.6 | 20.4% | 11.9% | 0.3% | **5** | **28** |
| Strategy Inc | `MSTR` | 55.5 | 88.7 | -1100.1% | 3.7 | 457.6% | 3.1% | -11.8% | **25** | **25** |
| BitMine Immersion Technologies, | `BMNR` | 62.4 | 63.9 | -216.3% | 13.2 | 137.9% | 197.6% | -1.3% | **25** | **10** |
| Applied Optoelectronics, Inc. | `AAOI` | 4.8 | 5.0 | -6.8% | 11.9 | 383.4% | 135.1% | -36.2% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 93.8 | 84.1 | 6252.0% | 35.9 | -79.8% | 22.8% | — | **0** | **25** |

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
