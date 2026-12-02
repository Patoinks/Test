# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-02 17:32 UTC  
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
| 1 | NVIDIA Corporation | NVDA | -3.1% | 1.7% | -0.7% | 85 | +1 | **86** | **CORE** | yes |
| 2 | QUALCOMM Incorporated | QCOM | -1.3% | -0.1% | -0.7% | 85 | +1 | **86** | **CORE** | yes |
| 3 | Sandisk Corporation | SNDK | -5.4% | -5.4% | -5.4% | 82 | +4 | **86** | **CORE** | yes |
| 4 | Taiwan Semiconductor Manufactur | TSM | -1.5% | 8.8% | 3.6% | 88 | -3 | **85** | **CORE** | yes |
| 5 | Credo Technology Group Holding  | CRDO | -4.6% | 4.6% | 0.0% | 82 | +0 | **82** | **CORE** | yes |
| 6 | Advanced Micro Devices, Inc. | AMD | -0.7% | 13.4% | 6.3% | 84 | -5 | **79** | **CORE** | yes |
| 7 | Oracle Corporation | ORCL | -2.0% | 3.1% | 0.5% | 78 | +0 | **78** | **CORE** | yes |
| 8 | Marvell Technology, Inc. | MRVL | -0.2% | 17.1% | 8.5% | 84 | -7 | **77** | **CORE** | yes |
| 9 | Broadcom Inc. | AVGO | -0.1% | 13.5% | 6.7% | 82 | -5 | **77** | **CORE** | yes |
| 10 | AXT Inc | AXT | -5.5% | 18.3% | 6.4% | 82 | -5 | **77** | **CORE** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Rocket Lab Corporation | RKLB | -0.7% | 22.9% | 11.1% | 100 | +9 | **100** | **CORE** | yes |
| 2 | Moderna, Inc. | MRNA | 5.2% | 13.6% | 9.4% | 97 | +8 | **100** | **CORE** | yes |
| 3 | USA Rare Earth, Inc. | USAR | 12.2% | 24.1% | 18.2% | 86 | +15 | **100** | **CORE** | yes |
| 4 | Cerebras Systems Inc. | CBRS | 4.0% | 35.5% | 19.8% | 75 | +16 | **91** | **CORE** | yes |
| 5 | AST SpaceMobile, Inc. | ASTS | -0.2% | 13.3% | 6.5% | 80 | +5 | **85** | **CORE** | yes |
| 6 | IonQ, Inc. | IONQ | 0.8% | 19.5% | 10.1% | 75 | +8 | **83** | **CORE** | yes |
| 7 | IREN LIMITED | IREN | 3.7% | 27.3% | 15.5% | 55 | +12 | **67** | **WATCH** | yes |
| 8 | Okta, Inc. | OKTA | 3.6% | 5.9% | 4.7% | 62 | +4 | **66** | **WATCH** | yes |

## Combined model — LONG

Weighted score: **70% fundamental + 30% P/E trend**.

| Rank | Company | OKX | Fundamental LONG | P/E trend LONG | Combined | Signal |
|---:|---|---|---:|---:|---:|---|
| 1 | Taiwan Semiconductor Manufactur | `TSM` | 90 | 85 | **88** | **CORE** |
| 2 | QUALCOMM Incorporated | `QCOM` | 100 | 50 | **85** | **CORE** |
| 3 | NVIDIA Corporation | `NVDA` | 83 | 90 | **85** | **CORE** |
| 4 | Advanced Micro Devices, Inc. | `AMD` | 77 | 100 | **84** | **CORE** |
| 5 | Marvell Technology, Inc. | `MRVL` | 77 | 100 | **84** | **CORE** |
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
| 2 | Moderna, Inc. | `MRNA` | 97 | 0 | **97** | **CORE** |
| 3 | USA Rare Earth, Inc. | `USAR` | 86 | 0 | **86** | **CORE** |
| 4 | AST SpaceMobile, Inc. | `ASTS` | 80 | 0 | **80** | **WATCH** |
| 5 | Cerebras Systems Inc. | `CBRS` | 75 | 0 | **75** | **WATCH** |
| 6 | IonQ, Inc. | `IONQ` | 75 | 0 | **75** | **WATCH** |
| 7 | Okta, Inc. | `OKTA` | 80 | 19 | **62** | **WATCH** |

## P/E Compression + Growth — LONG

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | LONG score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Credo Technology Group Holding  | `CRDO` | 40.8 | 11.2 | -72.4% | 54.3% | 54.9% | decelerating | **100** | **CORE** |
| 2 | Advanced Micro Devices, Inc. | `AMD` | 98.4 | 26.1 | -73.5% | 117.7% | 83.3% | accelerating | **100** | **CORE** |
| 3 | AXT Inc | `AXT` | 72.7 | 14.8 | -79.6% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 4 | Broadcom Inc. | `AVGO` | 43.6 | 17.7 | -59.5% | 65.7% | 64.7% | decelerating | **100** | **CORE** |
| 5 | Marvell Technology, Inc. | `MRVL` | 50.5 | 20.7 | -58.9% | 110.3% | 83.8% | accelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 49.1 | 16.5 | -66.4% | 51.8% | 38.8% | decelerating | **100** | **CORE** |
| 7 | Oracle Corporation | `ORCL` | 17.0 | 9.7 | -42.9% | 35.7% | 45.7% | accelerating | **95** | **CORE** |
| 8 | Arm Holdings plc | `ARM` | 201.8 | 56.9 | -71.8% | 36.5% | 37.3% | accelerating | **95** | **CORE** |
| 9 | Bloom Energy Corporation | `BE` | 136.2 | 42.0 | -69.2% | 64.8% | 59.8% | decelerating | **92** | **CORE** |
| 10 | NVIDIA Corporation | `NVDA` | 15.9 | 9.1 | -42.4% | 71.7% | 71.1% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.2 | 39.3 | 1134.1% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Alphabet Inc. | `GOOGL` | 15.3 | 19.2 | 25.2% | -23.8% | 27.4% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 44.1 | 36.6 | -27.6% | 807.6 | 36.5% | -0.6% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **97** | **CORE** | 40.2 | 37.9 | -80.8% | -59.9 | 11.3% | -0.6% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 189.9 | 143.3 | -984.3% | 34.8 | 812.5% | -8.3% |
| 4 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 12.2 | 11.0 | 7.7% | 48.8 | 9.9% | 2.8% |
| 5 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 82.7 | 74.5 | -393.3% | -21.6 | 241.4% | -16.0% |
| 6 | IonQ, Inc. | `IONQ-USDT-SWAP` | **75** | **WATCH** | 34.2 | 29.4 | -306.3% | -19.8 | 71.2% | -0.9% |
| 7 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **75** | **WATCH** | 39.1 | 29.7 | -99.3% | 65.4 | 214.4% | — |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 4.2 | 4.4 | 20.8% | 13.8 | 15.4% | 5.1% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.4 | 2.6 | 58.0% | 15.9 | 38.1% | 54.0% |
| 3 | NVIDIA Corporation | `NVDA-USDT-SWAP` | **83** | **CORE** | 10.1 | 10.3 | 66.1% | 9.1 | 71.1% | 2.7% |
| 4 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.5 | 3.5 | 72.7% | 2.5 | 22.7% | 11.1% |
| 5 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 10.2 | 10.4 | 47.1% | 19.6 | 20.8% | 0.1% |
| 6 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 5.7 | 6.2 | 16.8% | 25.7 | 21.2% | 0.9% |
| 7 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **77** | **WATCH** | 13.4 | 12.6 | 45.7% | 22.1 | 29.4% | — |
| 8 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 16.8 | 16.6 | 17.8% | 26.1 | 83.3% | 1.0% |
| 9 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **77** | **WATCH** | 14.6 | 14.4 | 16.8% | 20.7 | 83.8% | 1.7% |
| 10 | Applovin Corporation | `APP-USDT-SWAP` | **75** | **CORE** | 18.5 | 18.7 | 77.8% | 20.3 | 25.7% | 2.6% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | USA Rare Earth, Inc. | `USAR` | 8.18 | 24.14 | **195.2%** | 7 | USD |
| 2 | Hyperliquid Strategies Inc | `PURR` | 8.06 | 22.50 | **179.0%** | 4 | USD |
| 3 | Sandisk Corporation | `SNDK` | 89.29 | 238.92 | **167.6%** | 24 | USD |
| 4 | Strategy Inc | `MSTR` | 84.36 | 222.38 | **163.6%** | 16 | USD |
| 5 | Applied Optoelectronics, Inc. | `AAOI` | 42.19 | 109.00 | **158.4%** | 5 | USD |
| 6 | Credo Technology Group Holding  | `CRDO` | 111.69 | 256.68 | **129.8%** | 19 | USD |
| 7 | SamsungElec | `SAMSUNG` | 195500.00 | 446694.44 | **128.5%** | 36 | KRW |
| 8 | Nebius Group N.V. | `NBIS` | 103.55 | 231.60 | **123.7%** | 20 | USD |
| 9 | SK hynix | `SKHYNIX` | 1291000.00 | 2875101.00 | **122.7%** | 39 | KRW |
| 10 | Oracle Corporation | `ORCL` | 107.07 | 236.18 | **120.6%** | 40 | USD |
| 11 | AXT Inc | `AXT` | 37.82 | 82.77 | **118.9%** | 7 | USD |
| 12 | CoreWeave, Inc. | `CRWV` | 52.67 | 112.67 | **113.9%** | 39 | USD |
| 13 | SOFTBANK GROUP CORP | `SOFTBANK` | 3135.00 | 6667.36 | **112.7%** | 18 | JPY |
| 14 | Micron Technology, Inc. | `MU` | 735.66 | 1503.02 | **104.3%** | 45 | USD |
| 15 | IonQ, Inc. | `IONQ` | 28.12 | 54.27 | **93.0%** | 14 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 250.95 | 163.74 | **-34.8%** | 19 | USD |
| 2 | Apple Inc. | `AAPL` | 351.64 | 347.36 | **-1.2%** | 38 | USD |
| 3 | Tesla, Inc. | `TSLA` | 422.00 | 421.98 | **-0.0%** | 41 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 4.2 | 4.4 | 20.8% | 13.8 | 26.6% | 15.4% | 5.1% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 44.1 | 36.6 | -27.6% | 807.6 | 77.8% | 36.5% | -0.6% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 40.2 | 37.9 | -80.8% | -59.9 | 39.0% | 11.3% | -0.6% | **0** | **97 CORE** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.4 | 2.6 | 58.0% | 15.9 | 33.8% | 38.1% | 54.0% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 189.9 | 143.3 | -984.3% | 34.8 | 77.7% | 812.5% | -8.3% | **0** | **86 CORE** |
| NVIDIA Corporation | `NVDA` | 10.1 | 10.3 | 66.1% | 9.1 | 71.7% | 71.1% | 2.7% | **83 CORE** | **10** |
| Sandisk Corporation | `SNDK` | 3.5 | 3.5 | 72.7% | 2.5 | 24.9% | 22.7% | 11.1% | **82 CORE** | **10** |
| Okta, Inc. | `OKTA` | 12.2 | 11.0 | 7.7% | 48.8 | 10.4% | 9.9% | 2.8% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 82.7 | 74.5 | -393.3% | -21.6 | 24.2% | 241.4% | -16.0% | **0** | **80 WATCH** |
| Advanced Micro Devices, Inc. | `AMD` | 16.8 | 16.6 | 17.8% | 26.1 | 117.7% | 83.3% | 1.0% | **77 WATCH** | **13** |
| Microsoft Corporation | `MSFT` | 10.2 | 10.4 | 47.1% | 19.6 | 20.8% | 20.8% | 0.1% | **77 WATCH** | **3** |
| Marvell Technology, Inc. | `MRVL` | 14.6 | 14.4 | 16.8% | 20.7 | 110.3% | 83.8% | 1.7% | **77 WATCH** | **13** |
| Corning Incorporated | `GLW` | 5.7 | 6.2 | 16.8% | 25.7 | 34.8% | 21.2% | 0.9% | **77 WATCH** | **13** |
| Robinhood Markets, Inc. | `HOOD` | 13.4 | 12.6 | 45.7% | 22.1 | 39.9% | 29.4% | — | **77 WATCH** | **0** |
| Credo Technology Group Holding  | `CRDO` | 13.2 | 13.4 | 31.7% | 11.2 | 54.3% | 54.9% | 1.2% | **75 WATCH** | **28** |
| AXT Inc | `AXT` | 14.5 | 13.0 | 19.6% | 14.8 | 116.3% | 111.5% | 0.8% | **75 WATCH** | **28** |
| Broadcom Inc. | `AVGO` | 18.3 | 18.7 | 48.8% | 17.7 | 65.7% | 64.7% | 1.9% | **75 WATCH** | **28** |
| Applied Materials, Inc. | `AMAT` | 7.7 | 7.9 | 32.9% | 13.5 | 28.5% | 21.2% | 0.9% | **75 WATCH** | **18** |
| Western Digital Corporation | `WDC` | 8.7 | 8.7 | 40.9% | 8.4 | 60.8% | 39.1% | 2.2% | **75 WATCH** | **18** |
| Applovin Corporation | `APP` | 18.5 | 18.7 | 77.8% | 20.3 | 27.4% | 25.7% | 2.6% | **75 CORE** | **10** |
| Cerebras Systems Inc. | `CBRS` | 39.1 | 29.7 | -99.3% | 65.4 | 543.0% | 214.4% | — | **0** | **75 WATCH** |
| IonQ, Inc. | `IONQ` | 34.2 | 29.4 | -306.3% | -19.8 | -41.0% | 71.2% | -0.9% | **0** | **75 WATCH** |
| Oracle Corporation | `ORCL` | 4.7 | 6.5 | 34.3% | 9.7 | 35.7% | 45.7% | -13.7% | **70 WATCH** | **10** |
| XIAOMI-W | `XIAOMI` | 1.5 | 1.3 | 3.3% | 17.5 | 39.3% | 15.9% | -5.6% | **70 WATCH** | **10** |
| Micron Technology, Inc. | `MU` | 6.3 | 5.9 | 74.6% | 3.6 | 16.7% | 14.7% | 3.5% | **70 CORE** | **30** |
| Adobe Inc. | `ADBE` | 3.3 | 3.4 | 36.3% | 8.1 | 12.0% | 9.1% | 10.8% | **65 WATCH** | **30** |
| Tesla, Inc. | `TSLA` | 16.1 | 15.9 | 3.4% | 195.4 | 25.2% | 14.1% | 0.3% | **30** | **63** |
| Coherent Corp. | `COHR` | 6.5 | 7.0 | 14.1% | 16.5 | 51.8% | 38.8% | -3.3% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 10.7 | 10.7 | 33.0% | 33.3 | 12.4% | 8.1% | 2.1% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 8.0 | 8.5 | 32.2% | 27.0 | 5.5% | -3.0% | 1.1% | **0** | **58** |
| Meta Platforms, Inc. | `META` | 6.8 | 7.0 | 37.8% | 18.2 | 16.5% | 21.9% | 1.0% | **57 WATCH** | **38** |
| Bloom Energy Corporation | `BE` | 17.4 | 17.6 | 14.3% | 42.0 | 64.8% | 59.8% | -0.0% | **40** | **55** |
| IREN LIMITED | `IREN` | 10.0 | 19.3 | -72.9% | 60.6 | 116.3% | 206.7% | — | **0** | **55** |
| Netflix, Inc. | `NFLX` | 5.0 | 5.2 | 31.3% | 16.0 | 5.4% | 10.7% | 10.3% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.5 | 0.4 | -14.8% | -10.9 | 86.1% | 24.3% | -42.7% | **0** | **50** |
| Palantir Technologies Inc. | `PLTR` | 60.5 | 58.3 | 45.6% | 71.9 | 50.3% | 54.5% | 0.6% | **45** | **48** |
| SamsungElec | `SAMSUNG` | 2.1 | 1.8 | 46.1% | 2.5 | 61.8% | 40.9% | 9.3% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.7 | 6.5% | 11.3% | -48.3% | **35** | **45** |
| Dell Technologies Inc. | `DELL` | 1.3 | 1.4 | 11.2% | 11.6 | 7.6% | 21.8% | -0.2% | **18** | **45** |
| Arm Holdings plc | `ARM` | 34.4 | 34.6 | 17.0% | 56.9 | 36.5% | 37.3% | 0.6% | **43** | **33** |
| Circle Internet Group, Inc. | `CRCL` | 4.3 | 3.6 | 11.3% | 35.5 | 3.5% | 24.1% | 2.0% | **20** | **43** |
| Nebius Group N.V. | `NBIS` | 13.9 | 17.8 | -18.7% | -34.0 | -3930.8% | 291.4% | -67.2% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 3.0 | 9.1 | -0.5% | -29.6 | 25.0% | 107.0% | -67.1% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 2.2 | 5.7 | -6.3% | 10.6 | 175.4% | 5.8% | -5.8% | **0** | **40** |
| Coinbase Global, Inc. | `COIN` | 5.3 | 5.0 | 0.1% | 43.1 | 1094.3% | 25.0% | 12.7% | **35** | **25** |
| SK hynix | `SKHYNIX` | 3.4 | 3.1 | 74.5% | 2.4 | 50.1% | 60.3% | — | **30** | **5** |
| Lumentum Holdings Inc. | `LITE` | 14.2 | 13.9 | 23.4% | 14.6 | 59.8% | 58.4% | 0.3% | **30** | **23** |
| SK hynix | `SKHY` | 3.4 | 3.1 | 74.5% | 2.4 | 50.1% | 60.3% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.7 | 7.6 | 33.3% | 19.2 | -23.8% | 27.4% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.6 | 3.8 | 13.1% | 24.0 | -16.6% | 15.8% | -1.2% | **0** | **30** |
| Intel Corporation | `INTC` | 5.4 | 5.8 | 10.3% | 33.9 | 20.4% | 11.9% | 0.3% | **5** | **28** |
| BitMine Immersion Technologies, | `BMNR` | 71.4 | 69.1 | -216.3% | 15.1 | 105.7% | 197.6% | -1.1% | **25** | **25** |
| Strategy Inc | `MSTR` | 72.5 | 101.0 | -1100.1% | 4.9 | 457.6% | 3.1% | -9.0% | **25** | **25** |
| Applied Optoelectronics, Inc. | `AAOI` | 5.1 | 5.0 | -6.8% | 12.6 | 383.4% | 135.1% | -34.2% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 102.9 | 94.2 | 6252.0% | 39.3 | -79.8% | 22.8% | — | **0** | **25** |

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
