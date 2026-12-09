# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-09 15:01 UTC  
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
| 1 | Taiwan Semiconductor Manufactur | TSM | 0.5% | -8.4% | -3.9% | 88 | +3 | **91** | **CORE** | yes |
| 2 | Marvell Technology, Inc. | MRVL | 2.8% | -2.0% | 0.4% | 90 | +0 | **90** | **CORE** | yes |
| 3 | NVIDIA Corporation | NVDA | 1.8% | -12.9% | -5.6% | 85 | +4 | **89** | **CORE** | yes |
| 4 | Credo Technology Group Holding  | CRDO | 1.9% | -18.0% | -8.0% | 82 | +6 | **88** | **CORE** | yes |
| 5 | QUALCOMM Incorporated | QCOM | 1.8% | -4.2% | -1.2% | 85 | +1 | **86** | **CORE** | yes |
| 6 | Advanced Micro Devices, Inc. | AMD | 1.4% | -7.2% | -2.9% | 84 | +2 | **86** | **CORE** | yes |
| 7 | AXT Inc | AXT | 1.7% | -11.9% | -5.1% | 82 | +4 | **86** | **CORE** | yes |
| 8 | Broadcom Inc. | AVGO | 1.2% | -7.3% | -3.0% | 82 | +2 | **84** | **CORE** | yes |
| 9 | Corning Incorporated | GLW | 0.6% | -7.1% | -3.2% | 80 | +3 | **83** | **CORE** | yes |
| 10 | Sandisk Corporation | SNDK | 0.4% | -0.2% | 0.1% | 82 | +0 | **82** | **CORE** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Moderna, Inc. | MRNA | 4.1% | 5.8% | 5.0% | 100 | +4 | **100** | **CORE** | yes |
| 2 | Rocket Lab Corporation | RKLB | 1.3% | -1.1% | 0.1% | 100 | +0 | **100** | **CORE** | yes |
| 3 | USA Rare Earth, Inc. | USAR | 10.3% | -13.6% | -1.7% | 86 | -1 | **85** | **CORE** | yes |
| 4 | IonQ, Inc. | IONQ | 2.9% | 11.0% | 6.9% | 79 | +6 | **85** | **CORE** | yes |
| 5 | AST SpaceMobile, Inc. | ASTS | 0.2% | -9.6% | -4.7% | 80 | -4 | **76** | **CORE** | yes |
| 6 | Cerebras Systems Inc. | CBRS | 3.1% | -18.9% | -7.9% | 71 | -6 | **65** | **WATCH** | yes |
| 7 | Okta, Inc. | OKTA | -1.4% | 4.7% | 1.6% | 61 | +1 | **62** | **WATCH** | yes |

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
| 2 | Moderna, Inc. | `MRNA` | 100 | 0 | **100** | **CORE** |
| 3 | USA Rare Earth, Inc. | `USAR` | 86 | 0 | **86** | **CORE** |
| 4 | AST SpaceMobile, Inc. | `ASTS` | 80 | 0 | **80** | **WATCH** |
| 5 | IonQ, Inc. | `IONQ` | 79 | 0 | **79** | **WATCH** |
| 6 | Cerebras Systems Inc. | `CBRS` | 71 | 0 | **71** | **WATCH** |
| 7 | Okta, Inc. | `OKTA` | 80 | 18 | **61** | **WATCH** |

## P/E Compression + Growth — LONG

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | LONG score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Marvell Technology, Inc. | `MRVL` | 46.9 | 17.2 | -63.2% | 99.5% | 80.1% | accelerating | **100** | **CORE** |
| 2 | Credo Technology Group Holding  | `CRDO` | 30.5 | 9.3 | -69.4% | 56.7% | 58.6% | decelerating | **100** | **CORE** |
| 3 | Advanced Micro Devices, Inc. | `AMD` | 90.8 | 24.1 | -73.4% | 117.7% | 83.3% | accelerating | **100** | **CORE** |
| 4 | AXT Inc | `AXT` | 70.7 | 13.3 | -81.2% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 5 | Broadcom Inc. | `AVGO` | 40.1 | 16.4 | -59.1% | 65.5% | 64.6% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 50.2 | 14.9 | -70.4% | 51.8% | 38.8% | decelerating | **100** | **CORE** |
| 7 | Oracle Corporation | `ORCL` | 15.3 | 9.0 | -40.8% | 35.5% | 45.5% | accelerating | **95** | **CORE** |
| 8 | Arm Holdings plc | `ARM` | 180.1 | 50.6 | -71.9% | 36.7% | 37.3% | accelerating | **95** | **CORE** |
| 9 | Bloom Energy Corporation | `BE` | 110.9 | 36.5 | -67.1% | 64.8% | 59.8% | decelerating | **92** | **CORE** |
| 10 | NVIDIA Corporation | `NVDA` | 14.3 | 8.0 | -44.4% | 72.1% | 71.5% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.4 | 39.4 | 1051.2% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Alphabet Inc. | `GOOGL` | 15.0 | 18.5 | 22.9% | -23.8% | 27.4% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 44.2 | 35.9 | -27.6% | 809.0 | 36.5% | -0.6% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **100** | **CORE** | 42.8 | 40.8 | -80.8% | -63.8 | 11.7% | -0.5% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 163.2 | 122.1 | -984.3% | -33.5 | 632.4% | -9.7% |
| 4 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 12.2 | 11.7 | 10.0% | 50.3 | 11.1% | 2.7% |
| 5 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 76.4 | 69.5 | -393.3% | -17.9 | 241.4% | -17.3% |
| 6 | IonQ, Inc. | `IONQ-USDT-SWAP` | **79** | **WATCH** | 38.9 | 33.0 | -306.3% | -22.5 | 71.5% | -0.8% |
| 7 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **71** | **WATCH** | 31.9 | 23.1 | -99.3% | 53.4 | 213.2% | — |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 4.0 | 4.1 | 20.8% | 13.1 | 15.4% | 5.3% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.4 | 2.2 | 58.0% | 14.5 | 38.1% | 59.2% |
| 3 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **85** | **WATCH** | 12.9 | 12.4 | 18.0% | 17.2 | 80.1% | 1.2% |
| 4 | NVIDIA Corporation | `NVDA-USDT-SWAP` | **83** | **CORE** | 8.8 | 8.5 | 66.1% | 8.0 | 71.5% | 3.1% |
| 5 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.5 | 3.3 | 72.7% | 2.5 | 22.7% | 11.0% |
| 6 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 10.0 | 10.4 | 47.1% | 19.2 | 20.8% | 0.1% |
| 7 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 5.2 | 5.6 | 16.8% | 23.6 | 21.2% | 0.9% |
| 8 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **77** | **WATCH** | 12.9 | 11.9 | 45.7% | 21.3 | 29.4% | — |
| 9 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 15.5 | 15.0 | 17.8% | 24.1 | 83.3% | 1.0% |
| 10 | Applovin Corporation | `APP-USDT-SWAP` | **75** | **CORE** | 18.9 | 18.9 | 77.8% | 20.8 | 26.0% | 2.6% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 8.07 | 22.50 | **178.8%** | 4 | USD |
| 2 | Sandisk Corporation | `SNDK` | 89.93 | 235.99 | **162.4%** | 24 | USD |
| 3 | AXT Inc | `AXT` | 33.91 | 82.77 | **144.1%** | 7 | USD |
| 4 | SamsungElec | `SAMSUNG` | 182400.00 | 431972.22 | **136.8%** | 36 | KRW |
| 5 | CoreWeave, Inc. | `CRWV` | 46.90 | 110.27 | **135.1%** | 41 | USD |
| 6 | Nebius Group N.V. | `NBIS` | 96.45 | 224.95 | **133.2%** | 22 | USD |
| 7 | Oracle Corporation | `ORCL` | 99.78 | 228.72 | **129.2%** | 41 | USD |
| 8 | SK hynix | `SKHYNIX` | 1229000.00 | 2790485.80 | **127.1%** | 39 | KRW |
| 9 | Credo Technology Group Holding  | `CRDO` | 92.62 | 206.59 | **123.1%** | 19 | USD |
| 10 | AST SpaceMobile, Inc. | `ASTS` | 27.23 | 55.68 | **104.5%** | 12 | USD |
| 11 | Cerebras Systems Inc. | `CBRS` | 99.17 | 200.92 | **102.6%** | 13 | USD |
| 12 | Micron Technology, Inc. | `MU` | 720.45 | 1450.58 | **101.3%** | 45 | USD |
| 13 | SOFTBANK GROUP CORP | `SOFTBANK` | 3300.00 | 6556.25 | **98.7%** | 18 | JPY |
| 14 | Western Digital Corporation | `WDC` | 304.16 | 569.50 | **87.2%** | 24 | USD |
| 15 | Super Micro Computer, Inc. | `SMCI` | 23.44 | 43.60 | **86.0%** | 15 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 267.30 | 166.37 | **-37.8%** | 19 | USD |
| 2 | Apple Inc. | `AAPL` | 352.90 | 348.62 | **-1.2%** | 38 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 4.0 | 4.1 | 20.8% | 13.1 | 26.2% | 15.4% | 5.3% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 44.2 | 35.9 | -27.6% | 809.0 | 77.8% | 36.5% | -0.6% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 42.8 | 40.8 | -80.8% | -63.8 | 40.2% | 11.7% | -0.5% | **0** | **100 CORE** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.4 | 2.2 | 58.0% | 14.5 | 33.8% | 38.1% | 59.2% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 163.2 | 122.1 | -984.3% | -33.5 | 33.8% | 632.4% | -9.7% | **0** | **86 CORE** |
| Marvell Technology, Inc. | `MRVL` | 12.9 | 12.4 | 18.0% | 17.2 | 99.5% | 80.1% | 1.2% | **85 WATCH** | **13** |
| NVIDIA Corporation | `NVDA` | 8.8 | 8.5 | 66.1% | 8.0 | 72.1% | 71.5% | 3.1% | **83 CORE** | **10** |
| Sandisk Corporation | `SNDK` | 3.5 | 3.3 | 72.7% | 2.5 | 24.9% | 22.7% | 11.0% | **82 CORE** | **10** |
| Okta, Inc. | `OKTA` | 12.2 | 11.7 | 10.0% | 50.3 | 11.8% | 11.1% | 2.7% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 76.4 | 69.5 | -393.3% | -17.9 | 24.2% | 241.4% | -17.3% | **0** | **80 WATCH** |
| IonQ, Inc. | `IONQ` | 38.9 | 33.0 | -306.3% | -22.5 | -41.0% | 71.5% | -0.8% | **0** | **79 WATCH** |
| Advanced Micro Devices, Inc. | `AMD` | 15.5 | 15.0 | 17.8% | 24.1 | 117.7% | 83.3% | 1.0% | **77 WATCH** | **13** |
| Corning Incorporated | `GLW` | 5.2 | 5.6 | 16.8% | 23.6 | 34.8% | 21.2% | 0.9% | **77 WATCH** | **13** |
| Robinhood Markets, Inc. | `HOOD` | 12.9 | 11.9 | 45.7% | 21.3 | 40.1% | 29.4% | — | **77 WATCH** | **0** |
| Microsoft Corporation | `MSFT` | 10.0 | 10.4 | 47.1% | 19.2 | 20.8% | 20.8% | 0.1% | **77 WATCH** | **3** |
| Credo Technology Group Holding  | `CRDO` | 9.4 | 8.8 | 30.6% | 9.3 | 56.7% | 58.6% | 2.0% | **75 WATCH** | **18** |
| AXT Inc | `AXT` | 13.0 | 10.5 | 19.6% | 13.3 | 116.3% | 111.5% | 0.8% | **75 WATCH** | **28** |
| Broadcom Inc. | `AVGO` | 16.9 | 17.1 | 48.8% | 16.4 | 65.5% | 64.6% | 2.0% | **75 WATCH** | **28** |
| Western Digital Corporation | `WDC` | 7.9 | 7.7 | 40.9% | 7.7 | 60.8% | 39.0% | 2.4% | **75 WATCH** | **18** |
| Applied Materials, Inc. | `AMAT` | 7.4 | 7.2 | 32.9% | 12.9 | 28.8% | 21.5% | 1.0% | **75 WATCH** | **18** |
| Applovin Corporation | `APP` | 18.9 | 18.9 | 77.8% | 20.8 | 27.6% | 26.0% | 2.6% | **75 CORE** | **10** |
| Cerebras Systems Inc. | `CBRS` | 31.9 | 23.1 | -99.3% | 53.4 | 573.6% | 213.2% | — | **0** | **71 WATCH** |
| Oracle Corporation | `ORCL` | 4.3 | 6.0 | 34.3% | 9.0 | 35.5% | 45.5% | -14.7% | **70 WATCH** | **10** |
| Micron Technology, Inc. | `MU` | 6.1 | 5.4 | 74.6% | 3.5 | 16.8% | 14.2% | 3.6% | **70 CORE** | **30** |
| XIAOMI-W | `XIAOMI` | 1.5 | 1.3 | 3.3% | 17.4 | 39.0% | 15.8% | -5.7% | **70 WATCH** | **10** |
| Adobe Inc. | `ADBE` | 3.2 | 3.3 | 36.3% | 7.8 | 12.8% | 9.1% | 11.2% | **65 WATCH** | **30** |
| Tesla, Inc. | `TSLA` | 13.6 | 13.6 | 3.4% | 165.1 | 25.3% | 14.1% | 0.4% | **30** | **63** |
| Coherent Corp. | `COHR` | 5.8 | 6.1 | 14.1% | 14.9 | 51.8% | 38.8% | -3.7% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 10.7 | 10.8 | 33.0% | 33.4 | 12.3% | 8.0% | 2.1% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 8.1 | 8.7 | 32.2% | 27.3 | 5.5% | -3.2% | 1.0% | **0** | **58** |
| Meta Platforms, Inc. | `META` | 7.0 | 7.1 | 37.8% | 18.5 | 16.3% | 22.0% | 1.0% | **57 WATCH** | **38** |
| Arm Holdings plc | `ARM` | 30.7 | 29.5 | 17.0% | 50.6 | 36.7% | 37.3% | 0.7% | **55 WATCH** | **33** |
| IREN LIMITED | `IREN` | 8.4 | 17.8 | -72.9% | 51.1 | 108.4% | 207.7% | — | **0** | **55** |
| Netflix, Inc. | `NFLX` | 5.0 | 5.1 | 31.3% | 16.1 | 5.3% | 10.6% | 10.2% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.4 | 0.4 | -14.8% | -234.5 | 96.4% | 24.6% | -45.8% | **0** | **50** |
| Palantir Technologies Inc. | `PLTR` | 62.1 | 59.6 | 45.6% | 73.3 | 50.3% | 54.5% | 0.6% | **45** | **48** |
| Bloom Energy Corporation | `BE` | 15.1 | 14.7 | 14.3% | 36.5 | 64.8% | 59.8% | -0.0% | **45** | **35** |
| SamsungElec | `SAMSUNG` | 2.0 | 1.7 | 46.1% | 2.4 | 60.3% | 39.5% | 10.0% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.4 | 6.5% | 11.3% | -53.0% | **35** | **45** |
| Dell Technologies Inc. | `DELL` | 1.2 | 1.3 | 11.2% | 10.0 | 7.6% | 22.0% | -0.2% | **30** | **45** |
| Nebius Group N.V. | `NBIS` | 12.9 | 16.3 | -18.7% | -31.7 | -3930.8% | 286.0% | -72.2% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 2.6 | 8.8 | -0.5% | -26.3 | 25.0% | 107.6% | -75.3% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 2.3 | 5.8 | -6.3% | 11.2 | 174.5% | 6.1% | -5.5% | **0** | **40** |
| Coinbase Global, Inc. | `COIN` | 5.4 | 4.4 | 0.1% | 44.4 | 1055.3% | 23.8% | 12.6% | **35** | **25** |
| SK hynix | `SKHYNIX` | 3.2 | 3.0 | 74.5% | 2.3 | 49.1% | 59.2% | — | **30** | **5** |
| Lumentum Holdings Inc. | `LITE` | 13.8 | 13.4 | 23.4% | 14.2 | 60.1% | 58.4% | 0.3% | **30** | **23** |
| SK hynix | `SKHY` | 3.2 | 3.0 | 74.5% | 2.3 | 49.1% | 59.2% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.4 | 7.2 | 33.3% | 18.5 | -23.8% | 27.4% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.5 | 3.8 | 13.1% | 23.7 | -16.5% | 15.8% | -1.2% | **0** | **30** |
| Intel Corporation | `INTC` | 5.0 | 5.1 | 10.3% | 31.5 | 20.4% | 11.9% | 0.3% | **5** | **28** |
| BitMine Immersion Technologies, | `BMNR` | 63.1 | 56.3 | -216.3% | 13.4 | 137.9% | 197.6% | -1.3% | **25** | **10** |
| Strategy Inc | `MSTR` | 61.2 | 83.1 | -1100.1% | 4.1 | 457.6% | 3.1% | -10.7% | **25** | **25** |
| Applied Optoelectronics, Inc. | `AAOI` | 4.4 | 3.9 | -6.8% | 10.7 | 383.4% | 135.1% | -40.1% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 103.0 | 79.1 | 6252.0% | 39.4 | -79.8% | 22.8% | — | **0** | **25** |
| Circle Internet Group, Inc. | `CRCL` | 4.3 | 3.4 | 11.3% | 36.1 | -1.4% | 21.8% | 2.0% | **5** | **23** |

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
