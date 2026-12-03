# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-03 19:38 UTC  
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
| 1 | NVIDIA Corporation | NVDA | -1.6% | 0.0% | -0.8% | 85 | +1 | **86** | **CORE** | yes |
| 2 | QUALCOMM Incorporated | QCOM | -0.2% | -1.4% | -0.8% | 85 | +1 | **86** | **CORE** | yes |
| 3 | Taiwan Semiconductor Manufactur | TSM | 1.3% | 9.6% | 5.5% | 88 | -4 | **84** | **CORE** | yes |
| 4 | Credo Technology Group Holding  | CRDO | -0.8% | 5.0% | 2.1% | 82 | -2 | **80** | **CORE** | yes |
| 5 | Applovin Corporation | APP | -5.2% | 5.6% | 0.2% | 79 | +0 | **79** | **CORE** | yes |
| 6 | Microsoft Corporation | MSFT | -1.9% | -4.5% | -3.2% | 76 | +3 | **79** | **CORE** | yes |
| 7 | Marvell Technology, Inc. | MRVL | 5.3% | 23.8% | 14.5% | 90 | -12 | **78** | **CORE** | yes |
| 8 | Robinhood Markets, Inc. | HOOD | -3.7% | 10.4% | 3.3% | 80 | -3 | **77** | **CORE** | yes |
| 9 | Broadcom Inc. | AVGO | 0.7% | 13.9% | 7.3% | 82 | -6 | **76** | **CORE** | yes |
| 10 | Oracle Corporation | ORCL | 0.6% | 3.8% | 2.2% | 78 | -2 | **76** | **CORE** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Rocket Lab Corporation | RKLB | 3.0% | 28.2% | 15.6% | 100 | +12 | **100** | **CORE** | yes |
| 2 | Moderna, Inc. | MRNA | -3.5% | 10.4% | 3.5% | 97 | +3 | **100** | **CORE** | yes |
| 3 | IonQ, Inc. | IONQ | 19.5% | 46.2% | 32.8% | 82 | +20 | **100** | **CORE** | yes |
| 4 | Cerebras Systems Inc. | CBRS | 5.4% | 43.8% | 24.6% | 82 | +20 | **100** | **CORE** | yes |
| 5 | USA Rare Earth, Inc. | USAR | -3.7% | 18.9% | 7.6% | 86 | +6 | **92** | **CORE** | yes |
| 6 | AST SpaceMobile, Inc. | ASTS | 1.7% | 17.7% | 9.7% | 80 | +8 | **88** | **CORE** | yes |
| 7 | Okta, Inc. | OKTA | 11.7% | 16.5% | 14.1% | 61 | +11 | **72** | **WATCH** | yes |
| 8 | IREN LIMITED | IREN | 0.1% | 26.7% | 13.4% | 55 | +11 | **66** | **WATCH** | yes |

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
| 8 | Broadcom Inc. | `AVGO` | 75 | 100 | **82** | **CORE** |
| 9 | AXT Inc | `AXT` | 75 | 100 | **82** | **CORE** |
| 10 | Robinhood Markets, Inc. | `HOOD` | 77 | 86 | **80** | **CORE** |

## Combined model — SHORT

Weighted score: **70% fundamental + 30% P/E trend**.

| Rank | Company | OKX | Fundamental SHORT | P/E trend SHORT | Combined | Signal |
|---:|---|---|---:|---:|---:|---|
| 1 | Rocket Lab Corporation | `RKLB` | 100 | 0 | **100** | **CORE** |
| 2 | Moderna, Inc. | `MRNA` | 97 | 0 | **97** | **CORE** |
| 3 | USA Rare Earth, Inc. | `USAR` | 86 | 0 | **86** | **CORE** |
| 4 | Cerebras Systems Inc. | `CBRS` | 82 | 0 | **82** | **WATCH** |
| 5 | IonQ, Inc. | `IONQ` | 82 | 0 | **82** | **WATCH** |
| 6 | AST SpaceMobile, Inc. | `ASTS` | 80 | 0 | **80** | **WATCH** |
| 7 | Okta, Inc. | `OKTA` | 80 | 18 | **61** | **WATCH** |

## P/E Compression + Growth — LONG

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | LONG score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Credo Technology Group Holding  | `CRDO` | 35.3 | 11.3 | -68.0% | 56.7% | 58.1% | decelerating | **100** | **CORE** |
| 2 | Marvell Technology, Inc. | `MRVL` | 50.3 | 18.5 | -63.2% | 99.7% | 80.3% | accelerating | **100** | **CORE** |
| 3 | Broadcom Inc. | `AVGO` | 43.8 | 17.7 | -59.5% | 65.4% | 64.5% | decelerating | **100** | **CORE** |
| 4 | Advanced Micro Devices, Inc. | `AMD` | 103.3 | 27.5 | -73.4% | 117.7% | 83.3% | accelerating | **100** | **CORE** |
| 5 | AXT Inc | `AXT` | 84.2 | 16.2 | -80.8% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 56.2 | 17.2 | -69.3% | 51.8% | 38.8% | decelerating | **100** | **CORE** |
| 7 | Oracle Corporation | `ORCL` | 16.9 | 9.8 | -42.3% | 35.7% | 45.7% | accelerating | **95** | **CORE** |
| 8 | Arm Holdings plc | `ARM` | 193.3 | 57.5 | -70.3% | 36.5% | 37.3% | accelerating | **95** | **CORE** |
| 9 | Bloom Energy Corporation | `BE` | 130.0 | 42.7 | -67.1% | 64.8% | 59.8% | decelerating | **92** | **CORE** |
| 10 | NVIDIA Corporation | `NVDA` | 16.0 | 9.0 | -43.9% | 72.0% | 71.1% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.2 | 37.0 | 1051.2% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Alphabet Inc. | `GOOGL` | 15.1 | 18.9 | 25.1% | -23.8% | 27.4% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 46.0 | 36.9 | -27.6% | 842.3 | 36.5% | -0.5% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **97** | **CORE** | 39.1 | 40.1 | -80.8% | -58.2 | 11.3% | -0.6% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 181.9 | 163.1 | -984.3% | -37.3 | 812.5% | -8.7% |
| 4 | IonQ, Inc. | `IONQ-USDT-SWAP` | **82** | **WATCH** | 41.9 | 30.4 | -306.3% | -24.2 | 71.2% | -0.8% |
| 5 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **82** | **WATCH** | 41.5 | 31.5 | -99.3% | 69.4 | 214.4% | — |
| 6 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 13.0 | 10.9 | 10.0% | 53.6 | 11.1% | 2.5% |
| 7 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 85.9 | 75.7 | -393.3% | -19.0 | 241.4% | -15.4% |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 4.1 | 4.3 | 20.8% | 13.7 | 15.4% | 5.1% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.4 | 2.5 | 58.0% | 16.0 | 38.1% | 53.6% |
| 3 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **85** | **WATCH** | 13.8 | 13.0 | 18.0% | 18.5 | 80.3% | 1.1% |
| 4 | Applovin Corporation | `APP-USDT-SWAP` | **83** | **CORE** | 17.4 | 18.4 | 77.8% | 19.1 | 25.7% | 2.8% |
| 5 | NVIDIA Corporation | `NVDA-USDT-SWAP` | **83** | **CORE** | 10.0 | 9.9 | 66.1% | 9.0 | 71.1% | 2.8% |
| 6 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.9 | 3.4 | 72.7% | 2.8 | 22.7% | 9.9% |
| 7 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 10.0 | 10.4 | 47.1% | 19.3 | 20.8% | 0.1% |
| 8 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 5.9 | 6.0 | 16.8% | 26.5 | 21.2% | 0.8% |
| 9 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **77** | **WATCH** | 12.9 | 12.9 | 45.7% | 21.3 | 29.4% | — |
| 10 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 17.6 | 16.4 | 17.8% | 27.5 | 83.3% | 0.9% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 7.58 | 22.50 | **196.6%** | 4 | USD |
| 2 | Applied Optoelectronics, Inc. | `AAOI` | 44.02 | 109.00 | **147.6%** | 5 | USD |
| 3 | Sandisk Corporation | `SNDK` | 99.87 | 236.00 | **136.3%** | 24 | USD |
| 4 | SamsungElec | `SAMSUNG` | 201000.00 | 444472.22 | **121.1%** | 36 | KRW |
| 5 | Oracle Corporation | `ORCL` | 107.83 | 236.18 | **119.0%** | 40 | USD |
| 6 | SK hynix | `SKHYNIX` | 1337000.00 | 2852024.20 | **113.3%** | 39 | KRW |
| 7 | Circle Internet Group, Inc. | `CRCL` | 45.13 | 94.68 | **109.8%** | 26 | USD |
| 8 | CoreWeave, Inc. | `CRWV` | 55.00 | 112.67 | **104.8%** | 39 | USD |
| 9 | AXT Inc | `AXT` | 41.28 | 82.77 | **100.5%** | 7 | USD |
| 10 | Micron Technology, Inc. | `MU` | 755.92 | 1499.69 | **98.4%** | 45 | USD |
| 11 | Nebius Group N.V. | `NBIS` | 114.91 | 226.62 | **97.2%** | 21 | USD |
| 12 | SOFTBANK GROUP CORP | `SOFTBANK` | 3409.00 | 6667.36 | **95.6%** | 18 | JPY |
| 13 | Coinbase Global, Inc. | `COIN` | 96.15 | 187.74 | **95.3%** | 36 | USD |
| 14 | Credo Technology Group Holding  | `CRDO` | 112.14 | 213.10 | **90.0%** | 19 | USD |
| 15 | AST SpaceMobile, Inc. | `ASTS` | 30.64 | 55.68 | **81.8%** | 12 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 243.83 | 163.74 | **-32.8%** | 19 | USD |
| 2 | Okta, Inc. | `OKTA` | 235.05 | 224.83 | **-4.3%** | 42 | USD |
| 3 | Tesla, Inc. | `TSLA` | 425.11 | 421.98 | **-0.7%** | 41 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 4.1 | 4.3 | 20.8% | 13.7 | 26.6% | 15.4% | 5.1% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 46.0 | 36.9 | -27.6% | 842.3 | 77.8% | 36.5% | -0.5% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 39.1 | 40.1 | -80.8% | -58.2 | 39.0% | 11.3% | -0.6% | **0** | **97 CORE** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.4 | 2.5 | 58.0% | 16.0 | 33.8% | 38.1% | 53.6% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 181.9 | 163.1 | -984.3% | -37.3 | 77.7% | 812.5% | -8.7% | **0** | **86 CORE** |
| Marvell Technology, Inc. | `MRVL` | 13.8 | 13.0 | 18.0% | 18.5 | 99.7% | 80.3% | 1.1% | **85 WATCH** | **13** |
| NVIDIA Corporation | `NVDA` | 10.0 | 9.9 | 66.1% | 9.0 | 72.0% | 71.1% | 2.8% | **83 CORE** | **10** |
| Applovin Corporation | `APP` | 17.4 | 18.4 | 77.8% | 19.1 | 27.4% | 25.7% | 2.8% | **83 CORE** | **10** |
| Sandisk Corporation | `SNDK` | 3.9 | 3.4 | 72.7% | 2.8 | 24.9% | 22.7% | 9.9% | **82 CORE** | **10** |
| Cerebras Systems Inc. | `CBRS` | 41.5 | 31.5 | -99.3% | 69.4 | 543.0% | 214.4% | — | **0** | **82 WATCH** |
| IonQ, Inc. | `IONQ` | 41.9 | 30.4 | -306.3% | -24.2 | -41.0% | 71.2% | -0.8% | **0** | **82 WATCH** |
| Okta, Inc. | `OKTA` | 13.0 | 10.9 | 10.0% | 53.6 | 11.8% | 11.1% | 2.5% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 85.9 | 75.7 | -393.3% | -19.0 | 24.2% | 241.4% | -15.4% | **0** | **80 WATCH** |
| Microsoft Corporation | `MSFT` | 10.0 | 10.4 | 47.1% | 19.3 | 20.8% | 20.8% | 0.1% | **77 WATCH** | **3** |
| Robinhood Markets, Inc. | `HOOD` | 12.9 | 12.9 | 45.7% | 21.3 | 39.9% | 29.4% | — | **77 WATCH** | **0** |
| Advanced Micro Devices, Inc. | `AMD` | 17.6 | 16.4 | 17.8% | 27.5 | 117.7% | 83.3% | 0.9% | **77 WATCH** | **13** |
| Corning Incorporated | `GLW` | 5.9 | 6.0 | 16.8% | 26.5 | 34.8% | 21.2% | 0.8% | **77 WATCH** | **13** |
| Credo Technology Group Holding  | `CRDO` | 11.3 | 11.0 | 30.6% | 11.3 | 56.7% | 58.1% | — | **75 WATCH** | **10** |
| Broadcom Inc. | `AVGO` | 18.4 | 18.6 | 48.8% | 17.7 | 65.4% | 64.5% | 1.9% | **75 WATCH** | **28** |
| Applied Materials, Inc. | `AMAT` | 7.9 | 7.5 | 32.9% | 13.8 | 28.4% | 21.1% | 0.9% | **75 WATCH** | **18** |
| AXT Inc | `AXT` | 15.9 | 12.4 | 19.6% | 16.2 | 116.3% | 111.5% | 0.7% | **75 WATCH** | **28** |
| Western Digital Corporation | `WDC` | 8.6 | 8.3 | 40.9% | 8.4 | 60.8% | 39.1% | 2.2% | **75 WATCH** | **18** |
| Oracle Corporation | `ORCL` | 4.7 | 6.4 | 34.3% | 9.8 | 35.7% | 45.7% | -13.6% | **70 WATCH** | **10** |
| XIAOMI-W | `XIAOMI` | 1.5 | 1.3 | 3.3% | 17.2 | 39.0% | 15.8% | -5.7% | **70 WATCH** | **10** |
| Micron Technology, Inc. | `MU` | 6.4 | 5.8 | 74.6% | 3.7 | 16.8% | 14.7% | 3.4% | **70 CORE** | **30** |
| Adobe Inc. | `ADBE` | 3.3 | 3.4 | 36.3% | 8.0 | 12.4% | 9.1% | 11.0% | **65 WATCH** | **30** |
| Tesla, Inc. | `TSLA` | 16.2 | 15.9 | 3.4% | 196.5 | 25.2% | 14.1% | 0.3% | **30** | **63** |
| Coherent Corp. | `COHR` | 6.8 | 6.9 | 14.1% | 17.2 | 51.8% | 38.8% | -3.2% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 10.5 | 10.7 | 33.0% | 32.7 | 12.4% | 8.1% | 2.1% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 8.0 | 8.5 | 32.2% | 26.9 | 5.5% | -3.0% | 1.1% | **0** | **58** |
| Meta Platforms, Inc. | `META` | 6.7 | 7.0 | 37.8% | 17.6 | 16.5% | 21.9% | 1.0% | **57 WATCH** | **38** |
| Bloom Energy Corporation | `BE` | 17.7 | 17.5 | 14.3% | 42.7 | 64.8% | 59.8% | -0.0% | **40** | **55** |
| IREN LIMITED | `IREN` | 9.9 | 19.6 | -72.9% | 60.3 | 116.3% | 205.3% | — | **0** | **55** |
| Netflix, Inc. | `NFLX` | 4.9 | 5.2 | 31.3% | 15.6 | 5.4% | 10.7% | 10.6% | **35** | **50** |
| Nebius Group N.V. | `NBIS` | 15.4 | 17.6 | -18.7% | -37.7 | -3930.8% | 290.1% | -60.6% | **0** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.5 | 0.4 | -14.8% | -10.6 | 96.4% | 24.6% | -43.8% | **0** | **50** |
| Palantir Technologies Inc. | `PLTR` | 60.4 | 59.4 | 45.6% | 71.2 | 50.3% | 54.5% | 0.6% | **45** | **48** |
| SamsungElec | `SAMSUNG` | 2.2 | 1.9 | 46.1% | 2.6 | 61.4% | 40.6% | 9.0% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.7 | 6.5% | 11.3% | -47.9% | **35** | **45** |
| Dell Technologies Inc. | `DELL` | 1.3 | 1.4 | 11.2% | 11.0 | 7.6% | 21.8% | -0.2% | **30** | **45** |
| Arm Holdings plc | `ARM` | 34.8 | 33.5 | 17.0% | 57.5 | 36.5% | 37.3% | 0.6% | **43** | **33** |
| Circle Internet Group, Inc. | `CRCL` | 3.8 | 3.7 | 11.3% | 31.8 | 3.5% | 24.1% | 2.3% | **20** | **43** |
| Coinbase Global, Inc. | `COIN` | 4.7 | 4.9 | 0.1% | 37.7 | 1094.3% | 25.0% | 14.5% | **40** | **5** |
| CoreWeave, Inc. | `CRWV` | 3.1 | 9.2 | -0.5% | -30.5 | 25.0% | 107.0% | -64.2% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 2.3 | 5.9 | -6.3% | 11.5 | 175.4% | 5.8% | -5.3% | **0** | **40** |
| Lumentum Holdings Inc. | `LITE` | 15.0 | 14.1 | 23.4% | 15.5 | 60.1% | 58.4% | 0.3% | **20** | **33** |
| SK hynix | `SKHYNIX` | 3.5 | 3.2 | 74.5% | 2.5 | 49.9% | 60.2% | — | **30** | **5** |
| SK hynix | `SKHY` | 3.5 | 3.2 | 74.5% | 2.5 | 49.9% | 60.2% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.6 | 7.4 | 33.3% | 18.9 | -23.8% | 27.4% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.5 | 3.8 | 13.1% | 23.7 | -16.6% | 15.8% | -1.2% | **0** | **30** |
| Intel Corporation | `INTC` | 5.5 | 5.6 | 10.3% | 34.7 | 20.4% | 11.9% | 0.2% | **5** | **28** |
| BitMine Immersion Technologies, | `BMNR` | 65.7 | 68.3 | -216.3% | 13.9 | 137.9% | 197.6% | -1.2% | **25** | **10** |
| Strategy Inc | `MSTR` | 60.1 | 99.8 | -1100.1% | 4.1 | 457.6% | 3.1% | -10.9% | **25** | **25** |
| Applied Optoelectronics, Inc. | `AAOI` | 5.3 | 4.9 | -6.8% | 13.1 | 383.4% | 135.1% | -32.8% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 96.8 | 90.6 | 6252.0% | 37.0 | -79.8% | 22.8% | — | **0** | **25** |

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
