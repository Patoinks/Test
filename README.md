# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-04 10:19 UTC  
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
| 1 | QUALCOMM Incorporated | QCOM | 0.0% | -5.7% | -2.9% | 85 | +2 | **87** | **CORE** | yes |
| 2 | Taiwan Semiconductor Manufactur | TSM | 0.0% | 6.4% | 3.2% | 88 | -3 | **85** | **CORE** | yes |
| 3 | NVIDIA Corporation | NVDA | -0.0% | 0.1% | 0.0% | 85 | +0 | **85** | **CORE** | yes |
| 4 | Marvell Technology, Inc. | MRVL | 0.0% | 14.9% | 7.4% | 90 | -6 | **84** | **CORE** | yes |
| 5 | Credo Technology Group Holding  | CRDO | -0.0% | -1.7% | -0.9% | 82 | +1 | **83** | **CORE** | yes |
| 6 | Applovin Corporation | APP | 0.0% | 0.4% | 0.2% | 82 | +0 | **82** | **CORE** | yes |
| 7 | Advanced Micro Devices, Inc. | AMD | 0.0% | 15.5% | 7.8% | 84 | -6 | **78** | **CORE** | yes |
| 8 | Broadcom Inc. | AVGO | 0.0% | 10.2% | 5.1% | 82 | -4 | **78** | **CORE** | yes |
| 9 | Oracle Corporation | ORCL | -0.0% | 0.5% | 0.3% | 78 | +0 | **78** | **CORE** | yes |
| 10 | Microsoft Corporation | MSFT | 0.0% | -5.2% | -2.6% | 76 | +2 | **78** | **CORE** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Rocket Lab Corporation | RKLB | -0.0% | 18.2% | 9.1% | 100 | +7 | **100** | **CORE** | yes |
| 2 | Moderna, Inc. | MRNA | -0.0% | 7.6% | 3.8% | 94 | +3 | **97** | **CORE** | yes |
| 3 | IonQ, Inc. | IONQ | 0.0% | 38.7% | 19.4% | 82 | +15 | **97** | **CORE** | yes |
| 4 | Cerebras Systems Inc. | CBRS | 0.0% | 35.9% | 17.9% | 82 | +14 | **96** | **CORE** | yes |
| 5 | USA Rare Earth, Inc. | USAR | 0.0% | 19.3% | 9.7% | 86 | +8 | **94** | **CORE** | yes |
| 6 | AST SpaceMobile, Inc. | ASTS | 0.0% | 13.2% | 6.6% | 80 | +5 | **85** | **CORE** | yes |
| 7 | Okta, Inc. | OKTA | 0.0% | 11.9% | 6.0% | 61 | +5 | **66** | **WATCH** | yes |
| 8 | IREN LIMITED | IREN | 0.0% | 19.8% | 9.9% | 55 | +8 | **63** | **WATCH** | yes |

## Combined model — LONG

Weighted score: **70% fundamental + 30% P/E trend**.

| Rank | Company | OKX | Fundamental LONG | P/E trend LONG | Combined | Signal |
|---:|---|---|---:|---:|---:|---|
| 1 | Marvell Technology, Inc. | `MRVL` | 85 | 100 | **90** | **CORE** |
| 2 | Taiwan Semiconductor Manufactur | `TSM` | 90 | 85 | **88** | **CORE** |
| 3 | QUALCOMM Incorporated | `QCOM` | 100 | 50 | **85** | **CORE** |
| 4 | NVIDIA Corporation | `NVDA` | 83 | 90 | **85** | **CORE** |
| 5 | Advanced Micro Devices, Inc. | `AMD` | 77 | 100 | **84** | **CORE** |
| 6 | Applovin Corporation | `APP` | 83 | 80 | **82** | **CORE** |
| 7 | Sandisk Corporation | `SNDK` | 82 | 82 | **82** | **CORE** |
| 8 | Credo Technology Group Holding  | `CRDO` | 75 | 100 | **82** | **CORE** |
| 9 | Broadcom Inc. | `AVGO` | 75 | 100 | **82** | **CORE** |
| 10 | AXT Inc | `AXT` | 75 | 100 | **82** | **CORE** |

## Combined model — SHORT

Weighted score: **70% fundamental + 30% P/E trend**.

| Rank | Company | OKX | Fundamental SHORT | P/E trend SHORT | Combined | Signal |
|---:|---|---|---:|---:|---:|---|
| 1 | Rocket Lab Corporation | `RKLB` | 100 | 0 | **100** | **CORE** |
| 2 | Moderna, Inc. | `MRNA` | 94 | 0 | **94** | **WATCH** |
| 3 | USA Rare Earth, Inc. | `USAR` | 86 | 0 | **86** | **CORE** |
| 4 | IonQ, Inc. | `IONQ` | 82 | 0 | **82** | **WATCH** |
| 5 | Cerebras Systems Inc. | `CBRS` | 82 | 0 | **82** | **WATCH** |
| 6 | AST SpaceMobile, Inc. | `ASTS` | 80 | 0 | **80** | **WATCH** |
| 7 | Okta, Inc. | `OKTA` | 80 | 18 | **61** | **WATCH** |

## P/E Compression + Growth — LONG

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | LONG score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Marvell Technology, Inc. | `MRVL` | 50.1 | 18.4 | -63.2% | 99.7% | 80.3% | accelerating | **100** | **CORE** |
| 2 | Credo Technology Group Holding  | `CRDO` | 35.6 | 11.4 | -67.9% | 56.7% | 58.1% | decelerating | **100** | **CORE** |
| 3 | Advanced Micro Devices, Inc. | `AMD` | 104.8 | 27.9 | -73.4% | 117.7% | 83.3% | accelerating | **100** | **CORE** |
| 4 | Broadcom Inc. | `AVGO` | 43.9 | 17.8 | -59.5% | 65.4% | 64.5% | decelerating | **100** | **CORE** |
| 5 | AXT Inc | `AXT` | 78.1 | 16.2 | -79.2% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 54.0 | 17.1 | -68.3% | 51.8% | 38.8% | decelerating | **100** | **CORE** |
| 7 | Oracle Corporation | `ORCL` | 16.8 | 9.7 | -42.0% | 35.7% | 45.7% | accelerating | **95** | **CORE** |
| 8 | Arm Holdings plc | `ARM` | 195.2 | 58.0 | -70.3% | 36.5% | 37.3% | accelerating | **95** | **CORE** |
| 9 | Bloom Energy Corporation | `BE` | 129.1 | 42.4 | -67.1% | 64.8% | 59.8% | decelerating | **92** | **CORE** |
| 10 | NVIDIA Corporation | `NVDA` | 16.3 | 9.1 | -44.4% | 72.0% | 71.1% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.4 | 36.6 | 978.0% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Alphabet Inc. | `GOOGL` | 15.1 | 18.9 | 25.1% | -23.8% | 27.4% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 45.9 | 38.0 | -27.6% | 840.0 | 36.5% | -0.5% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **94** | **WATCH** | 39.4 | 39.0 | -80.8% | -58.7 | 11.7% | -0.6% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 185.8 | 159.8 | -984.3% | -38.1 | 812.5% | -8.5% |
| 4 | IonQ, Inc. | `IONQ-USDT-SWAP` | **82** | **WATCH** | 42.1 | 37.1 | -306.3% | -24.4 | 71.2% | -0.8% |
| 5 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **82** | **WATCH** | 41.2 | 33.3 | -99.3% | 68.9 | 214.4% | — |
| 6 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 12.8 | 12.1 | 10.0% | 53.0 | 11.1% | 2.5% |
| 7 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 85.2 | 76.3 | -393.3% | -18.8 | 241.4% | -15.5% |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 4.2 | 4.4 | 20.8% | 13.9 | 15.4% | 5.0% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.4 | 2.6 | 58.0% | 16.1 | 38.1% | 53.5% |
| 3 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **85** | **WATCH** | 13.8 | 13.6 | 18.0% | 18.4 | 80.3% | 1.1% |
| 4 | Applovin Corporation | `APP-USDT-SWAP` | **83** | **CORE** | 17.5 | 17.5 | 77.8% | 19.1 | 25.7% | 2.8% |
| 5 | NVIDIA Corporation | `NVDA-USDT-SWAP` | **83** | **CORE** | 10.0 | 9.9 | 66.1% | 9.1 | 71.1% | 2.7% |
| 6 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 4.0 | 3.8 | 72.7% | 2.9 | 22.7% | 9.8% |
| 7 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 10.0 | 10.2 | 47.1% | 19.3 | 20.8% | 0.1% |
| 8 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 5.8 | 6.2 | 16.8% | 26.3 | 21.2% | 0.8% |
| 9 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **77** | **WATCH** | 13.0 | 12.5 | 45.7% | 21.4 | 29.4% | — |
| 10 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 17.9 | 17.6 | 17.8% | 27.9 | 83.3% | 0.9% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 7.51 | 22.50 | **199.6%** | 4 | USD |
| 2 | Applied Optoelectronics, Inc. | `AAOI` | 43.73 | 109.00 | **149.3%** | 5 | USD |
| 3 | SamsungElec | `SAMSUNG` | 188800.00 | 444472.22 | **135.4%** | 36 | KRW |
| 4 | Sandisk Corporation | `SNDK` | 101.12 | 236.00 | **133.4%** | 24 | USD |
| 5 | SK hynix | `SKHYNIX` | 1253000.00 | 2852024.20 | **127.6%** | 39 | KRW |
| 6 | Oracle Corporation | `ORCL` | 107.69 | 236.18 | **119.3%** | 40 | USD |
| 7 | SOFTBANK GROUP CORP | `SOFTBANK` | 3169.00 | 6667.36 | **110.4%** | 18 | JPY |
| 8 | Circle Internet Group, Inc. | `CRCL` | 45.61 | 93.63 | **105.3%** | 25 | USD |
| 9 | CoreWeave, Inc. | `CRWV` | 54.62 | 111.22 | **103.6%** | 40 | USD |
| 10 | AXT Inc | `AXT` | 41.37 | 82.77 | **100.1%** | 7 | USD |
| 11 | Nebius Group N.V. | `NBIS` | 114.85 | 226.62 | **97.3%** | 21 | USD |
| 12 | Micron Technology, Inc. | `MU` | 761.10 | 1499.69 | **97.0%** | 45 | USD |
| 13 | Coinbase Global, Inc. | `COIN` | 97.38 | 187.74 | **92.8%** | 36 | USD |
| 14 | Credo Technology Group Holding  | `CRDO` | 113.55 | 213.10 | **87.7%** | 19 | USD |
| 15 | AST SpaceMobile, Inc. | `ASTS` | 30.39 | 55.68 | **83.2%** | 12 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 245.96 | 166.37 | **-32.4%** | 19 | USD |
| 2 | Okta, Inc. | `OKTA` | 232.17 | 224.83 | **-3.2%** | 42 | USD |
| 3 | Tesla, Inc. | `TSLA` | 424.76 | 421.98 | **-0.7%** | 41 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 4.2 | 4.4 | 20.8% | 13.9 | 26.6% | 15.4% | 5.0% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 45.9 | 38.0 | -27.6% | 840.0 | 77.8% | 36.5% | -0.5% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 39.4 | 39.0 | -80.8% | -58.7 | 40.2% | 11.7% | -0.6% | **0** | **94 WATCH** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.4 | 2.6 | 58.0% | 16.1 | 33.8% | 38.1% | 53.5% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 185.8 | 159.8 | -984.3% | -38.1 | 77.7% | 812.5% | -8.5% | **0** | **86 CORE** |
| Marvell Technology, Inc. | `MRVL` | 13.8 | 13.6 | 18.0% | 18.4 | 99.7% | 80.3% | 1.1% | **85 WATCH** | **13** |
| NVIDIA Corporation | `NVDA` | 10.0 | 9.9 | 66.1% | 9.1 | 72.0% | 71.1% | 2.7% | **83 CORE** | **10** |
| Applovin Corporation | `APP` | 17.5 | 17.5 | 77.8% | 19.1 | 27.4% | 25.7% | 2.8% | **83 CORE** | **10** |
| Sandisk Corporation | `SNDK` | 4.0 | 3.8 | 72.7% | 2.9 | 24.9% | 22.7% | 9.8% | **82 CORE** | **10** |
| IonQ, Inc. | `IONQ` | 42.1 | 37.1 | -306.3% | -24.4 | -41.0% | 71.2% | -0.8% | **0** | **82 WATCH** |
| Cerebras Systems Inc. | `CBRS` | 41.2 | 33.3 | -99.3% | 68.9 | 543.0% | 214.4% | — | **0** | **82 WATCH** |
| Okta, Inc. | `OKTA` | 12.8 | 12.1 | 10.0% | 53.0 | 11.8% | 11.1% | 2.5% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 85.2 | 76.3 | -393.3% | -18.8 | 24.2% | 241.4% | -15.5% | **0** | **80 WATCH** |
| Advanced Micro Devices, Inc. | `AMD` | 17.9 | 17.6 | 17.8% | 27.9 | 117.7% | 83.3% | 0.9% | **77 WATCH** | **13** |
| Microsoft Corporation | `MSFT` | 10.0 | 10.2 | 47.1% | 19.3 | 20.8% | 20.8% | 0.1% | **77 WATCH** | **3** |
| Robinhood Markets, Inc. | `HOOD` | 13.0 | 12.5 | 45.7% | 21.4 | 39.9% | 29.4% | — | **77 WATCH** | **0** |
| Corning Incorporated | `GLW` | 5.8 | 6.2 | 16.8% | 26.3 | 34.8% | 21.2% | 0.8% | **77 WATCH** | **13** |
| Credo Technology Group Holding  | `CRDO` | 11.5 | 11.0 | 30.6% | 11.4 | 56.7% | 58.1% | — | **75 WATCH** | **10** |
| Broadcom Inc. | `AVGO` | 18.4 | 18.8 | 48.8% | 17.8 | 65.4% | 64.5% | 1.9% | **75 WATCH** | **28** |
| AXT Inc | `AXT` | 15.9 | 13.5 | 19.6% | 16.2 | 116.3% | 111.5% | 0.7% | **75 WATCH** | **28** |
| Applied Materials, Inc. | `AMAT` | 7.9 | 7.8 | 32.9% | 13.9 | 28.4% | 21.1% | 0.9% | **75 WATCH** | **18** |
| Western Digital Corporation | `WDC` | 8.5 | 8.5 | 40.9% | 8.3 | 60.8% | 39.1% | 2.2% | **75 WATCH** | **18** |
| Oracle Corporation | `ORCL` | 4.7 | 6.5 | 34.3% | 9.7 | 35.7% | 45.7% | -13.7% | **70 WATCH** | **10** |
| XIAOMI-W | `XIAOMI` | 1.4 | 1.3 | 3.3% | 16.9 | 39.0% | 15.8% | -5.8% | **70 WATCH** | **10** |
| Micron Technology, Inc. | `MU` | 6.5 | 6.2 | 74.6% | 3.7 | 16.8% | 14.7% | 3.4% | **70 CORE** | **30** |
| Adobe Inc. | `ADBE` | 3.3 | 3.3 | 36.3% | 7.9 | 12.4% | 9.1% | 11.0% | **65 WATCH** | **30** |
| Tesla, Inc. | `TSLA` | 16.2 | 15.9 | 3.4% | 196.3 | 25.2% | 14.1% | 0.3% | **30** | **63** |
| Coherent Corp. | `COHR` | 6.7 | 7.1 | 14.1% | 17.1 | 51.8% | 38.8% | -3.2% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 10.5 | 10.6 | 33.0% | 32.8 | 12.4% | 8.1% | 2.1% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 8.0 | 8.5 | 32.2% | 26.8 | 5.5% | -3.0% | 1.1% | **0** | **58** |
| Meta Platforms, Inc. | `META` | 6.6 | 6.8 | 37.8% | 17.6 | 16.5% | 21.9% | 1.1% | **57 WATCH** | **38** |
| Bloom Energy Corporation | `BE` | 17.5 | 17.6 | 14.3% | 42.4 | 64.8% | 59.8% | -0.0% | **40** | **55** |
| IREN LIMITED | `IREN` | 10.0 | 19.6 | -72.9% | 60.4 | 115.5% | 207.7% | — | **0** | **55** |
| Netflix, Inc. | `NFLX` | 4.9 | 5.1 | 31.3% | 15.9 | 5.4% | 10.7% | 10.4% | **35** | **50** |
| Nebius Group N.V. | `NBIS` | 15.4 | 19.3 | -18.7% | -37.7 | -3930.8% | 290.1% | -60.6% | **0** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.5 | 0.4 | -14.8% | -10.5 | 96.4% | 24.6% | -44.2% | **0** | **50** |
| Palantir Technologies Inc. | `PLTR` | 60.1 | 58.7 | 45.6% | 70.8 | 50.3% | 54.5% | 0.6% | **45** | **48** |
| SamsungElec | `SAMSUNG` | 2.1 | 1.9 | 46.1% | 2.5 | 61.4% | 40.6% | 9.6% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.7 | 6.5% | 11.3% | -47.9% | **35** | **45** |
| Dell Technologies Inc. | `DELL` | 1.3 | 1.5 | 11.2% | 10.9 | 7.6% | 21.8% | -0.2% | **30** | **45** |
| Arm Holdings plc | `ARM` | 35.2 | 34.6 | 17.0% | 58.0 | 36.5% | 37.3% | 0.6% | **43** | **33** |
| Circle Internet Group, Inc. | `CRCL` | 3.9 | 3.3 | 11.3% | 32.2 | 1.3% | 22.8% | 2.2% | **20** | **43** |
| Coinbase Global, Inc. | `COIN` | 4.7 | 4.4 | 0.1% | 38.2 | 1094.3% | 25.0% | 14.3% | **40** | **5** |
| CoreWeave, Inc. | `CRWV` | 3.1 | 9.3 | -0.5% | -30.3 | 25.0% | 107.6% | -64.7% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 2.2 | 5.9 | -6.3% | 10.7 | 175.4% | 5.8% | -5.7% | **0** | **40** |
| SK hynix | `SKHYNIX` | 3.3 | 3.2 | 74.5% | 2.3 | 49.9% | 60.2% | — | **30** | **5** |
| Lumentum Holdings Inc. | `LITE` | 14.8 | 14.7 | 23.4% | 15.3 | 60.1% | 58.4% | 0.3% | **30** | **23** |
| SK hynix | `SKHY` | 3.3 | 3.2 | 74.5% | 2.3 | 49.9% | 60.2% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.6 | 7.4 | 33.3% | 18.9 | -23.8% | 27.4% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.5 | 3.7 | 13.1% | 23.7 | -16.6% | 15.8% | -1.2% | **0** | **30** |
| Intel Corporation | `INTC` | 5.6 | 5.8 | 10.3% | 35.3 | 20.4% | 11.9% | 0.2% | **5** | **28** |
| Strategy Inc | `MSTR` | 61.0 | 88.7 | -1100.1% | 4.1 | 457.6% | 3.1% | -10.7% | **25** | **25** |
| BitMine Immersion Technologies, | `BMNR` | 66.1 | 63.9 | -216.3% | 14.0 | 137.9% | 197.6% | -1.2% | **25** | **10** |
| Applied Optoelectronics, Inc. | `AAOI` | 5.3 | 5.0 | -6.8% | 13.0 | 383.4% | 135.1% | -33.0% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 95.8 | 84.1 | 6252.0% | 36.6 | -79.8% | 22.8% | — | **0** | **25** |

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
