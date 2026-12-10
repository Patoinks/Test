# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-10 05:47 UTC  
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
| 1 | Marvell Technology, Inc. | MRVL | -0.0% | -4.7% | -2.3% | 90 | +2 | **92** | **CORE** | yes |
| 2 | Taiwan Semiconductor Manufactur | TSM | 0.0% | -9.2% | -4.6% | 88 | +4 | **92** | **CORE** | yes |
| 3 | NVIDIA Corporation | NVDA | -0.0% | -11.8% | -5.9% | 85 | +5 | **90** | **CORE** | yes |
| 4 | Credo Technology Group Holding  | CRDO | 0.0% | -17.0% | -8.5% | 82 | +7 | **89** | **CORE** | yes |
| 5 | AXT Inc | AXT | 0.0% | -16.3% | -8.2% | 82 | +7 | **89** | **CORE** | yes |
| 6 | Advanced Micro Devices, Inc. | AMD | -0.0% | -10.7% | -5.4% | 84 | +4 | **88** | **CORE** | yes |
| 7 | QUALCOMM Incorporated | QCOM | -0.0% | -4.8% | -2.4% | 85 | +2 | **87** | **CORE** | yes |
| 8 | Broadcom Inc. | AVGO | 0.0% | -8.1% | -4.0% | 82 | +3 | **85** | **CORE** | yes |
| 9 | Sandisk Corporation | SNDK | 0.0% | -7.6% | -3.8% | 82 | +3 | **85** | **CORE** | yes |
| 10 | Corning Incorporated | GLW | -0.0% | -9.3% | -4.6% | 80 | +4 | **84** | **CORE** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Rocket Lab Corporation | RKLB | -0.0% | -3.4% | -1.7% | 100 | -1 | **99** | **CORE** | yes |
| 2 | Moderna, Inc. | MRNA | -0.0% | 1.8% | 0.9% | 97 | +1 | **98** | **CORE** | yes |
| 3 | USA Rare Earth, Inc. | USAR | -0.0% | -11.6% | -5.8% | 86 | -5 | **81** | **CORE** | yes |
| 4 | IonQ, Inc. | IONQ | 0.0% | -7.1% | -3.6% | 79 | -3 | **76** | **CORE** | yes |
| 5 | AST SpaceMobile, Inc. | ASTS | -0.0% | -11.4% | -5.7% | 80 | -5 | **75** | **CORE** | yes |
| 6 | Cerebras Systems Inc. | CBRS | 0.0% | -17.2% | -8.6% | 75 | -7 | **68** | **WATCH** | yes |
| 7 | Okta, Inc. | OKTA | 0.0% | -10.2% | -5.1% | 60 | -4 | **56** | **WATCH** | yes |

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
| 7 | AXT Inc | `AXT` | 75 | 100 | **82** | **CORE** |
| 8 | Credo Technology Group Holding  | `CRDO` | 75 | 100 | **82** | **CORE** |
| 9 | Broadcom Inc. | `AVGO` | 75 | 100 | **82** | **CORE** |
| 10 | Corning Incorporated | `GLW` | 77 | 86 | **80** | **CORE** |

## Combined model — SHORT

Weighted score: **70% fundamental + 30% P/E trend**.

| Rank | Company | OKX | Fundamental SHORT | P/E trend SHORT | Combined | Signal |
|---:|---|---|---:|---:|---:|---|
| 1 | Rocket Lab Corporation | `RKLB` | 100 | 0 | **100** | **CORE** |
| 2 | Moderna, Inc. | `MRNA` | 97 | 0 | **97** | **CORE** |
| 3 | USA Rare Earth, Inc. | `USAR` | 86 | 0 | **86** | **CORE** |
| 4 | AST SpaceMobile, Inc. | `ASTS` | 80 | 0 | **80** | **WATCH** |
| 5 | IonQ, Inc. | `IONQ` | 79 | 0 | **79** | **WATCH** |
| 6 | Cerebras Systems Inc. | `CBRS` | 75 | 0 | **75** | **WATCH** |
| 7 | Okta, Inc. | `OKTA` | 80 | 13 | **60** | **WATCH** |

## P/E Compression + Growth — LONG

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | LONG score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Marvell Technology, Inc. | `MRVL` | 96.2 | 17.8 | -81.5% | 99.5% | 80.1% | accelerating | **100** | **CORE** |
| 2 | AXT Inc | `AXT` | 72.1 | 13.6 | -81.2% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 3 | Credo Technology Group Holding  | `CRDO` | 29.9 | 9.5 | -68.2% | 56.7% | 58.6% | decelerating | **100** | **CORE** |
| 4 | Advanced Micro Devices, Inc. | `AMD` | 93.6 | 24.9 | -73.4% | 117.7% | 83.3% | accelerating | **100** | **CORE** |
| 5 | Broadcom Inc. | `AVGO` | 40.1 | 16.4 | -59.1% | 65.5% | 64.6% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 49.4 | 15.3 | -69.1% | 51.8% | 38.8% | decelerating | **100** | **CORE** |
| 7 | Oracle Corporation | `ORCL` | 14.9 | 9.0 | -39.4% | 35.6% | 45.4% | accelerating | **95** | **CORE** |
| 8 | Arm Holdings plc | `ARM` | 185.2 | 52.1 | -71.9% | 36.7% | 37.3% | accelerating | **95** | **CORE** |
| 9 | Bloom Energy Corporation | `BE` | 117.3 | 36.2 | -69.2% | 64.8% | 59.8% | decelerating | **92** | **CORE** |
| 10 | NVIDIA Corporation | `NVDA` | 14.1 | 8.0 | -43.2% | 72.1% | 71.5% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.3 | 38.4 | 1051.2% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Alphabet Inc. | `GOOGL` | 14.9 | 18.3 | 22.9% | -23.8% | 27.4% | accelerating | **50** | **WATCH** |
| 3 | Circle Internet Group, Inc. | `CRCL` | 29.4 | 35.5 | 20.7% | -1.4% | 21.8% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 44.3 | 36.5 | -27.6% | 811.1 | 36.5% | -0.6% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **97** | **CORE** | 40.1 | 39.7 | -80.8% | -59.8 | 11.7% | -0.6% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 164.2 | 138.2 | -984.3% | -11.4 | 632.4% | -9.6% |
| 4 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 11.5 | 10.8 | 10.0% | 47.6 | 11.1% | 2.8% |
| 5 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 75.5 | 68.9 | -393.3% | -19.7 | 241.4% | -17.5% |
| 6 | IonQ, Inc. | `IONQ-USDT-SWAP` | **79** | **WATCH** | 39.1 | 34.3 | -306.3% | -22.6 | 71.5% | -0.8% |
| 7 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **75** | **WATCH** | 34.1 | 26.3 | -99.3% | 57.1 | 213.2% | — |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 4.0 | 4.2 | 20.8% | 13.3 | 15.4% | 5.3% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.4 | 2.3 | 58.0% | 14.6 | 38.1% | 58.9% |
| 3 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **85** | **WATCH** | 13.2 | 13.0 | 18.0% | 17.8 | 80.1% | 1.1% |
| 4 | NVIDIA Corporation | `NVDA-USDT-SWAP` | **83** | **CORE** | 8.9 | 8.7 | 66.1% | 8.0 | 71.5% | 3.1% |
| 5 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.7 | 3.5 | 72.7% | 2.6 | 22.7% | 10.6% |
| 6 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 9.8 | 10.0 | 47.1% | 18.9 | 20.8% | 0.1% |
| 7 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 5.3 | 5.7 | 16.8% | 23.8 | 21.2% | 0.9% |
| 8 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **77** | **WATCH** | 13.2 | 12.7 | 45.7% | 21.7 | 29.4% | — |
| 9 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 15.9 | 15.7 | 17.8% | 24.9 | 83.3% | 1.0% |
| 10 | Applovin Corporation | `APP-USDT-SWAP` | **75** | **CORE** | 19.0 | 19.1 | 77.8% | 20.9 | 26.0% | 2.6% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Applied Optoelectronics, Inc. | `AAOI` | 37.02 | 109.00 | **194.4%** | 5 | USD |
| 2 | Hyperliquid Strategies Inc | `PURR` | 7.87 | 22.50 | **185.9%** | 4 | USD |
| 3 | Sandisk Corporation | `SNDK` | 93.42 | 235.99 | **152.6%** | 24 | USD |
| 4 | AXT Inc | `AXT` | 34.62 | 82.77 | **139.1%** | 7 | USD |
| 5 | CoreWeave, Inc. | `CRWV` | 46.94 | 110.27 | **134.9%** | 41 | USD |
| 6 | SamsungElec | `SAMSUNG` | 187800.00 | 431972.22 | **130.0%** | 36 | KRW |
| 7 | Oracle Corporation | `ORCL` | 99.35 | 227.50 | **129.0%** | 41 | USD |
| 8 | Nebius Group N.V. | `NBIS` | 100.11 | 224.95 | **124.7%** | 22 | USD |
| 9 | Credo Technology Group Holding  | `CRDO` | 94.24 | 206.59 | **119.2%** | 19 | USD |
| 10 | SK hynix | `SKHYNIX` | 1282000.00 | 2790485.80 | **117.7%** | 39 | KRW |
| 11 | AST SpaceMobile, Inc. | `ASTS` | 26.92 | 55.68 | **106.8%** | 12 | USD |
| 12 | Micron Technology, Inc. | `MU` | 739.08 | 1450.58 | **96.3%** | 45 | USD |
| 13 | Cerebras Systems Inc. | `CBRS` | 106.02 | 200.92 | **89.5%** | 13 | USD |
| 14 | SOFTBANK GROUP CORP | `SOFTBANK` | 3483.00 | 6556.25 | **88.2%** | 18 | JPY |
| 15 | Super Micro Computer, Inc. | `SMCI` | 23.87 | 43.60 | **82.7%** | 15 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 250.36 | 166.37 | **-33.5%** | 19 | USD |
| 2 | Apple Inc. | `AAPL` | 352.27 | 348.62 | **-1.0%** | 38 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 4.0 | 4.2 | 20.8% | 13.3 | 26.2% | 15.4% | 5.3% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 44.3 | 36.5 | -27.6% | 811.1 | 77.8% | 36.5% | -0.6% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 40.1 | 39.7 | -80.8% | -59.8 | 40.2% | 11.7% | -0.6% | **0** | **97 CORE** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.4 | 2.3 | 58.0% | 14.6 | 33.8% | 38.1% | 58.9% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 164.2 | 138.2 | -984.3% | -11.4 | 33.8% | 632.4% | -9.6% | **0** | **86 CORE** |
| Marvell Technology, Inc. | `MRVL` | 13.2 | 13.0 | 18.0% | 17.8 | 99.5% | 80.1% | 1.1% | **85 WATCH** | **13** |
| NVIDIA Corporation | `NVDA` | 8.9 | 8.7 | 66.1% | 8.0 | 72.1% | 71.5% | 3.1% | **83 CORE** | **10** |
| Sandisk Corporation | `SNDK` | 3.7 | 3.5 | 72.7% | 2.6 | 24.9% | 22.7% | 10.6% | **82 CORE** | **10** |
| Okta, Inc. | `OKTA` | 11.5 | 10.8 | 10.0% | 47.6 | 11.8% | 11.1% | 2.8% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 75.5 | 68.9 | -393.3% | -19.7 | 24.2% | 241.4% | -17.5% | **0** | **80 WATCH** |
| IonQ, Inc. | `IONQ` | 39.1 | 34.3 | -306.3% | -22.6 | -41.0% | 71.5% | -0.8% | **0** | **79 WATCH** |
| Advanced Micro Devices, Inc. | `AMD` | 15.9 | 15.7 | 17.8% | 24.9 | 117.7% | 83.3% | 1.0% | **77 WATCH** | **13** |
| Corning Incorporated | `GLW` | 5.3 | 5.7 | 16.8% | 23.8 | 34.8% | 21.2% | 0.9% | **77 WATCH** | **13** |
| Robinhood Markets, Inc. | `HOOD` | 13.2 | 12.7 | 45.7% | 21.7 | 40.1% | 29.4% | — | **77 WATCH** | **0** |
| Microsoft Corporation | `MSFT` | 9.8 | 10.0 | 47.1% | 18.9 | 20.8% | 20.8% | 0.1% | **77 WATCH** | **3** |
| AXT Inc | `AXT` | 13.3 | 11.0 | 19.6% | 13.6 | 116.3% | 111.5% | 0.8% | **75 WATCH** | **28** |
| Credo Technology Group Holding  | `CRDO` | 9.6 | 9.1 | 30.6% | 9.5 | 56.7% | 58.6% | 1.9% | **75 WATCH** | **18** |
| Broadcom Inc. | `AVGO` | 16.9 | 17.3 | 48.8% | 16.4 | 65.5% | 64.6% | 2.0% | **75 WATCH** | **28** |
| Western Digital Corporation | `WDC` | 8.1 | 8.1 | 40.9% | 7.9 | 60.8% | 39.0% | 2.3% | **75 WATCH** | **18** |
| Applied Materials, Inc. | `AMAT` | 7.5 | 7.4 | 32.9% | 13.1 | 28.8% | 21.5% | 1.0% | **75 WATCH** | **18** |
| Applovin Corporation | `APP` | 19.0 | 19.1 | 77.8% | 20.9 | 27.6% | 26.0% | 2.6% | **75 CORE** | **10** |
| Cerebras Systems Inc. | `CBRS` | 34.1 | 26.3 | -99.3% | 57.1 | 573.6% | 213.2% | — | **0** | **75 WATCH** |
| Oracle Corporation | `ORCL` | 4.3 | 6.1 | 34.3% | 9.0 | 35.6% | 45.4% | -14.8% | **70 WATCH** | **10** |
| Micron Technology, Inc. | `MU` | 6.3 | 6.0 | 74.6% | 3.6 | 16.8% | 14.2% | 3.5% | **70 CORE** | **30** |
| XIAOMI-W | `XIAOMI` | 1.5 | 1.3 | 3.3% | 17.2 | 39.0% | 15.8% | -5.7% | **70 WATCH** | **10** |
| Adobe Inc. | `ADBE` | 3.1 | 3.2 | 36.3% | 6.8 | 12.1% | 8.3% | 11.5% | **65 WATCH** | **30** |
| Tesla, Inc. | `TSLA` | 13.3 | 13.0 | 3.4% | 161.2 | 25.3% | 14.1% | 0.4% | **30** | **63** |
| Coherent Corp. | `COHR` | 6.0 | 6.4 | 14.1% | 15.3 | 51.8% | 38.8% | -3.6% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 10.7 | 10.8 | 33.0% | 33.3 | 12.3% | 8.0% | 2.1% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 8.1 | 8.6 | 32.2% | 27.2 | 5.5% | -3.2% | 1.1% | **0** | **58** |
| Meta Platforms, Inc. | `META` | 6.9 | 7.0 | 37.8% | 18.3 | 16.3% | 22.0% | 1.0% | **57 WATCH** | **38** |
| Arm Holdings plc | `ARM` | 31.6 | 31.0 | 17.0% | 52.1 | 36.7% | 37.3% | 0.7% | **55 WATCH** | **33** |
| IREN LIMITED | `IREN` | 8.7 | 18.4 | -72.9% | 52.9 | 108.4% | 207.7% | — | **0** | **55** |
| Netflix, Inc. | `NFLX` | 4.9 | 5.1 | 31.3% | 15.9 | 5.3% | 10.6% | 10.4% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.5 | 0.4 | -14.8% | -239.1 | 96.4% | 24.6% | -44.9% | **0** | **50** |
| Palantir Technologies Inc. | `PLTR` | 62.3 | 60.9 | 45.6% | 74.0 | 50.3% | 54.5% | 0.6% | **45** | **48** |
| Bloom Energy Corporation | `BE` | 14.9 | 15.0 | 14.3% | 36.2 | 64.8% | 59.8% | -0.0% | **45** | **35** |
| SamsungElec | `SAMSUNG` | 2.1 | 1.7 | 46.1% | 2.5 | 60.3% | 39.5% | 9.7% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.4 | 6.5% | 11.3% | -52.1% | **35** | **45** |
| Dell Technologies Inc. | `DELL` | 1.3 | 1.4 | 11.2% | 10.2 | 7.6% | 22.0% | -0.2% | **30** | **45** |
| Nebius Group N.V. | `NBIS` | 13.4 | 17.4 | -18.7% | -32.9 | -3930.8% | 286.0% | -69.5% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 2.6 | 8.9 | -0.5% | -28.5 | 25.0% | 107.6% | -75.3% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 2.4 | 5.8 | -6.3% | 11.8 | 174.5% | 6.1% | -5.2% | **0** | **40** |
| Coinbase Global, Inc. | `COIN` | 5.2 | 4.9 | 0.1% | 43.1 | 1055.3% | 23.8% | 12.9% | **35** | **25** |
| SK hynix | `SKHYNIX` | 3.4 | 2.9 | 74.5% | 2.4 | 49.1% | 59.2% | — | **30** | **5** |
| Lumentum Holdings Inc. | `LITE` | 14.1 | 14.0 | 23.4% | 14.5 | 60.1% | 58.4% | 0.3% | **30** | **23** |
| SK hynix | `SKHY` | 3.4 | 2.9 | 74.5% | 2.4 | 49.1% | 59.2% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.4 | 7.2 | 33.3% | 18.3 | -23.8% | 27.4% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.5 | 3.7 | 13.1% | 23.6 | -16.5% | 15.8% | -1.2% | **0** | **30** |
| Intel Corporation | `INTC` | 5.1 | 5.3 | 10.3% | 32.2 | 20.4% | 11.9% | 0.3% | **5** | **28** |
| BitMine Immersion Technologies, | `BMNR` | 62.7 | 60.6 | -216.3% | 13.3 | 137.9% | 197.6% | -1.3% | **25** | **10** |
| Strategy Inc | `MSTR` | 60.9 | 87.9 | -1100.1% | 4.1 | 457.6% | 3.1% | -10.7% | **25** | **25** |
| Applied Optoelectronics, Inc. | `AAOI` | 4.5 | 4.2 | -6.8% | 11.0 | 383.4% | 135.1% | -39.0% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 100.4 | 88.7 | 6252.0% | 38.4 | -79.8% | 22.8% | — | **0** | **25** |
| Circle Internet Group, Inc. | `CRCL` | 4.1 | 3.6 | 11.3% | 35.5 | -1.4% | 21.8% | 2.1% | **5** | **23** |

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
