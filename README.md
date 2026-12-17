# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-17 19:47 UTC  
**Availability scope:** user-confirmed OKX EEA Stock Futures / X-Perp  
**OKX stock/ETF markets in configured universe:** 72  
**Public companies analysed:** 55  
**SHORT CORE:** 4  
**LONG CORE:** 5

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
| 1 | Taiwan Semiconductor Manufactur | TSM | 6.5% | 9.5% | 8.0% | 88 | -6 | **82** | **CORE** | yes |
| 2 | QUALCOMM Incorporated | QCOM | 5.6% | 9.3% | 7.4% | 85 | -6 | **79** | **CORE** | yes |
| 3 | Sandisk Corporation | SNDK | 5.3% | 13.4% | 9.3% | 82 | -7 | **75** | **CORE** | yes |
| 4 | Robinhood Markets, Inc. | HOOD | 10.5% | 3.2% | 6.8% | 80 | -5 | **75** | **CORE** | yes |
| 5 | Microsoft Corporation | MSFT | 4.1% | -0.5% | 1.8% | 76 | -1 | **75** | **CORE** | yes |
| 6 | Corning Incorporated | GLW | 5.6% | 10.3% | 7.9% | 80 | -6 | **74** | **WATCH** | yes |
| 7 | AXT Inc | AXT | 7.4% | 15.9% | 11.6% | 82 | -9 | **73** | **WATCH** | yes |
| 8 | Marvell Technology, Inc. | MRVL | 9.6% | 20.2% | 14.9% | 84 | -12 | **72** | **WATCH** | yes |
| 9 | Broadcom Inc. | AVGO | 6.7% | 19.3% | 13.0% | 82 | -10 | **72** | **WATCH** | yes |
| 10 | NVIDIA Corporation | NVDA | 11.9% | 9.8% | 10.8% | 80 | -9 | **71** | **WATCH** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Rocket Lab Corporation | RKLB | 3.7% | -1.5% | 1.1% | 100 | +1 | **100** | **CORE** | yes |
| 2 | Moderna, Inc. | MRNA | 13.6% | 5.1% | 9.4% | 97 | +8 | **100** | **CORE** | yes |
| 3 | Cerebras Systems Inc. | CBRS | 9.9% | 39.3% | 24.6% | 82 | +20 | **100** | **CORE** | yes |
| 4 | AST SpaceMobile, Inc. | ASTS | 11.9% | 3.3% | 7.6% | 80 | +6 | **86** | **CORE** | yes |
| 5 | IonQ, Inc. | IONQ | 7.7% | 7.5% | 7.6% | 79 | +6 | **85** | **CORE** | yes |
| 6 | USA Rare Earth, Inc. | USAR | 12.0% | -23.3% | -5.6% | 86 | -5 | **81** | **CORE** | yes |
| 7 | Okta, Inc. | OKTA | 2.1% | 9.0% | 5.5% | 60 | +4 | **64** | **WATCH** | yes |
| 8 | IREN LIMITED | IREN | 9.1% | -2.4% | 3.3% | 55 | +3 | **58** | **WATCH** | yes |

## Combined model — LONG

Weighted score: **70% fundamental + 30% P/E trend**.

| Rank | Company | OKX | Fundamental LONG | P/E trend LONG | Combined | Signal |
|---:|---|---|---:|---:|---:|---|
| 1 | Taiwan Semiconductor Manufactur | `TSM` | 90 | 85 | **88** | **CORE** |
| 2 | QUALCOMM Incorporated | `QCOM` | 100 | 50 | **85** | **CORE** |
| 3 | Marvell Technology, Inc. | `MRVL` | 77 | 100 | **84** | **CORE** |
| 4 | Advanced Micro Devices, Inc. | `AMD` | 77 | 100 | **84** | **CORE** |
| 5 | Sandisk Corporation | `SNDK` | 82 | 82 | **82** | **CORE** |
| 6 | AXT Inc | `AXT` | 75 | 100 | **82** | **CORE** |
| 7 | Broadcom Inc. | `AVGO` | 75 | 100 | **82** | **CORE** |
| 8 | Credo Technology Group Holding  | `CRDO` | 75 | 100 | **82** | **CORE** |
| 9 | Robinhood Markets, Inc. | `HOOD` | 77 | 86 | **80** | **CORE** |
| 10 | Corning Incorporated | `GLW` | 77 | 86 | **80** | **CORE** |

## Combined model — SHORT

Weighted score: **70% fundamental + 30% P/E trend**.

| Rank | Company | OKX | Fundamental SHORT | P/E trend SHORT | Combined | Signal |
|---:|---|---|---:|---:|---:|---|
| 1 | Rocket Lab Corporation | `RKLB` | 100 | 0 | **100** | **CORE** |
| 2 | Moderna, Inc. | `MRNA` | 97 | 0 | **97** | **CORE** |
| 3 | USA Rare Earth, Inc. | `USAR` | 86 | 0 | **86** | **CORE** |
| 4 | Cerebras Systems Inc. | `CBRS` | 82 | 0 | **82** | **WATCH** |
| 5 | AST SpaceMobile, Inc. | `ASTS` | 80 | 0 | **80** | **WATCH** |
| 6 | IonQ, Inc. | `IONQ` | 79 | 0 | **79** | **WATCH** |
| 7 | Okta, Inc. | `OKTA` | 80 | 13 | **60** | **WATCH** |

## P/E Compression + Growth — LONG

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | LONG score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | AXT Inc | `AXT` | 77.3 | 14.9 | -80.8% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 2 | Broadcom Inc. | `AVGO` | 41.1 | 12.5 | -69.5% | 55.3% | 56.5% | decelerating | **100** | **CORE** |
| 3 | Marvell Technology, Inc. | `MRVL` | 109.0 | 20.2 | -81.5% | 99.5% | 80.1% | accelerating | **100** | **CORE** |
| 4 | Advanced Micro Devices, Inc. | `AMD` | 107.3 | 28.5 | -73.4% | 118.2% | 83.6% | accelerating | **100** | **CORE** |
| 5 | Credo Technology Group Holding  | `CRDO` | 33.3 | 10.7 | -67.8% | 56.7% | 57.6% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 59.2 | 18.1 | -69.4% | 52.4% | 39.5% | decelerating | **100** | **CORE** |
| 7 | Oracle Corporation | `ORCL` | 20.6 | 11.1 | -46.0% | 32.3% | 44.8% | accelerating | **95** | **CORE** |
| 8 | Arm Holdings plc | `ARM` | 217.5 | 61.2 | -71.9% | 36.6% | 37.2% | accelerating | **95** | **CORE** |
| 9 | Bloom Energy Corporation | `BE` | 129.2 | 39.8 | -69.2% | 64.8% | 59.8% | decelerating | **92** | **CORE** |
| 10 | NVIDIA Corporation | `NVDA` | 14.8 | 8.3 | -44.0% | 72.3% | 71.5% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.4 | 39.2 | 1051.2% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Circle Internet Group, Inc. | `CRCL` | 26.7 | 36.0 | 34.6% | -1.6% | 21.8% | accelerating | **60** | **WATCH** |
| 3 | Alphabet Inc. | `GOOGL` | 14.6 | 18.2 | 24.3% | -23.8% | 27.8% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 42.6 | 33.5 | -27.6% | 779.6 | 36.5% | -0.6% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **97** | **CORE** | 40.2 | 35.0 | -80.8% | -59.9 | 11.5% | -0.6% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 116.0 | 77.6 | -984.3% | -8.0 | 739.8% | -13.6% |
| 4 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **82** | **WATCH** | 45.1 | 33.2 | -99.3% | 75.0 | 213.4% | — |
| 5 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 11.8 | 10.9 | 10.0% | 48.0 | 11.1% | 2.8% |
| 6 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 72.2 | 60.7 | -393.3% | -17.0 | 241.4% | -18.3% |
| 7 | IonQ, Inc. | `IONQ-USDT-SWAP` | **79** | **WATCH** | 39.3 | 31.8 | -306.3% | -22.4 | 71.5% | -0.8% |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 4.1 | 4.1 | 20.8% | 13.7 | 15.4% | 5.1% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.4 | 2.2 | 58.0% | 15.2 | 38.1% | 56.6% |
| 3 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.8 | 3.4 | 72.7% | 2.7 | 22.6% | 10.2% |
| 4 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 9.4 | 9.3 | 47.1% | 18.1 | 20.8% | 0.1% |
| 5 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 5.4 | 5.5 | 16.8% | 24.5 | 21.2% | 0.9% |
| 6 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **77** | **WATCH** | 12.6 | 11.0 | 45.7% | 21.9 | 28.8% | — |
| 7 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 18.3 | 16.3 | 17.8% | 28.5 | 83.6% | 0.9% |
| 8 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **77** | **WATCH** | 14.9 | 13.4 | 18.0% | 20.2 | 80.1% | 1.0% |
| 9 | Applovin Corporation | `APP-USDT-SWAP` | **75** | **CORE** | 19.5 | 19.6 | 77.8% | 21.3 | 26.1% | 2.5% |
| 10 | Applied Materials, Inc. | `AMAT-USDT-SWAP` | **75** | **WATCH** | 7.4 | 6.9 | 32.9% | 13.0 | 20.7% | 0.9% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 8.03 | 22.50 | **180.2%** | 4 | USD |
| 2 | Applied Optoelectronics, Inc. | `AAOI` | 37.04 | 97.00 | **161.9%** | 6 | USD |
| 3 | SamsungElec | `SAMSUNG` | 179000.00 | 422388.88 | **136.0%** | 36 | KRW |
| 4 | Sandisk Corporation | `SNDK` | 96.86 | 223.07 | **130.3%** | 24 | USD |
| 5 | SK hynix | `SKHYNIX` | 1224000.00 | 2719844.80 | **122.2%** | 39 | KRW |
| 6 | AXT Inc | `AXT` | 37.86 | 82.77 | **118.6%** | 7 | USD |
| 7 | AST SpaceMobile, Inc. | `ASTS` | 25.75 | 55.68 | **116.2%** | 12 | USD |
| 8 | Nebius Group N.V. | `NBIS` | 102.79 | 220.86 | **114.9%** | 22 | USD |
| 9 | CoreWeave, Inc. | `CRWV` | 51.79 | 106.10 | **104.9%** | 41 | USD |
| 10 | Circle Internet Group, Inc. | `CRCL` | 44.34 | 88.34 | **99.2%** | 26 | USD |
| 11 | Coinbase Global, Inc. | `COIN` | 92.42 | 175.28 | **89.6%** | 35 | USD |
| 12 | Credo Technology Group Holding  | `CRDO` | 106.02 | 197.01 | **85.8%** | 21 | USD |
| 13 | Super Micro Computer, Inc. | `SMCI` | 25.15 | 43.60 | **73.3%** | 15 | USD |
| 14 | Oracle Corporation | `ORCL` | 120.94 | 204.36 | **69.0%** | 40 | USD |
| 15 | NVIDIA Corporation | `NVDA` | 137.91 | 232.07 | **68.3%** | 58 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 250.94 | 158.33 | **-36.9%** | 18 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 4.1 | 4.1 | 20.8% | 13.7 | 26.2% | 15.4% | 5.1% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 42.6 | 33.5 | -27.6% | 779.6 | 77.8% | 36.5% | -0.6% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 40.2 | 35.0 | -80.8% | -59.9 | 39.8% | 11.5% | -0.6% | **0** | **97 CORE** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.4 | 2.2 | 58.0% | 15.2 | 33.8% | 38.1% | 56.6% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 116.0 | 77.6 | -984.3% | -8.0 | 33.8% | 739.8% | -13.6% | **0** | **86 CORE** |
| Sandisk Corporation | `SNDK` | 3.8 | 3.4 | 72.7% | 2.7 | 24.9% | 22.6% | 10.2% | **82 CORE** | **10** |
| Cerebras Systems Inc. | `CBRS` | 45.1 | 33.2 | -99.3% | 75.0 | 589.0% | 213.4% | — | **0** | **82 WATCH** |
| Okta, Inc. | `OKTA` | 11.8 | 10.9 | 10.0% | 48.0 | 11.8% | 11.1% | 2.8% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 72.2 | 60.7 | -393.3% | -17.0 | 24.2% | 241.4% | -18.3% | **0** | **80 WATCH** |
| IonQ, Inc. | `IONQ` | 39.3 | 31.8 | -306.3% | -22.4 | -40.1% | 71.5% | -0.8% | **0** | **79 WATCH** |
| Robinhood Markets, Inc. | `HOOD` | 12.6 | 11.0 | 45.7% | 21.9 | 39.4% | 28.8% | — | **77 WATCH** | **0** |
| Microsoft Corporation | `MSFT` | 9.4 | 9.3 | 47.1% | 18.1 | 20.8% | 20.8% | 0.1% | **77 WATCH** | **3** |
| Corning Incorporated | `GLW` | 5.4 | 5.5 | 16.8% | 24.5 | 34.7% | 21.2% | 0.9% | **77 WATCH** | **13** |
| Marvell Technology, Inc. | `MRVL` | 14.9 | 13.4 | 18.0% | 20.2 | 99.5% | 80.1% | 1.0% | **77 WATCH** | **13** |
| Advanced Micro Devices, Inc. | `AMD` | 18.3 | 16.3 | 17.8% | 28.5 | 118.2% | 83.6% | 0.9% | **77 WATCH** | **13** |
| AXT Inc | `AXT` | 14.6 | 11.2 | 19.6% | 14.9 | 116.3% | 111.5% | 0.7% | **75 WATCH** | **28** |
| Broadcom Inc. | `AVGO` | 17.2 | 16.4 | 51.7% | 12.5 | 55.3% | 56.5% | 1.8% | **75 WATCH** | **28** |
| NVIDIA Corporation | `NVDA` | 9.1 | 8.1 | 66.1% | 8.3 | 72.3% | 71.5% | 2.3% | **75 WATCH** | **18** |
| Applovin Corporation | `APP` | 19.5 | 19.6 | 77.8% | 21.3 | 27.8% | 26.1% | 2.5% | **75 CORE** | **10** |
| Applied Materials, Inc. | `AMAT` | 7.4 | 6.9 | 32.9% | 13.0 | 27.9% | 20.7% | 0.9% | **75 WATCH** | **18** |
| Credo Technology Group Holding  | `CRDO` | 10.8 | 8.9 | 30.6% | 10.7 | 56.7% | 57.6% | 1.7% | **75 WATCH** | **18** |
| Western Digital Corporation | `WDC` | 9.9 | 9.0 | 40.9% | 9.6 | 60.8% | 39.0% | 1.9% | **75 WATCH** | **18** |
| XIAOMI-W | `XIAOMI` | 1.4 | 1.3 | 3.3% | 16.9 | 38.7% | 15.7% | -5.8% | **70 WATCH** | **10** |
| Oracle Corporation | `ORCL` | 4.9 | 6.6 | 35.3% | 11.1 | 32.3% | 44.8% | -14.2% | **70 WATCH** | **10** |
| Micron Technology, Inc. | `MU` | 7.2 | 6.5 | 74.6% | 4.1 | 16.4% | 14.4% | 3.1% | **70 CORE** | **30** |
| Tesla, Inc. | `TSLA` | 14.3 | 13.6 | 3.4% | 172.8 | 25.3% | 14.3% | 0.4% | **30** | **63** |
| Coherent Corp. | `COHR` | 7.1 | 6.8 | 14.1% | 18.1 | 52.4% | 39.5% | -3.0% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 10.0 | 10.0 | 33.0% | 31.1 | 12.4% | 8.1% | 2.2% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 7.8 | 8.4 | 32.2% | 26.3 | 5.4% | -3.3% | 1.1% | **0** | **58** |
| Meta Platforms, Inc. | `META` | 7.5 | 7.3 | 37.8% | 19.8 | 16.3% | 22.0% | 0.9% | **57 WATCH** | **38** |
| IREN LIMITED | `IREN` | 8.2 | 17.1 | -72.9% | 49.7 | 113.0% | 211.3% | — | **0** | **55** |
| Netflix, Inc. | `NFLX` | 5.0 | 5.1 | 31.3% | 16.1 | 4.8% | 10.6% | 10.3% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.5 | 0.5 | -14.8% | -275.3 | 96.4% | 24.9% | -39.0% | **0** | **50** |
| Palantir Technologies Inc. | `PLTR` | 64.3 | 59.1 | 45.6% | 76.4 | 50.3% | 54.5% | 0.6% | **33** | **48** |
| Dell Technologies Inc. | `DELL` | 1.2 | 1.3 | 11.3% | 10.1 | 8.0% | 21.8% | 2.4% | **45** | **38** |
| Adobe Inc. | `ADBE` | 2.9 | 2.9 | 35.4% | 6.6 | 9.9% | 5.0% | — | **45** | **30** |
| Bloom Energy Corporation | `BE` | 16.5 | 14.9 | 14.3% | 39.8 | 64.8% | 59.8% | -0.0% | **45** | **35** |
| SamsungElec | `SAMSUNG` | 2.0 | 1.6 | 46.1% | 2.4 | 58.8% | 38.4% | 10.1% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.6 | 6.5% | 11.3% | -49.4% | **35** | **45** |
| Arm Holdings plc | `ARM` | 37.1 | 32.9 | 17.0% | 61.2 | 36.6% | 37.2% | 0.6% | **43** | **33** |
| Lumentum Holdings Inc. | `LITE` | 16.7 | 15.1 | 23.4% | 17.2 | 60.2% | 58.6% | 0.2% | **10** | **43** |
| Coinbase Global, Inc. | `COIN` | 4.5 | 3.9 | 0.1% | 37.1 | 945.9% | 23.5% | 15.0% | **40** | **5** |
| Nebius Group N.V. | `NBIS` | 13.7 | 16.5 | -18.7% | -35.4 | -3930.8% | 286.2% | -67.7% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 3.0 | 8.9 | -0.5% | -32.3 | 30.1% | 107.7% | -67.4% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 2.9 | 6.4 | -6.3% | 14.2 | 174.5% | 5.9% | -4.3% | **0** | **40** |
| SK hynix | `SKHYNIX` | 3.2 | 2.9 | 74.5% | 2.3 | 47.7% | 57.8% | — | **30** | **5** |
| SK hynix | `SKHY` | 3.2 | 2.9 | 74.5% | 2.3 | 47.7% | 57.8% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.3 | 6.7 | 33.3% | 18.2 | -23.8% | 27.8% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.5 | 3.6 | 13.1% | 23.7 | -16.5% | 15.8% | -1.2% | **0** | **30** |
| Intel Corporation | `INTC` | 5.2 | 5.0 | 10.3% | 32.4 | 20.8% | 12.0% | 0.3% | **5** | **28** |
| Strategy Inc | `MSTR` | 51.5 | 73.9 | -1100.1% | 3.4 | 457.6% | 3.1% | -12.7% | **25** | **25** |
| BitMine Immersion Technologies, | `BMNR` | 62.0 | 51.3 | -216.3% | 13.1 | 137.9% | 197.6% | -1.3% | **25** | **10** |
| Applied Optoelectronics, Inc. | `AAOI` | 4.5 | 3.7 | -6.8% | 10.6 | 398.5% | 137.8% | -38.9% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 102.5 | 85.4 | 6252.0% | 39.2 | -79.8% | 22.8% | — | **0** | **25** |
| Circle Internet Group, Inc. | `CRCL` | 3.8 | 2.9 | 11.3% | 36.0 | -1.6% | 21.8% | 2.3% | **5** | **23** |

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
