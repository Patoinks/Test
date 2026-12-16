# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-16 18:04 UTC  
**Availability scope:** user-confirmed OKX EEA Stock Futures / X-Perp  
**OKX stock/ETF markets in configured universe:** 72  
**Public companies analysed:** 55  
**SHORT CORE:** 2  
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
| 1 | Robinhood Markets, Inc. | HOOD | -1.0% | -14.8% | -7.9% | 86 | +6 | **92** | **CORE** | yes |
| 2 | NVIDIA Corporation | NVDA | 0.6% | -9.7% | -4.5% | 85 | +4 | **89** | **CORE** | yes |
| 3 | Marvell Technology, Inc. | MRVL | 3.6% | 0.4% | 2.0% | 90 | -2 | **88** | **CORE** | yes |
| 4 | Taiwan Semiconductor Manufactur | TSM | 3.6% | -3.7% | -0.1% | 88 | +0 | **88** | **CORE** | yes |
| 5 | QUALCOMM Incorporated | QCOM | 5.5% | -4.3% | 0.6% | 85 | +0 | **85** | **CORE** | yes |
| 6 | Credo Technology Group Holding  | CRDO | 4.6% | -6.4% | -0.9% | 82 | +1 | **83** | **CORE** | yes |
| 7 | Advanced Micro Devices, Inc. | AMD | 5.5% | 0.2% | 2.9% | 84 | -2 | **82** | **CORE** | yes |
| 8 | Applied Materials, Inc. | AMAT | 3.6% | -7.8% | -2.1% | 80 | +2 | **82** | **CORE** | yes |
| 9 | Sandisk Corporation | SNDK | 7.6% | -5.3% | 1.2% | 82 | -1 | **81** | **CORE** | yes |
| 10 | AXT Inc | AXT | 6.9% | -2.2% | 2.3% | 82 | -2 | **80** | **CORE** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Rocket Lab Corporation | RKLB | -10.9% | -12.5% | -11.7% | 100 | -9 | **91** | **CORE** | yes |
| 2 | Moderna, Inc. | MRNA | -1.1% | -13.6% | -7.3% | 94 | -6 | **88** | **CORE** | yes |
| 3 | Cerebras Systems Inc. | CBRS | 11.3% | 14.4% | 12.8% | 75 | +10 | **85** | **CORE** | yes |
| 4 | IonQ, Inc. | IONQ | -2.1% | -9.4% | -5.8% | 79 | -5 | **74** | **WATCH** | yes |
| 5 | AST SpaceMobile, Inc. | ASTS | -3.7% | -17.8% | -10.7% | 80 | -9 | **71** | **WATCH** | yes |
| 6 | USA Rare Earth, Inc. | USAR | -5.7% | -37.4% | -21.5% | 86 | -17 | **69** | **WATCH** | yes |
| 7 | Okta, Inc. | OKTA | -0.7% | -1.7% | -1.2% | 60 | -1 | **59** | **WATCH** | yes |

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
| 1 | Rocket Lab Corporation | `RKLB` | 100 | 0 | **100** | **WATCH** |
| 2 | Moderna, Inc. | `MRNA` | 94 | 0 | **94** | **WATCH** |
| 3 | USA Rare Earth, Inc. | `USAR` | 86 | 0 | **86** | **CORE** |
| 4 | AST SpaceMobile, Inc. | `ASTS` | 80 | 0 | **80** | **WATCH** |
| 5 | IonQ, Inc. | `IONQ` | 79 | 0 | **79** | **WATCH** |
| 6 | Cerebras Systems Inc. | `CBRS` | 75 | 0 | **75** | **WATCH** |
| 7 | Okta, Inc. | `OKTA` | 80 | 13 | **60** | **WATCH** |

## P/E Compression + Growth — LONG

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | LONG score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Marvell Technology, Inc. | `MRVL` | 96.6 | 17.9 | -81.5% | 99.5% | 80.1% | accelerating | **100** | **CORE** |
| 2 | Credo Technology Group Holding  | `CRDO` | 27.6 | 8.9 | -67.6% | 56.7% | 57.6% | decelerating | **100** | **CORE** |
| 3 | Advanced Micro Devices, Inc. | `AMD` | 93.8 | 24.9 | -73.4% | 118.2% | 83.6% | accelerating | **100** | **CORE** |
| 4 | AXT Inc | `AXT` | 70.5 | 13.3 | -81.2% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 5 | Broadcom Inc. | `AVGO` | 38.2 | 11.6 | -69.5% | 55.3% | 56.5% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 52.6 | 16.0 | -69.5% | 52.4% | 39.5% | decelerating | **100** | **CORE** |
| 7 | Oracle Corporation | `ORCL` | 16.7 | 9.9 | -40.7% | 32.7% | 44.8% | accelerating | **95** | **CORE** |
| 8 | Arm Holdings plc | `ARM` | 189.7 | 53.3 | -71.9% | 36.6% | 37.2% | accelerating | **95** | **CORE** |
| 9 | Bloom Energy Corporation | `BE` | 113.9 | 35.1 | -69.2% | 64.8% | 59.8% | decelerating | **92** | **CORE** |
| 10 | Robinhood Markets, Inc. | `HOOD` | 30.6 | 19.4 | -36.6% | 39.7% | 29.1% | accelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.2 | 36.4 | 1051.2% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Circle Internet Group, Inc. | `CRCL` | 24.1 | 32.4 | 34.6% | -1.6% | 21.8% | accelerating | **60** | **WATCH** |
| 3 | Alphabet Inc. | `GOOGL` | 13.7 | 17.1 | 24.3% | -23.8% | 27.8% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **WATCH** | 38.7 | 35.8 | -27.6% | 709.4 | 36.5% | -0.6% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **94** | **WATCH** | 34.7 | 34.7 | -80.8% | -51.6 | 11.5% | -0.7% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 102.7 | 82.9 | -984.3% | -7.1 | 739.8% | -15.4% |
| 4 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 11.3 | 10.7 | 10.0% | 46.0 | 11.1% | 2.9% |
| 5 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 62.1 | 60.7 | -393.3% | -14.6 | 241.4% | -21.3% |
| 6 | IonQ, Inc. | `IONQ-USDT-SWAP` | **79** | **WATCH** | 35.5 | 31.5 | -306.3% | -20.2 | 71.5% | -0.9% |
| 7 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **75** | **WATCH** | 39.0 | 27.2 | -99.3% | 64.9 | 213.2% | — |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 3.8 | 3.8 | 20.8% | 12.7 | 15.4% | 5.5% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.3 | 2.1 | 58.0% | 14.0 | 38.1% | 61.2% |
| 3 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **85** | **WATCH** | 11.2 | 10.9 | 45.7% | 19.4 | 29.1% | — |
| 4 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **85** | **WATCH** | 13.2 | 12.6 | 18.0% | 17.9 | 80.1% | 1.1% |
| 5 | NVIDIA Corporation | `NVDA-USDT-SWAP` | **83** | **CORE** | 8.0 | 7.8 | 66.1% | 7.2 | 71.5% | 2.7% |
| 6 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.5 | 3.1 | 72.7% | 2.5 | 22.2% | 11.2% |
| 7 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 9.1 | 9.3 | 47.1% | 17.5 | 20.8% | 0.1% |
| 8 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 5.0 | 5.2 | 16.8% | 22.7 | 21.2% | 1.0% |
| 9 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 16.0 | 14.9 | 17.8% | 24.9 | 83.6% | 1.0% |
| 10 | Applovin Corporation | `APP-USDT-SWAP` | **75** | **CORE** | 19.1 | 18.9 | 77.8% | 20.9 | 26.1% | 2.6% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Sandisk Corporation | `SNDK` | 88.49 | 233.28 | **163.6%** | 24 | USD |
| 2 | Nebius Group N.V. | `NBIS` | 87.42 | 224.95 | **157.3%** | 22 | USD |
| 3 | AST SpaceMobile, Inc. | `ASTS` | 22.14 | 55.68 | **151.5%** | 12 | USD |
| 4 | AXT Inc | `AXT` | 33.86 | 82.77 | **144.5%** | 7 | USD |
| 5 | SamsungElec | `SAMSUNG` | 174000.00 | 423777.78 | **143.6%** | 36 | KRW |
| 6 | CoreWeave, Inc. | `CRWV` | 43.93 | 106.34 | **142.1%** | 41 | USD |
| 7 | SK hynix | `SKHYNIX` | 1176000.00 | 2728306.20 | **132.0%** | 39 | KRW |
| 8 | Credo Technology Group Holding  | `CRDO` | 88.17 | 197.01 | **123.4%** | 21 | USD |
| 9 | Circle Internet Group, Inc. | `CRCL` | 39.99 | 88.34 | **120.9%** | 26 | USD |
| 10 | Coinbase Global, Inc. | `COIN` | 85.25 | 175.28 | **105.6%** | 35 | USD |
| 11 | Super Micro Computer, Inc. | `SMCI` | 22.33 | 43.60 | **95.3%** | 15 | USD |
| 12 | NVIDIA Corporation | `NVDA` | 119.94 | 232.07 | **93.5%** | 58 | USD |
| 13 | Oracle Corporation | `ORCL` | 107.84 | 208.48 | **93.3%** | 40 | USD |
| 14 | Robinhood Markets, Inc. | `HOOD` | 63.32 | 119.29 | **88.4%** | 31 | USD |
| 15 | IonQ, Inc. | `IONQ` | 29.14 | 53.46 | **83.4%** | 15 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 216.30 | 166.05 | **-23.2%** | 19 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 3.8 | 3.8 | 20.8% | 12.7 | 26.2% | 15.4% | 5.5% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 38.7 | 35.8 | -27.6% | 709.4 | 77.8% | 36.5% | -0.6% | **0** | **100 WATCH** |
| Moderna, Inc. | `MRNA` | 34.7 | 34.7 | -80.8% | -51.6 | 39.8% | 11.5% | -0.7% | **0** | **94 WATCH** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.3 | 2.1 | 58.0% | 14.0 | 33.8% | 38.1% | 61.2% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 102.7 | 82.9 | -984.3% | -7.1 | 33.8% | 739.8% | -15.4% | **0** | **86 CORE** |
| Robinhood Markets, Inc. | `HOOD` | 11.2 | 10.9 | 45.7% | 19.4 | 39.7% | 29.1% | — | **85 WATCH** | **0** |
| Marvell Technology, Inc. | `MRVL` | 13.2 | 12.6 | 18.0% | 17.9 | 99.5% | 80.1% | 1.1% | **85 WATCH** | **13** |
| NVIDIA Corporation | `NVDA` | 8.0 | 7.8 | 66.1% | 7.2 | 72.3% | 71.5% | 2.7% | **83 CORE** | **10** |
| Sandisk Corporation | `SNDK` | 3.5 | 3.1 | 72.7% | 2.5 | 24.4% | 22.2% | 11.2% | **82 CORE** | **10** |
| Okta, Inc. | `OKTA` | 11.3 | 10.7 | 10.0% | 46.0 | 11.8% | 11.1% | 2.9% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 62.1 | 60.7 | -393.3% | -14.6 | 24.2% | 241.4% | -21.3% | **0** | **80 WATCH** |
| IonQ, Inc. | `IONQ` | 35.5 | 31.5 | -306.3% | -20.2 | -41.0% | 71.5% | -0.9% | **0** | **79 WATCH** |
| Advanced Micro Devices, Inc. | `AMD` | 16.0 | 14.9 | 17.8% | 24.9 | 118.2% | 83.6% | 1.0% | **77 WATCH** | **13** |
| Corning Incorporated | `GLW` | 5.0 | 5.2 | 16.8% | 22.7 | 34.7% | 21.2% | 1.0% | **77 WATCH** | **13** |
| Microsoft Corporation | `MSFT` | 9.1 | 9.3 | 47.1% | 17.5 | 20.8% | 20.8% | 0.1% | **77 WATCH** | **3** |
| Credo Technology Group Holding  | `CRDO` | 8.9 | 8.1 | 30.6% | 8.9 | 56.7% | 57.6% | 2.0% | **75 WATCH** | **18** |
| Applied Materials, Inc. | `AMAT` | 6.9 | 6.6 | 32.9% | 12.1 | 28.3% | 21.0% | 1.0% | **75 WATCH** | **18** |
| AXT Inc | `AXT` | 13.0 | 9.9 | 19.6% | 13.3 | 116.3% | 111.5% | 0.8% | **75 WATCH** | **28** |
| Broadcom Inc. | `AVGO` | 16.0 | 16.0 | 51.7% | 11.6 | 55.3% | 56.5% | 1.9% | **75 WATCH** | **18** |
| Western Digital Corporation | `WDC` | 8.6 | 8.1 | 40.9% | 8.4 | 60.8% | 39.0% | 2.2% | **75 WATCH** | **18** |
| Applovin Corporation | `APP` | 19.1 | 18.9 | 77.8% | 20.9 | 27.8% | 26.1% | 2.6% | **75 CORE** | **10** |
| Cerebras Systems Inc. | `CBRS` | 39.0 | 27.2 | -99.3% | 64.9 | 573.6% | 213.2% | — | **0** | **75 WATCH** |
| Oracle Corporation | `ORCL` | 4.3 | 6.0 | 35.2% | 9.9 | 32.7% | 44.8% | -14.4% | **70 WATCH** | **10** |
| XIAOMI-W | `XIAOMI` | 1.5 | 1.3 | 3.3% | 17.3 | 38.7% | 15.7% | -5.7% | **70 WATCH** | **10** |
| Micron Technology, Inc. | `MU` | 6.7 | 6.0 | 74.6% | 3.8 | 16.4% | 14.4% | 3.3% | **70 CORE** | **30** |
| Tesla, Inc. | `TSLA` | 13.8 | 13.7 | 3.4% | 167.3 | 25.3% | 14.3% | 0.4% | **30** | **63** |
| Coherent Corp. | `COHR` | 6.3 | 6.6 | 14.1% | 16.0 | 52.4% | 39.5% | -3.4% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 9.9 | 10.0 | 33.0% | 30.9 | 12.4% | 8.1% | 2.2% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 7.8 | 8.4 | 32.2% | 26.3 | 5.5% | -3.2% | 1.1% | **0** | **58** |
| Meta Platforms, Inc. | `META` | 7.1 | 7.1 | 37.8% | 18.8 | 16.3% | 22.0% | 1.0% | **57 WATCH** | **38** |
| Arm Holdings plc | `ARM` | 32.3 | 30.1 | 17.0% | 53.3 | 36.6% | 37.2% | 0.6% | **55 WATCH** | **33** |
| IREN LIMITED | `IREN` | 7.1 | 16.9 | -72.9% | 43.2 | 113.0% | 211.3% | — | **0** | **55** |
| Dell Technologies Inc. | `DELL` | 1.1 | 1.2 | 11.3% | 9.1 | 7.6% | 22.1% | 2.6% | **53** | **30** |
| Netflix, Inc. | `NFLX` | 4.9 | 5.0 | 31.3% | 15.8 | 4.8% | 10.6% | 10.5% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.5 | 0.4 | -14.8% | -272.1 | 96.4% | 24.9% | -39.5% | **0** | **50** |
| Palantir Technologies Inc. | `PLTR` | 59.5 | 57.4 | 45.6% | 70.8 | 50.3% | 54.5% | 0.6% | **45** | **48** |
| Bloom Energy Corporation | `BE` | 14.5 | 13.8 | 14.3% | 35.1 | 64.8% | 59.8% | -0.0% | **45** | **35** |
| Adobe Inc. | `ADBE` | 2.9 | 2.9 | 35.4% | 6.5 | 9.9% | 5.0% | — | **45** | **30** |
| SamsungElec | `SAMSUNG` | 1.9 | 1.6 | 46.1% | 2.3 | 59.1% | 38.6% | 10.4% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.2 | 6.5% | 11.3% | -55.6% | **35** | **45** |
| Coinbase Global, Inc. | `COIN` | 4.1 | 4.0 | 0.1% | 34.2 | 945.9% | 23.5% | 16.3% | **40** | **5** |
| Nebius Group N.V. | `NBIS` | 11.7 | 15.4 | -18.7% | -30.1 | -3930.8% | 286.0% | -79.6% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 2.5 | 8.6 | -0.5% | -27.4 | 30.1% | 107.7% | -79.4% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 2.6 | 6.1 | -6.3% | 12.8 | 174.5% | 5.9% | -4.8% | **0** | **40** |
| SK hynix | `SKHYNIX` | 3.1 | 2.7 | 74.5% | 2.2 | 47.7% | 57.9% | — | **30** | **5** |
| Lumentum Holdings Inc. | `LITE` | 14.8 | 14.0 | 23.4% | 15.2 | 60.2% | 58.6% | 0.3% | **30** | **23** |
| SK hynix | `SKHY` | 3.1 | 2.7 | 74.5% | 2.2 | 47.7% | 57.9% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 6.9 | 6.6 | 33.3% | 17.1 | -23.8% | 27.8% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.4 | 3.6 | 13.1% | 22.8 | -16.5% | 15.8% | -1.3% | **0** | **30** |
| Intel Corporation | `INTC` | 4.6 | 4.8 | 10.3% | 29.0 | 20.8% | 12.0% | 0.3% | **12** | **28** |
| Strategy Inc | `MSTR` | 46.0 | 76.6 | -1100.1% | 3.0 | 457.6% | 3.1% | -14.2% | **25** | **25** |
| BitMine Immersion Technologies, | `BMNR` | 51.7 | 52.3 | -216.3% | 11.0 | 137.9% | 197.6% | -1.6% | **25** | **10** |
| Applied Optoelectronics, Inc. | `AAOI` | 3.8 | 3.5 | -6.8% | 9.1 | 398.5% | 137.8% | -45.6% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 95.1 | 85.4 | 6252.0% | 36.4 | -79.8% | 22.8% | — | **0** | **25** |
| Circle Internet Group, Inc. | `CRCL` | 3.4 | 2.9 | 11.3% | 32.4 | -1.6% | 21.8% | 2.6% | **13** | **15** |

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
