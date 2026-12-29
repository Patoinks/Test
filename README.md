# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-29 20:50 UTC  
**Availability scope:** user-confirmed OKX EEA Stock Futures / X-Perp  
**OKX stock/ETF markets in configured universe:** 72  
**Public companies analysed:** 55  
**SHORT CORE:** 4  
**LONG CORE:** 4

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
| 1 | Marvell Technology, Inc. | MRVL | -1.6% | -1.3% | -1.5% | 90 | +1 | **91** | **CORE** | yes |
| 2 | Taiwan Semiconductor Manufactur | TSM | -1.6% | -1.3% | -1.4% | 88 | +1 | **89** | **CORE** | yes |
| 3 | QUALCOMM Incorporated | QCOM | -1.1% | 0.5% | -0.3% | 85 | +0 | **85** | **CORE** | yes |
| 4 | Advanced Micro Devices, Inc. | AMD | -1.6% | 0.1% | -0.7% | 84 | +1 | **85** | **CORE** | yes |
| 5 | AXT Inc | AXT | -3.3% | -5.2% | -4.3% | 82 | +3 | **85** | **CORE** | yes |
| 6 | Credo Technology Group Holding  | CRDO | -4.2% | -4.1% | -4.2% | 82 | +3 | **85** | **CORE** | yes |
| 7 | Robinhood Markets, Inc. | HOOD | -2.6% | -4.5% | -3.5% | 80 | +3 | **83** | **CORE** | yes |
| 8 | Sandisk Corporation | SNDK | -1.4% | 0.2% | -0.6% | 82 | +0 | **82** | **CORE** | yes |
| 9 | Broadcom Inc. | AVGO | -1.4% | 2.4% | 0.5% | 82 | +0 | **82** | **CORE** | yes |
| 10 | Applied Materials, Inc. | AMAT | -2.6% | -1.3% | -1.9% | 80 | +2 | **82** | **CORE** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Moderna, Inc. | MRNA | 7.1% | 0.9% | 4.0% | 97 | +3 | **100** | **CORE** | yes |
| 2 | USA Rare Earth, Inc. | USAR | 5.7% | 30.6% | 18.2% | 86 | +15 | **100** | **CORE** | yes |
| 3 | Rocket Lab Corporation | RKLB | -1.3% | -4.9% | -3.1% | 100 | -2 | **98** | **CORE** | yes |
| 4 | IonQ, Inc. | IONQ | 8.1% | -2.3% | 2.9% | 79 | +2 | **81** | **CORE** | yes |
| 5 | AST SpaceMobile, Inc. | ASTS | -0.1% | -12.1% | -6.1% | 80 | -5 | **75** | **CORE** | yes |
| 6 | Cerebras Systems Inc. | CBRS | -4.4% | -6.9% | -5.7% | 79 | -5 | **74** | **WATCH** | yes |
| 7 | Okta, Inc. | OKTA | 5.0% | 7.3% | 6.1% | 67 | +5 | **72** | **WATCH** | yes |

## Combined model — LONG

Weighted score: **70% fundamental + 30% P/E trend**.

| Rank | Company | OKX | Fundamental LONG | P/E trend LONG | Combined | Signal |
|---:|---|---|---:|---:|---:|---|
| 1 | Marvell Technology, Inc. | `MRVL` | 85 | 100 | **90** | **CORE** |
| 2 | Taiwan Semiconductor Manufactur | `TSM` | 90 | 85 | **88** | **CORE** |
| 3 | QUALCOMM Incorporated | `QCOM` | 100 | 50 | **85** | **CORE** |
| 4 | Advanced Micro Devices, Inc. | `AMD` | 77 | 100 | **84** | **CORE** |
| 5 | Sandisk Corporation | `SNDK` | 82 | 82 | **82** | **CORE** |
| 6 | AXT Inc | `AXT` | 75 | 100 | **82** | **CORE** |
| 7 | Credo Technology Group Holding  | `CRDO` | 75 | 100 | **82** | **CORE** |
| 8 | Broadcom Inc. | `AVGO` | 75 | 100 | **82** | **CORE** |
| 9 | Robinhood Markets, Inc. | `HOOD` | 77 | 86 | **80** | **CORE** |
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
| 6 | Cerebras Systems Inc. | `CBRS` | 79 | 0 | **79** | **WATCH** |
| 7 | Okta, Inc. | `OKTA` | 88 | 18 | **67** | **WATCH** |

## P/E Compression + Growth — LONG

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | LONG score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Marvell Technology, Inc. | `MRVL` | 99.6 | 18.4 | -81.5% | 99.5% | 80.1% | accelerating | **100** | **CORE** |
| 2 | Advanced Micro Devices, Inc. | `AMD` | 101.8 | 27.0 | -73.5% | 118.1% | 83.7% | accelerating | **100** | **CORE** |
| 3 | AXT Inc | `AXT` | 66.9 | 12.9 | -80.8% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 4 | Credo Technology Group Holding  | `CRDO` | 28.1 | 9.1 | -67.8% | 56.5% | 57.8% | decelerating | **100** | **CORE** |
| 5 | Broadcom Inc. | `AVGO` | 42.8 | 12.9 | -69.8% | 56.0% | 56.5% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 51.2 | 15.7 | -69.4% | 52.4% | 39.5% | decelerating | **100** | **CORE** |
| 7 | Oracle Corporation | `ORCL` | 19.6 | 10.6 | -46.1% | 32.5% | 45.0% | accelerating | **95** | **CORE** |
| 8 | Arm Holdings plc | `ARM` | 206.4 | 58.1 | -71.9% | 36.7% | 37.3% | accelerating | **95** | **CORE** |
| 9 | Bloom Energy Corporation | `BE` | 129.1 | 38.8 | -69.9% | 64.8% | 60.4% | decelerating | **92** | **CORE** |
| 10 | Applied Materials, Inc. | `AMAT` | 24.0 | 11.9 | -50.2% | 27.9% | 20.7% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.2 | 36.4 | 1051.2% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Circle Internet Group, Inc. | `CRCL` | 27.0 | 36.4 | 34.6% | -2.8% | 21.2% | accelerating | **60** | **WATCH** |
| 3 | Alphabet Inc. | `GOOGL` | 14.9 | 18.5 | 23.8% | -23.6% | 28.1% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 40.8 | 33.8 | -27.6% | 747.7 | 36.4% | -0.6% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **97** | **CORE** | 40.3 | 37.3 | -80.8% | -60.0 | 12.2% | -0.6% |
| 3 | Okta, Inc. | `OKTA-USDT-SWAP` | **88** | **CORE** | 13.4 | 12.1 | 10.0% | 54.4 | 11.1% | 2.4% |
| 4 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 169.2 | 134.1 | -984.3% | -11.7 | 653.3% | -9.3% |
| 5 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 74.2 | 68.1 | -393.3% | -17.5 | 242.1% | -17.8% |
| 6 | IonQ, Inc. | `IONQ-USDT-SWAP` | **79** | **WATCH** | 38.9 | 31.3 | -306.3% | -22.2 | 71.5% | -0.8% |
| 7 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **79** | **WATCH** | 38.3 | 32.2 | -99.3% | 63.5 | 213.4% | — |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 4.0 | 4.3 | 20.8% | 13.4 | 15.4% | 5.2% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.4 | 2.3 | 58.0% | 14.6 | 38.1% | 58.7% |
| 3 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **85** | **WATCH** | 13.6 | 13.6 | 18.0% | 18.4 | 80.1% | 1.1% |
| 4 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.4 | 3.3 | 72.7% | 2.4 | 22.6% | 11.4% |
| 5 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 9.9 | 10.1 | 47.1% | 19.1 | 20.8% | 0.1% |
| 6 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 5.1 | 5.6 | 16.8% | 23.2 | 21.2% | 1.0% |
| 7 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **77** | **WATCH** | 12.7 | 12.6 | 45.7% | 22.7 | 28.6% | — |
| 8 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 17.3 | 17.3 | 17.8% | 27.0 | 83.7% | 0.9% |
| 9 | Micron Technology, Inc. | `MU-USDT-SWAP` | **77** | **CORE** | 4.4 | 4.2 | 79.7% | 3.4 | 14.1% | 5.9% |
| 10 | Applied Materials, Inc. | `AMAT-USDT-SWAP` | **75** | **WATCH** | 6.8 | 6.9 | 32.9% | 11.9 | 20.7% | 1.0% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Sandisk Corporation | `SNDK` | 86.52 | 220.45 | **154.8%** | 24 | USD |
| 2 | AXT Inc | `AXT` | 32.77 | 82.77 | **152.6%** | 7 | USD |
| 3 | USA Rare Earth, Inc. | `USAR` | 7.29 | 17.90 | **145.6%** | 6 | USD |
| 4 | Nebius Group N.V. | `NBIS` | 90.86 | 218.27 | **140.2%** | 22 | USD |
| 5 | SK hynix | `SKHYNIX` | 1157000.00 | 2719844.80 | **135.1%** | 39 | KRW |
| 6 | SamsungElec | `SAMSUNG` | 181100.00 | 422388.88 | **133.2%** | 36 | KRW |
| 7 | Credo Technology Group Holding  | `CRDO` | 89.44 | 197.01 | **120.3%** | 21 | USD |
| 8 | AST SpaceMobile, Inc. | `ASTS` | 26.47 | 53.32 | **101.4%** | 13 | USD |
| 9 | Circle Internet Group, Inc. | `CRCL` | 44.88 | 86.80 | **93.4%** | 26 | USD |
| 10 | CoreWeave, Inc. | `CRWV` | 56.22 | 105.68 | **88.0%** | 41 | USD |
| 11 | Applied Materials, Inc. | `AMAT` | 296.09 | 539.69 | **82.3%** | 35 | USD |
| 12 | Micron Technology, Inc. | `MU` | 711.29 | 1287.37 | **81.0%** | 46 | USD |
| 13 | Oracle Corporation | `ORCL` | 114.86 | 204.25 | **77.8%** | 41 | USD |
| 14 | Coinbase Global, Inc. | `COIN` | 95.75 | 167.02 | **74.4%** | 35 | USD |
| 15 | Taiwan Semiconductor Manufactur | `TSM` | 342.52 | 592.09 | **72.9%** | 20 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 251.50 | 169.89 | **-32.4%** | 19 | USD |
| 2 | Okta, Inc. | `OKTA` | 242.46 | 227.57 | **-6.1%** | 42 | USD |
| 3 | Applovin Corporation | `APP` | 492.82 | 491.28 | **-0.3%** | 34 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 4.0 | 4.3 | 20.8% | 13.4 | 26.3% | 15.4% | 5.2% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 40.8 | 33.8 | -27.6% | 747.7 | 77.3% | 36.4% | -0.6% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 40.3 | 37.3 | -80.8% | -60.0 | 39.9% | 12.2% | -0.6% | **0** | **97 CORE** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.4 | 2.3 | 58.0% | 14.6 | 33.8% | 38.1% | 58.7% | **90 CORE** | **10** |
| Okta, Inc. | `OKTA` | 13.4 | 12.1 | 10.0% | 54.4 | 11.8% | 11.1% | 2.4% | **0** | **88 CORE** |
| USA Rare Earth, Inc. | `USAR` | 169.2 | 134.1 | -984.3% | -11.7 | 42.8% | 653.3% | -9.3% | **0** | **86 CORE** |
| Marvell Technology, Inc. | `MRVL` | 13.6 | 13.6 | 18.0% | 18.4 | 99.5% | 80.1% | 1.1% | **85 WATCH** | **13** |
| Sandisk Corporation | `SNDK` | 3.4 | 3.3 | 72.7% | 2.4 | 24.9% | 22.6% | 11.4% | **82 CORE** | **10** |
| AST SpaceMobile, Inc. | `ASTS` | 74.2 | 68.1 | -393.3% | -17.5 | 21.6% | 242.1% | -17.8% | **0** | **80 WATCH** |
| IonQ, Inc. | `IONQ` | 38.9 | 31.3 | -306.3% | -22.2 | -40.1% | 71.5% | -0.8% | **0** | **79 WATCH** |
| Cerebras Systems Inc. | `CBRS` | 38.3 | 32.2 | -99.3% | 63.5 | 589.0% | 213.4% | — | **0** | **79 WATCH** |
| Advanced Micro Devices, Inc. | `AMD` | 17.3 | 17.3 | 17.8% | 27.0 | 118.1% | 83.7% | 0.9% | **77 WATCH** | **13** |
| Robinhood Markets, Inc. | `HOOD` | 12.7 | 12.6 | 45.7% | 22.7 | 39.6% | 28.6% | — | **77 WATCH** | **0** |
| Corning Incorporated | `GLW` | 5.1 | 5.6 | 16.8% | 23.2 | 34.7% | 21.2% | 1.0% | **77 WATCH** | **13** |
| Micron Technology, Inc. | `MU` | 4.4 | 4.2 | 79.7% | 3.4 | 15.2% | 14.1% | 5.9% | **77 CORE** | **30** |
| Microsoft Corporation | `MSFT` | 9.9 | 10.1 | 47.1% | 19.1 | 20.9% | 20.8% | 0.1% | **77 WATCH** | **3** |
| AXT Inc | `AXT` | 12.6 | 10.7 | 19.6% | 12.9 | 116.3% | 111.5% | 0.9% | **75 WATCH** | **28** |
| Credo Technology Group Holding  | `CRDO` | 9.1 | 9.0 | 30.6% | 9.1 | 56.5% | 57.8% | 2.0% | **75 WATCH** | **18** |
| Broadcom Inc. | `AVGO` | 17.9 | 18.4 | 51.7% | 12.9 | 56.0% | 56.5% | 1.7% | **75 WATCH** | **28** |
| Applied Materials, Inc. | `AMAT` | 6.8 | 6.9 | 32.9% | 11.9 | 27.9% | 20.7% | 1.0% | **75 WATCH** | **18** |
| NVIDIA Corporation | `NVDA` | 9.3 | 9.3 | 66.1% | 8.4 | 72.4% | 71.7% | 2.3% | **75 WATCH** | **18** |
| Western Digital Corporation | `WDC` | 9.1 | 9.2 | 40.9% | 8.9 | 60.8% | 39.0% | 2.1% | **75 WATCH** | **18** |
| Oracle Corporation | `ORCL` | 4.6 | 6.8 | 35.3% | 10.6 | 32.5% | 45.0% | -14.9% | **70 WATCH** | **10** |
| XIAOMI-W | `XIAOMI` | 1.4 | 1.3 | 3.3% | 16.8 | 38.7% | 15.7% | -5.9% | **70 WATCH** | **10** |
| Applovin Corporation | `APP` | 21.5 | 21.8 | 77.8% | 22.8 | 27.8% | 26.5% | 2.3% | **67 WATCH** | **18** |
| Tesla, Inc. | `TSLA` | 14.7 | 14.5 | 3.4% | 178.1 | 25.1% | 14.5% | 0.3% | **30** | **63** |
| Coherent Corp. | `COHR` | 6.2 | 6.6 | 14.1% | 15.7 | 52.4% | 39.5% | -3.5% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 10.4 | 10.5 | 33.0% | 32.5 | 12.4% | 8.1% | 2.1% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 8.0 | 8.5 | 32.2% | 26.8 | 5.3% | -3.4% | 1.1% | **0** | **58** |
| Netflix, Inc. | `NFLX` | 5.2 | 5.5 | 31.3% | 16.8 | 4.8% | 10.6% | 9.8% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.5 | 0.5 | -14.8% | -270.2 | 96.4% | 23.2% | -39.7% | **0** | **50** |
| Meta Platforms, Inc. | `META` | 7.6 | 7.8 | 37.8% | 20.3 | 16.2% | 22.0% | 0.9% | **49** | **38** |
| Palantir Technologies Inc. | `PLTR` | 68.8 | 67.0 | 45.6% | 81.1 | 50.4% | 55.1% | 0.5% | **33** | **48** |
| Bloom Energy Corporation | `BE` | 16.1 | 16.6 | 14.3% | 38.8 | 64.8% | 60.4% | -0.0% | **45** | **35** |
| Dell Technologies Inc. | `DELL` | 1.2 | 1.4 | 11.3% | 10.3 | 8.0% | 21.8% | 2.3% | **45** | **38** |
| Adobe Inc. | `ADBE` | 3.0 | 3.0 | 35.4% | 6.6 | 9.9% | 5.0% | — | **45** | **30** |
| SamsungElec | `SAMSUNG` | 2.0 | 1.7 | 46.1% | 2.4 | 58.8% | 38.4% | 10.0% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.8 | 7.0% | 11.7% | -47.3% | **35** | **45** |
| Arm Holdings plc | `ARM` | 35.2 | 36.1 | 17.0% | 58.1 | 36.7% | 37.3% | 0.6% | **43** | **33** |
| Lumentum Holdings Inc. | `LITE` | 15.2 | 15.2 | 23.4% | 15.6 | 60.2% | 58.6% | 0.3% | **10** | **43** |
| Coinbase Global, Inc. | `COIN` | 4.7 | 4.4 | 0.1% | 38.5 | 886.4% | 21.9% | 14.5% | **40** | **5** |
| Nebius Group N.V. | `NBIS` | 12.2 | 16.5 | -18.7% | -31.3 | -6713.0% | 288.1% | -76.6% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 3.2 | 9.5 | -0.5% | -34.6 | 29.7% | 107.3% | -62.1% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 3.0 | 6.5 | -6.3% | 14.8 | 153.2% | 6.0% | -4.1% | **0** | **40** |
| IREN LIMITED | `IREN` | 8.6 | 18.2 | -72.9% | 31.2 | 113.0% | 211.3% | — | **0** | **35** |
| SK hynix | `SKHYNIX` | 3.0 | 2.7 | 74.5% | 2.2 | 47.7% | 57.8% | — | **30** | **5** |
| SK hynix | `SKHY` | 3.0 | 2.7 | 74.5% | 2.2 | 47.7% | 57.8% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.5 | 7.4 | 33.3% | 18.5 | -23.6% | 28.1% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.7 | 4.0 | 13.1% | 25.1 | -16.4% | 15.9% | -1.2% | **0** | **30** |
| Intel Corporation | `INTC` | 5.1 | 5.4 | 10.3% | 32.0 | 20.8% | 12.0% | 0.3% | **5** | **28** |
| BitMine Immersion Technologies, | `BMNR` | 63.9 | 64.5 | -216.3% | 13.5 | 137.9% | 197.6% | -1.3% | **25** | **10** |
| Strategy Inc | `MSTR` | 55.3 | 82.4 | -1100.1% | 3.6 | 209.9% | 3.1% | -11.8% | **25** | **25** |
| Applied Optoelectronics, Inc. | `AAOI` | 3.7 | 3.5 | -6.8% | 8.8 | 398.5% | 137.8% | -47.0% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 95.2 | 92.4 | 6252.0% | 36.4 | -79.8% | 22.8% | — | **0** | **25** |
| Circle Internet Group, Inc. | `CRCL` | 3.8 | 3.4 | 11.3% | 36.4 | -2.8% | 21.2% | 2.3% | **5** | **23** |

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
