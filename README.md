# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-14 17:38 UTC  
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
| 1 | Taiwan Semiconductor Manufactur | TSM | -1.5% | -4.4% | -3.0% | 88 | +2 | **90** | **CORE** | yes |
| 2 | Marvell Technology, Inc. | MRVL | 2.2% | 3.7% | 2.9% | 90 | -2 | **88** | **CORE** | yes |
| 3 | QUALCOMM Incorporated | QCOM | -4.0% | -4.1% | -4.1% | 85 | +3 | **88** | **CORE** | yes |
| 4 | Robinhood Markets, Inc. | HOOD | -0.4% | -3.2% | -1.8% | 86 | +1 | **87** | **CORE** | yes |
| 5 | NVIDIA Corporation | NVDA | -1.6% | -4.1% | -2.9% | 85 | +2 | **87** | **CORE** | yes |
| 6 | Credo Technology Group Holding  | CRDO | -2.1% | -8.9% | -5.5% | 82 | +4 | **86** | **CORE** | yes |
| 7 | Advanced Micro Devices, Inc. | AMD | -0.9% | -2.8% | -1.8% | 84 | +1 | **85** | **CORE** | yes |
| 8 | AXT Inc | AXT | -0.9% | -1.1% | -1.0% | 82 | +1 | **83** | **CORE** | yes |
| 9 | Sandisk Corporation | SNDK | 3.1% | -2.8% | 0.1% | 82 | +0 | **82** | **CORE** | yes |
| 10 | Corning Incorporated | GLW | -0.5% | -5.4% | -2.9% | 80 | +2 | **82** | **CORE** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Rocket Lab Corporation | RKLB | 1.1% | 3.6% | 2.4% | 100 | +2 | **100** | **CORE** | yes |
| 2 | Moderna, Inc. | MRNA | -3.3% | -12.0% | -7.7% | 94 | -6 | **88** | **CORE** | yes |
| 3 | Cerebras Systems Inc. | CBRS | -2.1% | 4.9% | 1.4% | 75 | +1 | **76** | **CORE** | yes |
| 4 | IonQ, Inc. | IONQ | -1.8% | -8.7% | -5.3% | 79 | -4 | **75** | **CORE** | yes |
| 5 | USA Rare Earth, Inc. | USAR | -15.9% | -19.9% | -17.9% | 86 | -14 | **72** | **WATCH** | yes |
| 6 | AST SpaceMobile, Inc. | ASTS | -4.2% | -14.8% | -9.5% | 80 | -8 | **72** | **WATCH** | yes |
| 7 | Okta, Inc. | OKTA | 0.6% | -5.8% | -2.6% | 60 | -2 | **58** | **WATCH** | no |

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
| 5 | IonQ, Inc. | `IONQ` | 79 | 0 | **79** | **WATCH** |
| 6 | Cerebras Systems Inc. | `CBRS` | 75 | 0 | **75** | **WATCH** |
| 7 | Okta, Inc. | `OKTA` | 80 | 13 | **60** | **WATCH** |

## P/E Compression + Growth — LONG

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | LONG score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Marvell Technology, Inc. | `MRVL` | 47.2 | 17.4 | -63.2% | 99.4% | 80.1% | accelerating | **100** | **CORE** |
| 2 | Credo Technology Group Holding  | `CRDO` | 27.2 | 8.8 | -67.6% | 55.5% | 57.6% | decelerating | **100** | **CORE** |
| 3 | Advanced Micro Devices, Inc. | `AMD` | 89.0 | 23.7 | -73.4% | 118.2% | 83.6% | accelerating | **100** | **CORE** |
| 4 | AXT Inc | `AXT` | 68.1 | 13.1 | -80.8% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 5 | Broadcom Inc. | `AVGO` | 38.0 | 11.5 | -69.7% | 55.3% | 56.3% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 53.9 | 16.5 | -69.4% | 51.8% | 39.1% | decelerating | **100** | **CORE** |
| 7 | Bloom Energy Corporation | `BE` | 100.8 | 33.1 | -67.1% | 64.8% | 59.8% | decelerating | **96** | **CORE** |
| 8 | Oracle Corporation | `ORCL` | 15.7 | 9.1 | -42.2% | 35.4% | 45.3% | accelerating | **95** | **CORE** |
| 9 | Arm Holdings plc | `ARM` | 178.1 | 50.1 | -71.9% | 36.7% | 37.3% | accelerating | **95** | **CORE** |
| 10 | NVIDIA Corporation | `NVDA` | 13.5 | 7.5 | -44.0% | 72.5% | 71.7% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.2 | 36.4 | 1051.2% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Alphabet Inc. | `GOOGL` | 14.1 | 17.5 | 24.3% | -23.8% | 27.8% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 43.1 | 34.9 | -27.6% | 788.9 | 36.5% | -0.6% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **94** | **WATCH** | 36.4 | 37.3 | -80.8% | -54.3 | 11.7% | -0.6% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 124.6 | 122.2 | -984.3% | -25.5 | 739.8% | -12.7% |
| 4 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 10.9 | 10.1 | 10.0% | 44.9 | 11.1% | 3.0% |
| 5 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 64.3 | 62.6 | -393.3% | -15.1 | 241.4% | -20.6% |
| 6 | IonQ, Inc. | `IONQ-USDT-SWAP` | **79** | **WATCH** | 34.7 | 30.6 | -306.3% | -20.0 | 71.5% | -0.9% |
| 7 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **75** | **WATCH** | 33.2 | 26.0 | -99.3% | 55.2 | 213.2% | — |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 3.7 | 4.1 | 20.8% | 12.3 | 15.4% | 5.7% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.3 | 2.2 | 58.0% | 13.9 | 38.1% | 61.7% |
| 3 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **85** | **WATCH** | 11.9 | 11.5 | 45.7% | 19.6 | 29.2% | — |
| 4 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **85** | **WATCH** | 13.0 | 12.5 | 18.0% | 17.4 | 80.1% | 1.2% |
| 5 | NVIDIA Corporation | `NVDA-USDT-SWAP` | **83** | **CORE** | 8.3 | 8.3 | 66.1% | 7.5 | 71.7% | 3.3% |
| 6 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.5 | 3.2 | 72.7% | 2.5 | 22.7% | 11.2% |
| 7 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 9.3 | 9.6 | 47.1% | 17.9 | 20.8% | 0.1% |
| 8 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 4.9 | 5.4 | 16.8% | 22.3 | 21.2% | 1.0% |
| 9 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 15.2 | 15.0 | 17.8% | 23.7 | 83.6% | 1.1% |
| 10 | Applovin Corporation | `APP-USDT-SWAP` | **75** | **CORE** | 18.8 | 19.6 | 77.8% | 20.6 | 26.0% | 2.6% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Sandisk Corporation | `SNDK` | 88.25 | 235.99 | **167.4%** | 24 | USD |
| 2 | CoreWeave, Inc. | `CRWV` | 40.66 | 108.10 | **165.8%** | 41 | USD |
| 3 | Nebius Group N.V. | `NBIS` | 84.65 | 224.95 | **165.8%** | 22 | USD |
| 4 | AXT Inc | `AXT` | 33.36 | 82.77 | **148.1%** | 7 | USD |
| 5 | AST SpaceMobile, Inc. | `ASTS` | 22.91 | 55.68 | **143.0%** | 12 | USD |
| 6 | SamsungElec | `SAMSUNG` | 175500.00 | 426277.78 | **142.9%** | 36 | KRW |
| 7 | Credo Technology Group Holding  | `CRDO` | 86.54 | 202.86 | **134.4%** | 20 | USD |
| 8 | SK hynix | `SKHYNIX` | 1191000.00 | 2734075.50 | **129.6%** | 39 | KRW |
| 9 | Oracle Corporation | `ORCL` | 100.25 | 222.45 | **121.9%** | 41 | USD |
| 10 | Circle Internet Group, Inc. | `CRCL` | 43.32 | 89.07 | **105.6%** | 26 | USD |
| 11 | Super Micro Computer, Inc. | `SMCI` | 21.46 | 43.60 | **103.2%** | 15 | USD |
| 12 | Cerebras Systems Inc. | `CBRS` | 103.13 | 200.92 | **94.8%** | 13 | USD |
| 13 | SOFTBANK GROUP CORP | `SOFTBANK` | 3512.00 | 6690.74 | **90.5%** | 17 | JPY |
| 14 | IonQ, Inc. | `IONQ` | 28.48 | 53.99 | **89.6%** | 15 | USD |
| 15 | Coinbase Global, Inc. | `COIN` | 95.06 | 177.28 | **86.5%** | 35 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 227.26 | 166.37 | **-26.8%** | 19 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 3.7 | 4.1 | 20.8% | 12.3 | 26.2% | 15.4% | 5.7% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 43.1 | 34.9 | -27.6% | 788.9 | 77.8% | 36.5% | -0.6% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 36.4 | 37.3 | -80.8% | -54.3 | 40.2% | 11.7% | -0.6% | **0** | **94 WATCH** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.3 | 2.2 | 58.0% | 13.9 | 33.8% | 38.1% | 61.7% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 124.6 | 122.2 | -984.3% | -25.5 | 33.8% | 739.8% | -12.7% | **0** | **86 CORE** |
| Marvell Technology, Inc. | `MRVL` | 13.0 | 12.5 | 18.0% | 17.4 | 99.4% | 80.1% | 1.2% | **85 WATCH** | **13** |
| Robinhood Markets, Inc. | `HOOD` | 11.9 | 11.5 | 45.7% | 19.6 | 39.8% | 29.2% | — | **85 WATCH** | **0** |
| NVIDIA Corporation | `NVDA` | 8.3 | 8.3 | 66.1% | 7.5 | 72.5% | 71.7% | 3.3% | **83 CORE** | **10** |
| Sandisk Corporation | `SNDK` | 3.5 | 3.2 | 72.7% | 2.5 | 24.9% | 22.7% | 11.2% | **82 CORE** | **10** |
| Okta, Inc. | `OKTA` | 10.9 | 10.1 | 10.0% | 44.9 | 11.8% | 11.1% | 3.0% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 64.3 | 62.6 | -393.3% | -15.1 | 24.2% | 241.4% | -20.6% | **0** | **80 WATCH** |
| IonQ, Inc. | `IONQ` | 34.7 | 30.6 | -306.3% | -20.0 | -41.0% | 71.5% | -0.9% | **0** | **79 WATCH** |
| Advanced Micro Devices, Inc. | `AMD` | 15.2 | 15.0 | 17.8% | 23.7 | 118.2% | 83.6% | 1.1% | **77 WATCH** | **13** |
| Corning Incorporated | `GLW` | 4.9 | 5.4 | 16.8% | 22.3 | 34.7% | 21.2% | 1.0% | **77 WATCH** | **13** |
| Microsoft Corporation | `MSFT` | 9.3 | 9.6 | 47.1% | 17.9 | 20.8% | 20.8% | 0.1% | **77 WATCH** | **3** |
| Credo Technology Group Holding  | `CRDO` | 8.8 | 8.5 | 30.6% | 8.8 | 55.5% | 57.6% | 2.1% | **75 WATCH** | **18** |
| AXT Inc | `AXT` | 12.8 | 10.6 | 19.6% | 13.1 | 116.3% | 111.5% | 0.9% | **75 WATCH** | **28** |
| Applied Materials, Inc. | `AMAT` | 6.9 | 7.0 | 32.9% | 12.0 | 28.5% | 21.1% | 1.0% | **75 WATCH** | **18** |
| Broadcom Inc. | `AVGO` | 15.9 | 16.0 | 51.7% | 11.5 | 55.3% | 56.3% | 1.9% | **75 WATCH** | **18** |
| Western Digital Corporation | `WDC` | 8.2 | 7.8 | 40.9% | 8.0 | 60.8% | 39.0% | 2.3% | **75 WATCH** | **18** |
| Applovin Corporation | `APP` | 18.8 | 19.6 | 77.8% | 20.6 | 27.6% | 26.0% | 2.6% | **75 CORE** | **10** |
| Cerebras Systems Inc. | `CBRS` | 33.2 | 26.0 | -99.3% | 55.2 | 573.6% | 213.2% | — | **0** | **75 WATCH** |
| Oracle Corporation | `ORCL` | 4.4 | 6.0 | 34.3% | 9.1 | 35.4% | 45.3% | -14.7% | **70 WATCH** | **10** |
| Micron Technology, Inc. | `MU` | 6.6 | 6.1 | 74.6% | 3.8 | 15.7% | 13.7% | 3.3% | **70 CORE** | **30** |
| XIAOMI-W | `XIAOMI` | 1.5 | 1.3 | 3.3% | 17.8 | 38.7% | 15.7% | -5.6% | **70 WATCH** | **10** |
| Tesla, Inc. | `TSLA` | 13.8 | 13.1 | 3.4% | 167.5 | 25.3% | 14.3% | 0.4% | **30** | **63** |
| Coherent Corp. | `COHR` | 6.5 | 6.7 | 14.1% | 16.5 | 51.8% | 39.1% | -3.3% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 10.1 | 10.4 | 33.0% | 31.5 | 12.4% | 8.1% | 2.2% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 7.9 | 8.5 | 32.2% | 26.4 | 5.5% | -3.2% | 1.1% | **0** | **58** |
| Meta Platforms, Inc. | `META` | 7.0 | 7.4 | 37.8% | 18.6 | 16.3% | 22.0% | 1.0% | **57 WATCH** | **38** |
| Arm Holdings plc | `ARM` | 30.3 | 30.2 | 17.0% | 50.1 | 36.7% | 37.3% | 0.7% | **55 WATCH** | **33** |
| IREN LIMITED | `IREN` | 6.9 | 17.0 | -72.9% | 41.8 | 108.4% | 207.7% | — | **0** | **55** |
| Dell Technologies Inc. | `DELL` | 1.1 | 1.2 | 11.3% | 8.7 | 7.6% | 22.0% | 2.7% | **53** | **30** |
| Netflix, Inc. | `NFLX` | 4.9 | 5.3 | 31.3% | 15.7 | 4.8% | 10.6% | 10.5% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.4 | 0.4 | -14.8% | -213.8 | 96.4% | 24.9% | -50.2% | **0** | **50** |
| Palantir Technologies Inc. | `PLTR` | 58.6 | 58.0 | 45.6% | 69.1 | 50.3% | 54.5% | 0.6% | **45** | **48** |
| Bloom Energy Corporation | `BE` | 13.7 | 13.7 | 14.3% | 33.1 | 64.8% | 59.8% | -0.0% | **45** | **35** |
| Adobe Inc. | `ADBE` | 3.0 | 3.0 | 35.4% | 6.7 | 10.2% | 5.0% | — | **45** | **30** |
| SamsungElec | `SAMSUNG` | 1.9 | 1.6 | 46.1% | 2.3 | 59.7% | 39.1% | 10.3% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.1 | 6.5% | 11.3% | -57.9% | **35** | **45** |
| Coinbase Global, Inc. | `COIN` | 4.6 | 4.4 | 0.1% | 38.2 | 996.7% | 23.5% | 14.6% | **40** | **5** |
| Nebius Group N.V. | `NBIS` | 11.3 | 15.2 | -18.7% | -29.1 | -3930.8% | 286.0% | -82.2% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 2.3 | 8.6 | -0.5% | -25.3 | 30.1% | 107.7% | -85.8% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 2.4 | 5.9 | -6.3% | 11.9 | 174.5% | 5.9% | -5.1% | **0** | **40** |
| SK hynix | `SKHYNIX` | 3.1 | 2.8 | 74.5% | 2.2 | 48.5% | 58.5% | — | **30** | **5** |
| Lumentum Holdings Inc. | `LITE` | 14.4 | 13.8 | 23.4% | 14.8 | 60.1% | 58.9% | 0.3% | **30** | **23** |
| SK hynix | `SKHY` | 3.1 | 2.8 | 74.5% | 2.2 | 48.5% | 58.5% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.0 | 6.8 | 33.3% | 17.5 | -23.8% | 27.8% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.4 | 3.7 | 13.1% | 23.0 | -16.4% | 15.8% | -1.3% | **0** | **30** |
| Intel Corporation | `INTC` | 4.7 | 5.1 | 10.3% | 29.3 | 20.6% | 11.9% | 0.3% | **12** | **28** |
| BitMine Immersion Technologies, | `BMNR` | 57.0 | 54.6 | -216.3% | 12.1 | 137.9% | 197.6% | -1.4% | **25** | **10** |
| Strategy Inc | `MSTR` | 52.2 | 79.5 | -1100.1% | 3.5 | 457.6% | 3.1% | -12.5% | **25** | **25** |
| Applied Optoelectronics, Inc. | `AAOI` | 4.1 | 3.9 | -6.8% | 10.1 | 383.4% | 135.1% | -42.4% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 95.2 | 77.6 | 6252.0% | 36.4 | -79.8% | 22.8% | — | **0** | **25** |
| Circle Internet Group, Inc. | `CRCL` | 3.7 | 3.2 | 11.3% | 30.6 | -1.4% | 21.8% | 2.4% | **5** | **23** |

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
