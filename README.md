# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-08 15:39 UTC  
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
| 1 | Credo Technology Group Holding  | CRDO | -5.8% | -23.5% | -14.7% | 82 | +12 | **94** | **CORE** | yes |
| 2 | Marvell Technology, Inc. | MRVL | -0.8% | -5.3% | -3.1% | 90 | +2 | **92** | **CORE** | yes |
| 3 | Taiwan Semiconductor Manufactur | TSM | 0.1% | -9.8% | -4.9% | 88 | +4 | **92** | **CORE** | yes |
| 4 | NVIDIA Corporation | NVDA | -0.1% | -16.5% | -8.3% | 85 | +7 | **92** | **CORE** | yes |
| 5 | Robinhood Markets, Inc. | HOOD | -1.2% | -7.6% | -4.4% | 86 | +4 | **90** | **CORE** | yes |
| 6 | AXT Inc | AXT | -1.7% | -17.2% | -9.4% | 82 | +8 | **90** | **CORE** | yes |
| 7 | Advanced Micro Devices, Inc. | AMD | -2.5% | -9.9% | -6.2% | 84 | +5 | **89** | **CORE** | yes |
| 8 | QUALCOMM Incorporated | QCOM | 0.0% | -8.6% | -4.3% | 85 | +3 | **88** | **CORE** | yes |
| 9 | Sandisk Corporation | SNDK | -4.6% | -7.7% | -6.1% | 82 | +5 | **87** | **CORE** | yes |
| 10 | Broadcom Inc. | AVGO | -0.5% | -9.7% | -5.1% | 82 | +4 | **86** | **CORE** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Rocket Lab Corporation | RKLB | 0.4% | -6.0% | -2.8% | 100 | -2 | **98** | **CORE** | yes |
| 2 | Moderna, Inc. | MRNA | -3.5% | 4.5% | 0.5% | 97 | +0 | **97** | **CORE** | yes |
| 3 | IonQ, Inc. | IONQ | -1.5% | 10.2% | 4.3% | 79 | +3 | **82** | **CORE** | yes |
| 4 | USA Rare Earth, Inc. | USAR | -6.0% | -13.6% | -9.8% | 86 | -8 | **78** | **CORE** | yes |
| 5 | AST SpaceMobile, Inc. | ASTS | -2.6% | -11.4% | -7.0% | 80 | -6 | **74** | **WATCH** | yes |
| 6 | Okta, Inc. | OKTA | 9.7% | 11.0% | 10.3% | 61 | +8 | **69** | **WATCH** | yes |
| 7 | Cerebras Systems Inc. | CBRS | -1.3% | -16.9% | -9.1% | 71 | -7 | **64** | **WATCH** | yes |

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
| 2 | Moderna, Inc. | `MRNA` | 97 | 0 | **97** | **CORE** |
| 3 | USA Rare Earth, Inc. | `USAR` | 86 | 0 | **86** | **CORE** |
| 4 | AST SpaceMobile, Inc. | `ASTS` | 80 | 0 | **80** | **WATCH** |
| 5 | IonQ, Inc. | `IONQ` | 79 | 0 | **79** | **WATCH** |
| 6 | Cerebras Systems Inc. | `CBRS` | 71 | 0 | **71** | **WATCH** |
| 7 | Okta, Inc. | `OKTA` | 80 | 18 | **61** | **WATCH** |

## P/E Compression + Growth — LONG

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | LONG score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Credo Technology Group Holding  | `CRDO` | 28.1 | 9.0 | -67.9% | 56.7% | 58.1% | decelerating | **100** | **CORE** |
| 2 | Marvell Technology, Inc. | `MRVL` | 45.2 | 16.6 | -63.2% | 99.7% | 80.0% | accelerating | **100** | **CORE** |
| 3 | AXT Inc | `AXT` | 67.7 | 13.0 | -80.8% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 4 | Advanced Micro Devices, Inc. | `AMD` | 89.3 | 23.7 | -73.4% | 117.7% | 83.3% | accelerating | **100** | **CORE** |
| 5 | Broadcom Inc. | `AVGO` | 39.4 | 16.0 | -59.5% | 65.5% | 64.6% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 47.9 | 14.7 | -69.3% | 51.8% | 38.8% | decelerating | **100** | **CORE** |
| 7 | Arm Holdings plc | `ARM` | 163.5 | 48.6 | -70.3% | 36.7% | 37.3% | accelerating | **97** | **CORE** |
| 8 | Bloom Energy Corporation | `BE` | 105.0 | 34.5 | -67.1% | 64.8% | 59.8% | decelerating | **96** | **CORE** |
| 9 | Oracle Corporation | `ORCL` | 14.9 | 8.6 | -42.3% | 35.7% | 45.7% | accelerating | **95** | **CORE** |
| 10 | NVIDIA Corporation | `NVDA` | 14.0 | 7.9 | -43.9% | 72.1% | 71.5% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.0 | 34.4 | 1051.2% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Alphabet Inc. | `GOOGL` | 14.8 | 18.5 | 25.1% | -23.8% | 27.4% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 41.7 | 34.0 | -27.6% | 764.3 | 36.5% | -0.6% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **97** | **CORE** | 39.9 | 41.0 | -80.8% | -59.5 | 11.7% | -0.6% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 146.2 | 129.6 | -984.3% | -30.0 | 632.4% | -10.8% |
| 4 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 12.7 | 10.8 | 10.0% | 52.2 | 11.1% | 2.6% |
| 5 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 73.4 | 68.9 | -393.3% | -16.2 | 241.4% | -18.0% |
| 6 | IonQ, Inc. | `IONQ-USDT-SWAP` | **79** | **WATCH** | 37.4 | 33.2 | -306.3% | -21.6 | 71.2% | -0.8% |
| 7 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **71** | **WATCH** | 31.2 | 23.8 | -99.3% | 52.2 | 214.4% | — |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 3.9 | 4.1 | 20.8% | 12.8 | 15.4% | 5.5% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.4 | 2.3 | 58.0% | 14.6 | 38.1% | 58.9% |
| 3 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **85** | **WATCH** | 12.1 | 11.8 | 45.7% | 20.0 | 29.4% | — |
| 4 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **85** | **WATCH** | 12.4 | 12.4 | 18.0% | 16.6 | 80.0% | 1.2% |
| 5 | Applovin Corporation | `APP-USDT-SWAP` | **83** | **CORE** | 17.7 | 17.0 | 77.8% | 19.4 | 25.9% | 2.8% |
| 6 | NVIDIA Corporation | `NVDA-USDT-SWAP` | **83** | **CORE** | 8.7 | 8.6 | 66.1% | 7.9 | 71.5% | 3.1% |
| 7 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.4 | 3.4 | 72.7% | 2.4 | 22.7% | 11.4% |
| 8 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 10.0 | 10.0 | 47.1% | 19.3 | 20.8% | 0.1% |
| 9 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 5.1 | 5.6 | 16.8% | 23.1 | 21.2% | 1.0% |
| 10 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 15.2 | 15.3 | 17.8% | 23.7 | 83.3% | 1.1% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Sandisk Corporation | `SNDK` | 86.68 | 236.00 | **172.3%** | 24 | USD |
| 2 | Nebius Group N.V. | `NBIS` | 90.13 | 226.62 | **151.4%** | 21 | USD |
| 3 | AXT Inc | `AXT` | 33.15 | 82.77 | **149.7%** | 7 | USD |
| 4 | Oracle Corporation | `ORCL` | 94.81 | 236.18 | **149.1%** | 40 | USD |
| 5 | CoreWeave, Inc. | `CRWV` | 44.90 | 111.03 | **147.3%** | 40 | USD |
| 6 | Credo Technology Group Holding  | `CRDO` | 89.47 | 213.10 | **138.2%** | 19 | USD |
| 7 | SamsungElec | `SAMSUNG` | 187000.00 | 435305.56 | **132.8%** | 36 | KRW |
| 8 | Micron Technology, Inc. | `MU` | 666.74 | 1472.80 | **120.9%** | 45 | USD |
| 9 | SK hynix | `SKHYNIX` | 1270000.00 | 2790485.80 | **119.7%** | 39 | KRW |
| 10 | Cerebras Systems Inc. | `CBRS` | 96.99 | 210.18 | **116.7%** | 11 | USD |
| 11 | AST SpaceMobile, Inc. | `ASTS` | 26.18 | 55.68 | **112.7%** | 12 | USD |
| 12 | Circle Internet Group, Inc. | `CRCL` | 45.84 | 91.31 | **99.2%** | 25 | USD |
| 13 | Super Micro Computer, Inc. | `SMCI` | 22.14 | 43.60 | **97.0%** | 15 | USD |
| 14 | SOFTBANK GROUP CORP | `SOFTBANK` | 3362.00 | 6556.25 | **95.0%** | 18 | JPY |
| 15 | Western Digital Corporation | `WDC` | 293.57 | 569.50 | **94.0%** | 24 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 249.30 | 166.37 | **-33.3%** | 19 | USD |
| 2 | Okta, Inc. | `OKTA` | 228.89 | 225.31 | **-1.6%** | 42 | USD |
| 3 | Apple Inc. | `AAPL` | 351.59 | 348.62 | **-0.8%** | 38 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 3.9 | 4.1 | 20.8% | 12.8 | 26.2% | 15.4% | 5.5% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 41.7 | 34.0 | -27.6% | 764.3 | 77.8% | 36.5% | -0.6% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 39.9 | 41.0 | -80.8% | -59.5 | 40.2% | 11.7% | -0.6% | **0** | **97 CORE** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.4 | 2.3 | 58.0% | 14.6 | 33.8% | 38.1% | 58.9% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 146.2 | 129.6 | -984.3% | -30.0 | 33.8% | 632.4% | -10.8% | **0** | **86 CORE** |
| Marvell Technology, Inc. | `MRVL` | 12.4 | 12.4 | 18.0% | 16.6 | 99.7% | 80.0% | 1.2% | **85 WATCH** | **13** |
| Robinhood Markets, Inc. | `HOOD` | 12.1 | 11.8 | 45.7% | 20.0 | 39.7% | 29.4% | — | **85 WATCH** | **0** |
| NVIDIA Corporation | `NVDA` | 8.7 | 8.6 | 66.1% | 7.9 | 72.1% | 71.5% | 3.1% | **83 CORE** | **10** |
| Applovin Corporation | `APP` | 17.7 | 17.0 | 77.8% | 19.4 | 27.5% | 25.9% | 2.8% | **83 CORE** | **10** |
| Sandisk Corporation | `SNDK` | 3.4 | 3.4 | 72.7% | 2.4 | 24.9% | 22.7% | 11.4% | **82 CORE** | **10** |
| Okta, Inc. | `OKTA` | 12.7 | 10.8 | 10.0% | 52.2 | 11.8% | 11.1% | 2.6% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 73.4 | 68.9 | -393.3% | -16.2 | 24.2% | 241.4% | -18.0% | **0** | **80 WATCH** |
| IonQ, Inc. | `IONQ` | 37.4 | 33.2 | -306.3% | -21.6 | -41.0% | 71.2% | -0.8% | **0** | **79 WATCH** |
| Advanced Micro Devices, Inc. | `AMD` | 15.2 | 15.3 | 17.8% | 23.7 | 117.7% | 83.3% | 1.1% | **77 WATCH** | **13** |
| Corning Incorporated | `GLW` | 5.1 | 5.6 | 16.8% | 23.1 | 34.8% | 21.2% | 1.0% | **77 WATCH** | **13** |
| Microsoft Corporation | `MSFT` | 10.0 | 10.0 | 47.1% | 19.3 | 20.8% | 20.8% | 0.1% | **77 WATCH** | **3** |
| Credo Technology Group Holding  | `CRDO` | 9.1 | 9.2 | 30.6% | 9.0 | 56.7% | 58.1% | 2.0% | **75 WATCH** | **18** |
| AXT Inc | `AXT` | 12.7 | 10.6 | 19.6% | 13.0 | 116.3% | 111.5% | 0.9% | **75 WATCH** | **28** |
| Broadcom Inc. | `AVGO` | 16.5 | 17.0 | 48.8% | 16.0 | 65.5% | 64.6% | 2.1% | **75 WATCH** | **18** |
| Western Digital Corporation | `WDC` | 7.6 | 7.7 | 40.9% | 7.4 | 60.8% | 39.0% | 2.5% | **75 WATCH** | **18** |
| Applied Materials, Inc. | `AMAT` | 7.3 | 7.1 | 32.9% | 12.6 | 28.7% | 21.3% | 1.0% | **75 WATCH** | **18** |
| Cerebras Systems Inc. | `CBRS` | 31.2 | 23.8 | -99.3% | 52.2 | 543.0% | 214.4% | — | **0** | **71 WATCH** |
| Oracle Corporation | `ORCL` | 4.1 | 5.9 | 34.3% | 8.6 | 35.7% | 45.7% | -15.5% | **70 WATCH** | **10** |
| Micron Technology, Inc. | `MU` | 5.7 | 5.5 | 74.6% | 3.3 | 16.9% | 14.3% | 3.9% | **70 CORE** | **30** |
| XIAOMI-W | `XIAOMI` | 1.5 | 1.3 | 3.3% | 17.6 | 39.0% | 15.8% | -5.6% | **70 WATCH** | **10** |
| Adobe Inc. | `ADBE` | 3.3 | 3.3 | 36.3% | 7.9 | 12.8% | 9.1% | 11.0% | **65 WATCH** | **30** |
| Tesla, Inc. | `TSLA` | 13.8 | 13.8 | 3.4% | 166.6 | 25.3% | 14.2% | 0.4% | **30** | **63** |
| Coherent Corp. | `COHR` | 5.8 | 6.3 | 14.1% | 14.7 | 51.8% | 38.8% | -3.7% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 10.7 | 10.7 | 33.0% | 33.2 | 12.4% | 8.1% | 2.1% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 8.1 | 8.7 | 32.2% | 27.3 | 5.5% | -3.1% | 1.0% | **0** | **58** |
| Meta Platforms, Inc. | `META` | 7.0 | 7.0 | 37.8% | 18.5 | 16.5% | 21.9% | 1.0% | **57 WATCH** | **38** |
| Arm Holdings plc | `ARM` | 29.5 | 29.6 | 17.0% | 48.6 | 36.7% | 37.3% | 0.7% | **55 WATCH** | **33** |
| IREN LIMITED | `IREN` | 7.8 | 17.7 | -72.9% | 47.6 | 116.3% | 207.7% | — | **0** | **55** |
| Netflix, Inc. | `NFLX` | 4.9 | 5.1 | 31.3% | 15.8 | 5.4% | 10.7% | 10.4% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.4 | 0.4 | -14.8% | -9.2 | 96.4% | 24.6% | -50.4% | **0** | **50** |
| Palantir Technologies Inc. | `PLTR` | 60.7 | 57.3 | 45.6% | 71.6 | 50.3% | 54.5% | 0.6% | **45** | **48** |
| Bloom Energy Corporation | `BE` | 14.3 | 15.2 | 14.3% | 34.5 | 64.8% | 59.8% | -0.0% | **45** | **35** |
| SamsungElec | `SAMSUNG` | 2.0 | 1.7 | 46.1% | 2.4 | 60.9% | 39.8% | 9.7% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.2 | 6.5% | 11.3% | -56.1% | **35** | **45** |
| Dell Technologies Inc. | `DELL` | 1.2 | 1.3 | 11.2% | 9.6 | 7.6% | 22.0% | -0.2% | **30** | **45** |
| Coinbase Global, Inc. | `COIN` | 4.7 | 4.4 | 0.1% | 38.8 | 1047.6% | 23.9% | 14.4% | **40** | **5** |
| Nebius Group N.V. | `NBIS` | 12.1 | 16.5 | -18.7% | -29.6 | -3930.8% | 290.1% | -77.2% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 2.5 | 8.8 | -0.5% | -24.9 | 25.0% | 107.6% | -78.7% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 2.3 | 5.7 | -6.3% | 11.4 | 174.5% | 6.1% | -5.4% | **0** | **40** |
| SK hynix | `SKHYNIX` | 3.3 | 2.9 | 74.5% | 2.4 | 49.5% | 59.7% | — | **30** | **5** |
| Lumentum Holdings Inc. | `LITE` | 13.3 | 13.2 | 23.4% | 13.7 | 60.1% | 58.4% | 0.3% | **30** | **23** |
| SK hynix | `SKHY` | 3.3 | 2.9 | 74.5% | 2.4 | 49.5% | 59.7% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.5 | 7.3 | 33.3% | 18.5 | -23.8% | 27.4% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.5 | 3.7 | 13.1% | 23.6 | -16.5% | 15.8% | -1.2% | **0** | **30** |
| Intel Corporation | `INTC` | 4.8 | 5.2 | 10.3% | 30.5 | 20.4% | 11.9% | 0.3% | **5** | **28** |
| Strategy Inc | `MSTR` | 54.0 | 83.6 | -1100.1% | 3.6 | 457.6% | 3.1% | -12.1% | **25** | **25** |
| BitMine Immersion Technologies, | `BMNR` | 56.3 | 57.2 | -216.3% | 11.9 | 137.9% | 197.6% | -1.4% | **25** | **10** |
| Applied Optoelectronics, Inc. | `AAOI` | 4.1 | 4.0 | -6.8% | 10.1 | 383.4% | 135.1% | -42.4% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 89.9 | 79.2 | 6252.0% | 34.4 | -79.8% | 22.8% | — | **0** | **25** |
| Circle Internet Group, Inc. | `CRCL` | 3.9 | 3.3 | 11.3% | 32.3 | -1.3% | 22.1% | 2.2% | **5** | **23** |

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
