# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-17 00:17 UTC  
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
| 1 | Robinhood Markets, Inc. | HOOD | 1.0% | -13.1% | -6.0% | 86 | +5 | **91** | **CORE** | yes |
| 2 | Taiwan Semiconductor Manufactur | TSM | 5.0% | -2.4% | 1.3% | 88 | -1 | **87** | **CORE** | yes |
| 3 | NVIDIA Corporation | NVDA | 3.4% | -7.2% | -1.9% | 85 | +2 | **87** | **CORE** | yes |
| 4 | Marvell Technology, Inc. | MRVL | 6.7% | 3.4% | 5.1% | 90 | -4 | **86** | **CORE** | yes |
| 5 | QUALCOMM Incorporated | QCOM | 7.7% | -2.3% | 2.7% | 85 | -2 | **83** | **CORE** | yes |
| 6 | Applied Materials, Inc. | AMAT | 5.1% | -6.5% | -0.7% | 80 | +1 | **81** | **CORE** | yes |
| 7 | Advanced Micro Devices, Inc. | AMD | 9.3% | 3.8% | 6.5% | 84 | -5 | **79** | **CORE** | yes |
| 8 | Credo Technology Group Holding  | CRDO | 9.9% | -1.7% | 4.1% | 82 | -3 | **79** | **CORE** | yes |
| 9 | Microsoft Corporation | MSFT | 0.0% | -7.8% | -3.9% | 76 | +3 | **79** | **CORE** | yes |
| 10 | Sandisk Corporation | SNDK | 11.9% | -1.5% | 5.2% | 82 | -4 | **78** | **CORE** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Cerebras Systems Inc. | CBRS | 17.1% | 20.4% | 18.7% | 82 | +15 | **97** | **CORE** | yes |
| 2 | Rocket Lab Corporation | RKLB | -5.7% | -7.4% | -6.5% | 100 | -5 | **95** | **CORE** | yes |
| 3 | Moderna, Inc. | MRNA | 1.0% | -11.8% | -5.4% | 94 | -4 | **90** | **CORE** | yes |
| 4 | IonQ, Inc. | IONQ | 0.7% | -6.8% | -3.1% | 79 | -2 | **77** | **CORE** | yes |
| 5 | AST SpaceMobile, Inc. | ASTS | 0.2% | -14.5% | -7.2% | 80 | -6 | **74** | **WATCH** | yes |
| 6 | USA Rare Earth, Inc. | USAR | -4.9% | -36.9% | -20.9% | 86 | -17 | **69** | **WATCH** | yes |
| 7 | Okta, Inc. | OKTA | 1.5% | 0.5% | 1.0% | 60 | +1 | **61** | **WATCH** | yes |

## Combined model — LONG

Weighted score: **70% fundamental + 30% P/E trend**.

| Rank | Company | OKX | Fundamental LONG | P/E trend LONG | Combined | Signal |
|---:|---|---|---:|---:|---:|---|
| 1 | Marvell Technology, Inc. | `MRVL` | 85 | 100 | **90** | **CORE** |
| 2 | Taiwan Semiconductor Manufactur | `TSM` | 90 | 85 | **88** | **CORE** |
| 3 | Robinhood Markets, Inc. | `HOOD` | 85 | 90 | **86** | **CORE** |
| 4 | QUALCOMM Incorporated | `QCOM` | 100 | 50 | **85** | **CORE** |
| 5 | NVIDIA Corporation | `NVDA` | 83 | 90 | **85** | **CORE** |
| 6 | Advanced Micro Devices, Inc. | `AMD` | 77 | 100 | **84** | **CORE** |
| 7 | Sandisk Corporation | `SNDK` | 82 | 82 | **82** | **CORE** |
| 8 | Credo Technology Group Holding  | `CRDO` | 75 | 100 | **82** | **CORE** |
| 9 | AXT Inc | `AXT` | 75 | 100 | **82** | **CORE** |
| 10 | Broadcom Inc. | `AVGO` | 75 | 100 | **82** | **CORE** |

## Combined model — SHORT

Weighted score: **70% fundamental + 30% P/E trend**.

| Rank | Company | OKX | Fundamental SHORT | P/E trend SHORT | Combined | Signal |
|---:|---|---|---:|---:|---:|---|
| 1 | Rocket Lab Corporation | `RKLB` | 100 | 0 | **100** | **CORE** |
| 2 | Moderna, Inc. | `MRNA` | 94 | 0 | **94** | **WATCH** |
| 3 | USA Rare Earth, Inc. | `USAR` | 86 | 0 | **86** | **CORE** |
| 4 | Cerebras Systems Inc. | `CBRS` | 82 | 0 | **82** | **WATCH** |
| 5 | AST SpaceMobile, Inc. | `ASTS` | 80 | 0 | **80** | **WATCH** |
| 6 | IonQ, Inc. | `IONQ` | 79 | 0 | **79** | **WATCH** |
| 7 | Okta, Inc. | `OKTA` | 80 | 13 | **60** | **WATCH** |

## P/E Compression + Growth — LONG

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | LONG score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Marvell Technology, Inc. | `MRVL` | 49.4 | 18.2 | -63.2% | 99.5% | 80.1% | accelerating | **100** | **CORE** |
| 2 | Advanced Micro Devices, Inc. | `AMD` | 97.1 | 25.8 | -73.5% | 118.2% | 83.6% | accelerating | **100** | **CORE** |
| 3 | Credo Technology Group Holding  | `CRDO` | 28.9 | 9.4 | -67.6% | 56.7% | 57.6% | decelerating | **100** | **CORE** |
| 4 | AXT Inc | `AXT` | 73.5 | 13.8 | -81.2% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 5 | Broadcom Inc. | `AVGO` | 38.7 | 11.8 | -69.7% | 55.3% | 56.5% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 53.8 | 16.4 | -69.5% | 52.4% | 39.5% | decelerating | **100** | **CORE** |
| 7 | Oracle Corporation | `ORCL` | 17.5 | 10.4 | -40.7% | 32.3% | 44.8% | accelerating | **95** | **CORE** |
| 8 | Arm Holdings plc | `ARM` | 196.3 | 55.2 | -71.9% | 36.6% | 37.2% | accelerating | **95** | **CORE** |
| 9 | Bloom Energy Corporation | `BE` | 109.1 | 35.9 | -67.1% | 64.8% | 59.8% | decelerating | **92** | **CORE** |
| 10 | Robinhood Markets, Inc. | `HOOD` | 31.2 | 19.8 | -36.6% | 39.7% | 29.1% | accelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.1 | 37.1 | 1080.5% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Alphabet Inc. | `GOOGL` | 13.9 | 17.3 | 24.3% | -23.8% | 27.8% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 41.0 | 33.5 | -27.6% | 751.5 | 36.5% | -0.6% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **94** | **WATCH** | 35.4 | 35.0 | -80.8% | -54.5 | 11.5% | -0.7% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 103.6 | 77.6 | -984.3% | -21.2 | 739.8% | -15.3% |
| 4 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **82** | **WATCH** | 41.0 | 33.2 | -99.3% | 68.3 | 213.2% | — |
| 5 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 11.6 | 10.9 | 10.0% | 47.8 | 11.1% | 2.8% |
| 6 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 64.6 | 60.7 | -393.3% | -15.2 | 241.4% | -20.5% |
| 7 | IonQ, Inc. | `IONQ-USDT-SWAP` | **79** | **WATCH** | 36.5 | 31.5 | -306.3% | -20.8 | 71.5% | -0.9% |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 3.9 | 4.1 | 20.8% | 12.9 | 15.4% | 5.4% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.3 | 2.1 | 58.0% | 14.2 | 38.1% | 60.3% |
| 3 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **85** | **WATCH** | 11.4 | 10.9 | 45.7% | 19.8 | 29.1% | — |
| 4 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **85** | **WATCH** | 13.6 | 13.4 | 18.0% | 18.2 | 80.1% | 1.1% |
| 5 | NVIDIA Corporation | `NVDA-USDT-SWAP` | **83** | **CORE** | 8.2 | 7.8 | 66.1% | 7.4 | 71.5% | 2.6% |
| 6 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.6 | 3.4 | 72.7% | 2.6 | 22.2% | 10.7% |
| 7 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 9.1 | 9.3 | 47.1% | 17.4 | 20.8% | 0.1% |
| 8 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 5.1 | 5.5 | 16.8% | 23.2 | 21.2% | 1.0% |
| 9 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 16.6 | 16.3 | 17.8% | 25.8 | 83.6% | 1.0% |
| 10 | Applovin Corporation | `APP-USDT-SWAP` | **75** | **CORE** | 19.5 | 18.9 | 77.8% | 21.4 | 26.1% | 2.5% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 7.61 | 22.50 | **195.7%** | 4 | USD |
| 2 | Applied Optoelectronics, Inc. | `AAOI` | 33.25 | 97.00 | **191.7%** | 6 | USD |
| 3 | Sandisk Corporation | `SNDK` | 92.01 | 233.28 | **153.5%** | 24 | USD |
| 4 | SamsungElec | `SAMSUNG` | 174000.00 | 423777.78 | **143.6%** | 36 | KRW |
| 5 | AST SpaceMobile, Inc. | `ASTS` | 23.02 | 55.68 | **141.9%** | 12 | USD |
| 6 | Nebius Group N.V. | `NBIS` | 93.40 | 224.95 | **140.9%** | 22 | USD |
| 7 | AXT Inc | `AXT` | 35.26 | 82.77 | **134.7%** | 7 | USD |
| 8 | SK hynix | `SKHYNIX` | 1176000.00 | 2728306.20 | **132.0%** | 39 | KRW |
| 9 | CoreWeave, Inc. | `CRWV` | 47.16 | 106.34 | **125.5%** | 41 | USD |
| 10 | Circle Internet Group, Inc. | `CRCL` | 40.71 | 88.34 | **117.0%** | 26 | USD |
| 11 | Credo Technology Group Holding  | `CRDO` | 92.63 | 197.01 | **112.7%** | 21 | USD |
| 12 | Coinbase Global, Inc. | `COIN` | 86.57 | 175.28 | **102.5%** | 35 | USD |
| 13 | Super Micro Computer, Inc. | `SMCI` | 23.04 | 43.60 | **89.2%** | 15 | USD |
| 14 | NVIDIA Corporation | `NVDA` | 123.28 | 232.07 | **88.2%** | 58 | USD |
| 15 | Robinhood Markets, Inc. | `HOOD` | 64.60 | 119.29 | **84.7%** | 31 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 220.83 | 166.05 | **-24.8%** | 19 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 3.9 | 4.1 | 20.8% | 12.9 | 26.2% | 15.4% | 5.4% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 41.0 | 33.5 | -27.6% | 751.5 | 77.8% | 36.5% | -0.6% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 35.4 | 35.0 | -80.8% | -54.5 | 39.8% | 11.5% | -0.7% | **0** | **94 WATCH** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.3 | 2.1 | 58.0% | 14.2 | 33.8% | 38.1% | 60.3% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 103.6 | 77.6 | -984.3% | -21.2 | 33.8% | 739.8% | -15.3% | **0** | **86 CORE** |
| Robinhood Markets, Inc. | `HOOD` | 11.4 | 10.9 | 45.7% | 19.8 | 39.7% | 29.1% | — | **85 WATCH** | **0** |
| Marvell Technology, Inc. | `MRVL` | 13.6 | 13.4 | 18.0% | 18.2 | 99.5% | 80.1% | 1.1% | **85 WATCH** | **13** |
| NVIDIA Corporation | `NVDA` | 8.2 | 7.8 | 66.1% | 7.4 | 72.3% | 71.5% | 2.6% | **83 CORE** | **10** |
| Sandisk Corporation | `SNDK` | 3.6 | 3.4 | 72.7% | 2.6 | 24.4% | 22.2% | 10.7% | **82 CORE** | **10** |
| Cerebras Systems Inc. | `CBRS` | 41.0 | 33.2 | -99.3% | 68.3 | 573.6% | 213.2% | — | **0** | **82 WATCH** |
| Okta, Inc. | `OKTA` | 11.6 | 10.9 | 10.0% | 47.8 | 11.8% | 11.1% | 2.8% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 64.6 | 60.7 | -393.3% | -15.2 | 24.2% | 241.4% | -20.5% | **0** | **80 WATCH** |
| IonQ, Inc. | `IONQ` | 36.5 | 31.5 | -306.3% | -20.8 | -40.1% | 71.5% | -0.9% | **0** | **79 WATCH** |
| Advanced Micro Devices, Inc. | `AMD` | 16.6 | 16.3 | 17.8% | 25.8 | 118.2% | 83.6% | 1.0% | **77 WATCH** | **13** |
| Microsoft Corporation | `MSFT` | 9.1 | 9.3 | 47.1% | 17.4 | 20.8% | 20.8% | 0.1% | **77 WATCH** | **3** |
| Corning Incorporated | `GLW` | 5.1 | 5.5 | 16.8% | 23.2 | 34.7% | 21.2% | 1.0% | **77 WATCH** | **13** |
| Applied Materials, Inc. | `AMAT` | 7.0 | 6.6 | 32.9% | 12.2 | 28.3% | 21.0% | 1.0% | **75 WATCH** | **18** |
| Credo Technology Group Holding  | `CRDO` | 9.4 | 8.9 | 30.6% | 9.4 | 56.7% | 57.6% | 1.9% | **75 WATCH** | **18** |
| AXT Inc | `AXT` | 13.6 | 9.9 | 19.6% | 13.8 | 116.3% | 111.5% | 0.8% | **75 WATCH** | **28** |
| Broadcom Inc. | `AVGO` | 16.2 | 16.4 | 51.7% | 11.8 | 55.3% | 56.5% | 1.9% | **75 WATCH** | **18** |
| Applovin Corporation | `APP` | 19.5 | 18.9 | 77.8% | 21.4 | 27.8% | 26.1% | 2.5% | **75 CORE** | **10** |
| Western Digital Corporation | `WDC` | 9.0 | 8.1 | 40.9% | 8.8 | 60.8% | 39.0% | 2.1% | **75 WATCH** | **18** |
| Oracle Corporation | `ORCL` | 4.5 | 6.0 | 35.2% | 10.4 | 32.3% | 44.8% | -13.8% | **70 WATCH** | **10** |
| XIAOMI-W | `XIAOMI` | 1.5 | 1.3 | 3.3% | 17.4 | 38.7% | 15.7% | -5.7% | **70 WATCH** | **10** |
| Micron Technology, Inc. | `MU` | 6.8 | 6.0 | 74.6% | 3.9 | 16.4% | 14.4% | 3.2% | **70 CORE** | **30** |
| Tesla, Inc. | `TSLA` | 13.9 | 13.6 | 3.4% | 167.9 | 25.3% | 14.3% | 0.4% | **30** | **63** |
| Coherent Corp. | `COHR` | 6.5 | 6.6 | 14.1% | 16.4 | 52.4% | 39.5% | -3.3% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 9.9 | 10.0 | 33.0% | 30.9 | 12.4% | 8.1% | 2.2% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 7.8 | 8.4 | 32.2% | 26.4 | 5.5% | -3.2% | 1.1% | **0** | **58** |
| Meta Platforms, Inc. | `META` | 7.2 | 7.3 | 37.8% | 19.1 | 16.3% | 22.0% | 1.0% | **57 WATCH** | **38** |
| IREN LIMITED | `IREN` | 7.5 | 17.1 | -72.9% | 45.5 | 113.0% | 211.3% | — | **0** | **55** |
| Dell Technologies Inc. | `DELL` | 1.1 | 1.3 | 11.3% | 9.2 | 7.6% | 22.1% | 2.6% | **53** | **30** |
| Netflix, Inc. | `NFLX` | 4.9 | 5.0 | 31.3% | 15.9 | 4.8% | 10.6% | 10.4% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.5 | 0.5 | -14.8% | -273.4 | 96.4% | 24.9% | -39.3% | **0** | **50** |
| Palantir Technologies Inc. | `PLTR` | 60.5 | 59.1 | 45.6% | 71.3 | 50.3% | 54.5% | 0.6% | **45** | **48** |
| Bloom Energy Corporation | `BE` | 14.8 | 14.9 | 14.3% | 35.9 | 64.8% | 59.8% | -0.0% | **45** | **35** |
| Adobe Inc. | `ADBE` | 2.9 | 2.9 | 35.4% | 6.5 | 9.9% | 5.0% | — | **45** | **30** |
| SamsungElec | `SAMSUNG` | 1.9 | 1.6 | 46.1% | 2.3 | 59.1% | 38.6% | 10.4% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.3 | 6.5% | 11.3% | -53.9% | **35** | **45** |
| Arm Holdings plc | `ARM` | 33.4 | 32.9 | 17.0% | 55.2 | 36.6% | 37.2% | 0.6% | **43** | **33** |
| Lumentum Holdings Inc. | `LITE` | 15.3 | 15.1 | 23.4% | 15.7 | 60.2% | 58.6% | 0.2% | **10** | **43** |
| Coinbase Global, Inc. | `COIN` | 4.2 | 3.9 | 0.1% | 34.8 | 945.9% | 23.5% | 16.1% | **40** | **5** |
| Nebius Group N.V. | `NBIS` | 12.5 | 16.5 | -18.7% | -32.1 | -3930.8% | 286.0% | -74.5% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 2.7 | 8.6 | -0.5% | -29.4 | 30.1% | 107.7% | -74.0% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 2.6 | 6.1 | -6.3% | 12.8 | 174.5% | 5.9% | -4.8% | **0** | **40** |
| SK hynix | `SKHYNIX` | 3.1 | 2.7 | 74.5% | 2.2 | 47.7% | 57.9% | — | **30** | **5** |
| SK hynix | `SKHY` | 3.1 | 2.7 | 74.5% | 2.2 | 47.7% | 57.9% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 6.9 | 6.7 | 33.3% | 17.3 | -23.8% | 27.8% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.4 | 3.6 | 13.1% | 22.9 | -16.5% | 15.8% | -1.3% | **0** | **30** |
| Intel Corporation | `INTC` | 4.8 | 5.0 | 10.3% | 29.9 | 20.8% | 12.0% | 0.3% | **12** | **28** |
| Strategy Inc | `MSTR` | 47.2 | 76.6 | -1100.1% | 3.1 | 457.6% | 3.1% | -13.9% | **25** | **25** |
| BitMine Immersion Technologies, | `BMNR` | 53.5 | 51.3 | -216.3% | 11.3 | 137.9% | 197.6% | -1.5% | **25** | **10** |
| Applied Optoelectronics, Inc. | `AAOI` | 4.0 | 3.7 | -6.8% | 9.5 | 398.5% | 137.8% | -43.4% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 97.1 | 85.4 | 6252.0% | 37.1 | -79.8% | 22.8% | — | **0** | **25** |
| Circle Internet Group, Inc. | `CRCL` | 3.4 | 2.9 | 11.3% | 28.7 | -1.6% | 21.8% | 2.5% | **20** | **15** |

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
