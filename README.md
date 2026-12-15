# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-15 14:06 UTC  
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
| 1 | Marvell Technology, Inc. | MRVL | 0.0% | 0.5% | 0.2% | 90 | +0 | **90** | **CORE** | yes |
| 2 | Taiwan Semiconductor Manufactur | TSM | -0.0% | -4.3% | -2.1% | 88 | +2 | **90** | **CORE** | yes |
| 3 | Robinhood Markets, Inc. | HOOD | 0.0% | -3.5% | -1.8% | 86 | +1 | **87** | **CORE** | yes |
| 4 | QUALCOMM Incorporated | QCOM | -0.0% | -5.3% | -2.7% | 85 | +2 | **87** | **CORE** | yes |
| 5 | NVIDIA Corporation | NVDA | -0.0% | -4.8% | -2.4% | 85 | +2 | **87** | **CORE** | yes |
| 6 | Advanced Micro Devices, Inc. | AMD | 0.0% | -2.5% | -1.2% | 84 | +1 | **85** | **CORE** | yes |
| 7 | Credo Technology Group Holding  | CRDO | 0.0% | -7.9% | -3.9% | 82 | +3 | **85** | **CORE** | yes |
| 8 | Sandisk Corporation | SNDK | 0.0% | -3.8% | -1.9% | 82 | +2 | **84** | **CORE** | yes |
| 9 | AXT Inc | AXT | 0.0% | -2.8% | -1.4% | 82 | +1 | **83** | **CORE** | yes |
| 10 | Corning Incorporated | GLW | 0.0% | -6.2% | -3.1% | 80 | +2 | **82** | **CORE** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Rocket Lab Corporation | RKLB | 0.0% | -0.4% | -0.2% | 100 | +0 | **100** | **CORE** | yes |
| 2 | Moderna, Inc. | MRNA | -0.0% | -11.5% | -5.7% | 94 | -5 | **89** | **CORE** | yes |
| 3 | USA Rare Earth, Inc. | USAR | 0.0% | -15.1% | -7.6% | 86 | -6 | **80** | **CORE** | yes |
| 4 | AST SpaceMobile, Inc. | ASTS | -0.0% | -13.8% | -6.9% | 80 | -6 | **74** | **WATCH** | yes |
| 5 | Cerebras Systems Inc. | CBRS | 0.0% | 6.1% | 3.0% | 71 | +2 | **73** | **WATCH** | yes |
| 6 | IonQ, Inc. | IONQ | 0.0% | -8.5% | -4.3% | 75 | -3 | **72** | **WATCH** | yes |
| 7 | Okta, Inc. | OKTA | -0.0% | -12.1% | -6.1% | 60 | -5 | **55** | **WATCH** | yes |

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
| 4 | AST SpaceMobile, Inc. | `ASTS` | 80 | 0 | **80** | **WATCH** |
| 5 | IonQ, Inc. | `IONQ` | 75 | 0 | **75** | **WATCH** |
| 6 | Cerebras Systems Inc. | `CBRS` | 71 | 0 | **71** | **WATCH** |
| 7 | Okta, Inc. | `OKTA` | 80 | 13 | **60** | **WATCH** |

## P/E Compression + Growth — LONG

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | LONG score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Marvell Technology, Inc. | `MRVL` | 92.2 | 17.0 | -81.5% | 99.5% | 80.1% | accelerating | **100** | **CORE** |
| 2 | Advanced Micro Devices, Inc. | `AMD` | 87.3 | 23.2 | -73.4% | 118.2% | 83.6% | accelerating | **100** | **CORE** |
| 3 | Credo Technology Group Holding  | `CRDO` | 26.3 | 8.5 | -67.6% | 55.5% | 57.6% | decelerating | **100** | **CORE** |
| 4 | AXT Inc | `AXT` | 66.1 | 12.7 | -80.8% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 5 | Broadcom Inc. | `AVGO` | 37.4 | 11.3 | -69.7% | 55.3% | 56.5% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 52.2 | 16.0 | -69.4% | 52.4% | 39.5% | decelerating | **100** | **CORE** |
| 7 | Arm Holdings plc | `ARM` | 174.6 | 49.1 | -71.9% | 36.6% | 37.2% | accelerating | **97** | **CORE** |
| 8 | Bloom Energy Corporation | `BE` | 107.1 | 33.0 | -69.2% | 64.8% | 59.8% | decelerating | **96** | **CORE** |
| 9 | Oracle Corporation | `ORCL` | 16.8 | 9.0 | -46.3% | 33.2% | 45.1% | accelerating | **95** | **CORE** |
| 10 | NVIDIA Corporation | `NVDA` | 13.3 | 7.4 | -44.0% | 72.3% | 71.5% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.1 | 36.1 | 1051.2% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Circle Internet Group, Inc. | `CRCL` | 26.1 | 35.1 | 34.6% | -1.4% | 21.8% | accelerating | **60** | **WATCH** |
| 3 | Alphabet Inc. | `GOOGL` | 13.9 | 17.3 | 24.3% | -23.8% | 27.8% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 43.4 | 35.7 | -27.6% | 795.2 | 36.5% | -0.6% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **94** | **WATCH** | 36.4 | 36.0 | -80.8% | -54.2 | 11.7% | -0.6% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 125.6 | 99.7 | -984.3% | -8.7 | 739.8% | -12.6% |
| 4 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 10.9 | 10.2 | 10.0% | 44.1 | 11.1% | 3.0% |
| 5 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 65.7 | 61.6 | -393.3% | -15.4 | 241.4% | -20.2% |
| 6 | IonQ, Inc. | `IONQ-USDT-SWAP` | **75** | **WATCH** | 34.6 | 30.0 | -306.3% | -20.0 | 71.5% | -0.9% |
| 7 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **71** | **WATCH** | 32.8 | 25.0 | -99.3% | 54.6 | 213.2% | — |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 3.7 | 3.9 | 20.8% | 12.2 | 15.4% | 5.7% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.3 | 2.1 | 58.0% | 13.8 | 38.1% | 62.2% |
| 3 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **85** | **WATCH** | 11.9 | 11.4 | 45.7% | 19.7 | 29.1% | — |
| 4 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **85** | **WATCH** | 12.6 | 12.4 | 18.0% | 17.0 | 80.1% | 1.2% |
| 5 | NVIDIA Corporation | `NVDA-USDT-SWAP` | **83** | **CORE** | 8.2 | 8.1 | 66.1% | 7.4 | 71.5% | 2.6% |
| 6 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.4 | 3.2 | 72.7% | 2.4 | 22.2% | 11.5% |
| 7 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 9.2 | 9.4 | 47.1% | 17.7 | 20.8% | 0.1% |
| 8 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 4.9 | 5.3 | 16.8% | 22.0 | 21.2% | 1.0% |
| 9 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 14.9 | 14.6 | 17.8% | 23.2 | 83.6% | 1.1% |
| 10 | Applovin Corporation | `APP-USDT-SWAP` | **75** | **CORE** | 18.8 | 18.9 | 77.8% | 20.6 | 26.0% | 2.6% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Applied Optoelectronics, Inc. | `AAOI` | 32.97 | 98.33 | **198.3%** | 6 | USD |
| 2 | CoreWeave, Inc. | `CRWV` | 39.55 | 108.10 | **173.3%** | 41 | USD |
| 3 | Sandisk Corporation | `SNDK` | 86.20 | 233.28 | **170.6%** | 24 | USD |
| 4 | Nebius Group N.V. | `NBIS` | 84.40 | 224.95 | **166.5%** | 22 | USD |
| 5 | AXT Inc | `AXT` | 32.41 | 82.77 | **155.4%** | 7 | USD |
| 6 | SamsungElec | `SAMSUNG` | 171700.00 | 423777.78 | **146.8%** | 36 | KRW |
| 7 | Credo Technology Group Holding  | `CRDO` | 83.70 | 201.11 | **140.3%** | 20 | USD |
| 8 | AST SpaceMobile, Inc. | `ASTS` | 23.43 | 55.68 | **137.7%** | 12 | USD |
| 9 | SK hynix | `SKHYNIX` | 1155000.00 | 2728306.20 | **136.2%** | 39 | KRW |
| 10 | Oracle Corporation | `ORCL` | 98.60 | 212.43 | **115.5%** | 40 | USD |
| 11 | Super Micro Computer, Inc. | `SMCI` | 21.20 | 43.60 | **105.7%** | 15 | USD |
| 12 | Circle Internet Group, Inc. | `CRCL` | 43.35 | 89.07 | **105.5%** | 26 | USD |
| 13 | Cerebras Systems Inc. | `CBRS` | 102.03 | 200.92 | **96.9%** | 13 | USD |
| 14 | SOFTBANK GROUP CORP | `SOFTBANK` | 3512.00 | 6690.74 | **90.5%** | 17 | JPY |
| 15 | Micron Technology, Inc. | `MU` | 739.65 | 1394.58 | **88.5%** | 45 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 227.18 | 166.37 | **-26.8%** | 19 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 3.7 | 3.9 | 20.8% | 12.2 | 26.2% | 15.4% | 5.7% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 43.4 | 35.7 | -27.6% | 795.2 | 77.8% | 36.5% | -0.6% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 36.4 | 36.0 | -80.8% | -54.2 | 40.2% | 11.7% | -0.6% | **0** | **94 WATCH** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.3 | 2.1 | 58.0% | 13.8 | 33.8% | 38.1% | 62.2% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 125.6 | 99.7 | -984.3% | -8.7 | 33.8% | 739.8% | -12.6% | **0** | **86 CORE** |
| Marvell Technology, Inc. | `MRVL` | 12.6 | 12.4 | 18.0% | 17.0 | 99.5% | 80.1% | 1.2% | **85 WATCH** | **13** |
| Robinhood Markets, Inc. | `HOOD` | 11.9 | 11.4 | 45.7% | 19.7 | 39.7% | 29.1% | — | **85 WATCH** | **0** |
| NVIDIA Corporation | `NVDA` | 8.2 | 8.1 | 66.1% | 7.4 | 72.3% | 71.5% | 2.6% | **83 CORE** | **10** |
| Sandisk Corporation | `SNDK` | 3.4 | 3.2 | 72.7% | 2.4 | 24.4% | 22.2% | 11.5% | **82 CORE** | **10** |
| Okta, Inc. | `OKTA` | 10.9 | 10.2 | 10.0% | 44.1 | 11.8% | 11.1% | 3.0% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 65.7 | 61.6 | -393.3% | -15.4 | 24.2% | 241.4% | -20.2% | **0** | **80 WATCH** |
| Advanced Micro Devices, Inc. | `AMD` | 14.9 | 14.6 | 17.8% | 23.2 | 118.2% | 83.6% | 1.1% | **77 WATCH** | **13** |
| Corning Incorporated | `GLW` | 4.9 | 5.3 | 16.8% | 22.0 | 34.7% | 21.2% | 1.0% | **77 WATCH** | **13** |
| Microsoft Corporation | `MSFT` | 9.2 | 9.4 | 47.1% | 17.7 | 20.8% | 20.8% | 0.1% | **77 WATCH** | **3** |
| Credo Technology Group Holding  | `CRDO` | 8.5 | 8.0 | 30.6% | 8.5 | 55.5% | 57.6% | 2.2% | **75 WATCH** | **18** |
| AXT Inc | `AXT` | 12.5 | 10.2 | 19.6% | 12.7 | 116.3% | 111.5% | 0.9% | **75 WATCH** | **28** |
| Applied Materials, Inc. | `AMAT` | 6.8 | 6.7 | 32.9% | 11.9 | 28.3% | 21.0% | 1.0% | **75 WATCH** | **18** |
| Broadcom Inc. | `AVGO` | 15.6 | 15.9 | 51.7% | 11.3 | 55.3% | 56.5% | 1.9% | **75 WATCH** | **18** |
| Western Digital Corporation | `WDC` | 8.2 | 8.1 | 40.9% | 7.9 | 60.8% | 39.0% | 2.3% | **75 WATCH** | **18** |
| Applovin Corporation | `APP` | 18.8 | 18.9 | 77.8% | 20.6 | 27.6% | 26.0% | 2.6% | **75 CORE** | **10** |
| IonQ, Inc. | `IONQ` | 34.6 | 30.0 | -306.3% | -20.0 | -41.0% | 71.5% | -0.9% | **0** | **75 WATCH** |
| Cerebras Systems Inc. | `CBRS` | 32.8 | 25.0 | -99.3% | 54.6 | 573.6% | 213.2% | — | **0** | **71 WATCH** |
| Oracle Corporation | `ORCL` | 4.0 | 5.7 | 35.2% | 9.0 | 33.2% | 45.1% | -15.7% | **70 WATCH** | **10** |
| Micron Technology, Inc. | `MU` | 6.3 | 6.0 | 74.6% | 3.6 | 16.4% | 14.3% | 3.5% | **70 CORE** | **30** |
| XIAOMI-W | `XIAOMI` | 1.5 | 1.3 | 3.3% | 17.6 | 38.7% | 15.7% | -5.6% | **70 WATCH** | **10** |
| Tesla, Inc. | `TSLA` | 13.8 | 13.6 | 3.4% | 167.5 | 25.3% | 14.3% | 0.4% | **30** | **63** |
| Coherent Corp. | `COHR` | 6.3 | 6.6 | 14.1% | 16.0 | 52.4% | 39.5% | -3.4% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 10.1 | 10.2 | 33.0% | 31.5 | 12.4% | 8.1% | 2.2% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 7.9 | 8.4 | 32.2% | 26.4 | 5.5% | -3.2% | 1.1% | **0** | **58** |
| Meta Platforms, Inc. | `META` | 7.0 | 7.1 | 37.8% | 18.5 | 16.3% | 22.0% | 1.0% | **57 WATCH** | **38** |
| Arm Holdings plc | `ARM` | 29.7 | 29.2 | 17.0% | 49.1 | 36.6% | 37.2% | 0.7% | **55 WATCH** | **33** |
| IREN LIMITED | `IREN` | 7.0 | 16.7 | -72.9% | 42.7 | 113.0% | 211.3% | — | **0** | **55** |
| Dell Technologies Inc. | `DELL` | 1.0 | 1.2 | 11.3% | 8.6 | 7.6% | 22.1% | 2.8% | **53** | **30** |
| Netflix, Inc. | `NFLX` | 4.9 | 5.1 | 31.3% | 15.8 | 4.8% | 10.6% | 10.4% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.4 | 0.4 | -14.8% | -220.1 | 96.4% | 24.9% | -48.8% | **0** | **50** |
| Palantir Technologies Inc. | `PLTR` | 58.1 | 56.7 | 45.6% | 69.1 | 50.3% | 54.5% | 0.6% | **45** | **48** |
| Bloom Energy Corporation | `BE` | 13.6 | 13.7 | 14.3% | 33.0 | 64.8% | 59.8% | -0.0% | **45** | **35** |
| Adobe Inc. | `ADBE` | 3.0 | 3.0 | 35.4% | 6.7 | 9.9% | 5.0% | — | **45** | **30** |
| SamsungElec | `SAMSUNG` | 1.9 | 1.6 | 46.1% | 2.3 | 59.1% | 38.6% | 10.6% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.1 | 6.5% | 11.3% | -58.6% | **35** | **45** |
| Coinbase Global, Inc. | `COIN` | 4.6 | 4.3 | 0.1% | 38.0 | 972.3% | 23.5% | 14.7% | **40** | **5** |
| Nebius Group N.V. | `NBIS` | 11.3 | 15.2 | -18.7% | -29.0 | -3930.8% | 286.0% | -82.5% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 2.3 | 8.5 | -0.5% | -24.6 | 30.1% | 107.7% | -88.2% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 2.4 | 5.9 | -6.3% | 11.9 | 174.5% | 5.9% | -5.1% | **0** | **40** |
| SK hynix | `SKHYNIX` | 3.0 | 2.8 | 74.5% | 2.2 | 47.7% | 57.9% | — | **30** | **5** |
| Lumentum Holdings Inc. | `LITE` | 13.9 | 13.8 | 23.4% | 14.3 | 60.2% | 58.6% | 0.3% | **30** | **23** |
| SK hynix | `SKHY` | 3.0 | 2.8 | 74.5% | 2.2 | 47.7% | 57.9% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.0 | 6.8 | 33.3% | 17.3 | -23.8% | 27.8% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.4 | 3.7 | 13.1% | 23.2 | -16.5% | 15.8% | -1.3% | **0** | **30** |
| Intel Corporation | `INTC` | 4.6 | 4.8 | 10.3% | 29.0 | 20.8% | 12.0% | 0.3% | **12** | **28** |
| BitMine Immersion Technologies, | `BMNR` | 56.8 | 54.6 | -216.3% | 12.0 | 137.9% | 197.6% | -1.4% | **25** | **10** |
| Strategy Inc | `MSTR` | 52.0 | 78.5 | -1100.1% | 3.4 | 457.6% | 3.1% | -12.6% | **25** | **25** |
| Applied Optoelectronics, Inc. | `AAOI` | 4.0 | 3.7 | -6.8% | 9.8 | 398.5% | 137.8% | -43.7% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 94.5 | 82.8 | 6252.0% | 36.1 | -79.8% | 22.8% | — | **0** | **25** |
| Circle Internet Group, Inc. | `CRCL` | 3.7 | 3.1 | 11.3% | 35.1 | -1.4% | 21.8% | 2.4% | **5** | **23** |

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
