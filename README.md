# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-09 01:55 UTC  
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
| 1 | Taiwan Semiconductor Manufactur | TSM | -0.9% | -10.8% | -5.8% | 88 | +5 | **93** | **CORE** | yes |
| 2 | Credo Technology Group Holding  | CRDO | -4.4% | -22.4% | -13.4% | 82 | +11 | **93** | **CORE** | yes |
| 3 | Marvell Technology, Inc. | MRVL | 0.1% | -4.5% | -2.2% | 90 | +2 | **92** | **CORE** | yes |
| 4 | NVIDIA Corporation | NVDA | -0.8% | -17.1% | -8.9% | 85 | +7 | **92** | **CORE** | yes |
| 5 | Advanced Micro Devices, Inc. | AMD | -2.3% | -9.6% | -6.0% | 84 | +5 | **89** | **CORE** | yes |
| 6 | AXT Inc | AXT | -1.1% | -16.7% | -8.9% | 82 | +7 | **89** | **CORE** | yes |
| 7 | QUALCOMM Incorporated | QCOM | 0.5% | -8.2% | -3.8% | 85 | +3 | **88** | **CORE** | yes |
| 8 | Broadcom Inc. | AVGO | 0.6% | -8.7% | -4.1% | 82 | +3 | **85** | **CORE** | yes |
| 9 | Sandisk Corporation | SNDK | -1.4% | -4.5% | -3.0% | 82 | +2 | **84** | **CORE** | yes |
| 10 | Corning Incorporated | GLW | -0.2% | -9.6% | -4.9% | 80 | +4 | **84** | **CORE** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Moderna, Inc. | MRNA | -0.7% | 7.6% | 3.5% | 100 | +3 | **100** | **CORE** | yes |
| 2 | Rocket Lab Corporation | RKLB | 4.9% | -1.8% | 1.5% | 100 | +1 | **100** | **CORE** | yes |
| 3 | IonQ, Inc. | IONQ | -0.5% | 11.3% | 5.4% | 79 | +4 | **83** | **CORE** | yes |
| 4 | USA Rare Earth, Inc. | USAR | -4.9% | -12.6% | -8.7% | 86 | -7 | **79** | **CORE** | yes |
| 5 | AST SpaceMobile, Inc. | ASTS | 1.1% | -8.0% | -3.5% | 80 | -3 | **77** | **CORE** | yes |
| 6 | Okta, Inc. | OKTA | 7.1% | 8.3% | 7.7% | 61 | +6 | **67** | **WATCH** | yes |
| 7 | Cerebras Systems Inc. | CBRS | -2.1% | -17.6% | -9.9% | 71 | -8 | **63** | **WATCH** | yes |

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
| 1 | Credo Technology Group Holding  | `CRDO` | 28.6 | 9.2 | -67.9% | 56.7% | 58.6% | decelerating | **100** | **CORE** |
| 2 | Marvell Technology, Inc. | `MRVL` | 91.7 | 17.0 | -81.5% | 99.5% | 80.1% | accelerating | **100** | **CORE** |
| 3 | Advanced Micro Devices, Inc. | `AMD` | 89.5 | 23.8 | -73.4% | 117.7% | 83.3% | accelerating | **100** | **CORE** |
| 4 | AXT Inc | `AXT` | 68.1 | 13.1 | -80.8% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 5 | Broadcom Inc. | `AVGO` | 37.8 | 16.2 | -57.3% | 65.5% | 64.6% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 47.7 | 14.6 | -69.3% | 51.8% | 38.8% | decelerating | **100** | **CORE** |
| 7 | Arm Holdings plc | `ARM` | 176.4 | 49.6 | -71.9% | 36.7% | 37.3% | accelerating | **97** | **CORE** |
| 8 | Oracle Corporation | `ORCL` | 15.2 | 8.8 | -42.3% | 35.7% | 45.7% | accelerating | **95** | **CORE** |
| 9 | Bloom Energy Corporation | `BE` | 114.4 | 35.3 | -69.2% | 64.8% | 59.8% | decelerating | **92** | **CORE** |
| 10 | NVIDIA Corporation | `NVDA` | 13.9 | 7.8 | -43.9% | 72.1% | 71.5% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.0 | 34.7 | 1051.2% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Alphabet Inc. | `GOOGL` | 14.9 | 18.6 | 25.2% | -23.8% | 27.4% | accelerating | **50** | **WATCH** |
| 3 | Circle Internet Group, Inc. | `CRCL` | 28.0 | 33.8 | 20.7% | -1.7% | 22.0% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 43.6 | 35.9 | -27.6% | 798.3 | 36.5% | -0.6% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **100** | **CORE** | 41.1 | 40.8 | -80.8% | -61.3 | 11.7% | -0.6% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 148.0 | 122.1 | -984.3% | -30.4 | 632.4% | -10.7% |
| 4 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 12.4 | 11.7 | 10.0% | 51.0 | 11.1% | 2.6% |
| 5 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 76.2 | 69.5 | -393.3% | -19.9 | 241.4% | -17.4% |
| 6 | IonQ, Inc. | `IONQ-USDT-SWAP` | **79** | **WATCH** | 37.8 | 33.0 | -306.3% | -21.9 | 71.2% | -0.8% |
| 7 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **71** | **WATCH** | 30.9 | 23.1 | -99.3% | 51.8 | 212.6% | — |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 3.9 | 4.1 | 20.8% | 12.9 | 15.4% | 5.4% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.4 | 2.2 | 58.0% | 14.4 | 38.1% | 59.5% |
| 3 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **85** | **WATCH** | 12.5 | 12.4 | 18.0% | 17.0 | 80.1% | 1.2% |
| 4 | NVIDIA Corporation | `NVDA-USDT-SWAP` | **83** | **CORE** | 8.7 | 8.5 | 66.1% | 7.8 | 71.5% | 3.2% |
| 5 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.5 | 3.3 | 72.7% | 2.5 | 22.7% | 11.0% |
| 6 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 10.2 | 10.4 | 47.1% | 19.7 | 20.8% | 0.1% |
| 7 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 5.2 | 5.6 | 16.8% | 23.5 | 21.2% | 0.9% |
| 8 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **77** | **WATCH** | 12.3 | 11.9 | 45.7% | 20.3 | 29.4% | — |
| 9 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 15.3 | 15.0 | 17.8% | 23.8 | 83.3% | 1.1% |
| 10 | Applovin Corporation | `APP-USDT-SWAP` | **75** | **CORE** | 18.9 | 18.9 | 77.8% | 20.7 | 26.0% | 2.6% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Sandisk Corporation | `SNDK` | 89.60 | 236.00 | **163.4%** | 24 | USD |
| 2 | AXT Inc | `AXT` | 33.36 | 82.77 | **148.1%** | 7 | USD |
| 3 | CoreWeave, Inc. | `CRWV` | 44.87 | 111.03 | **147.4%** | 40 | USD |
| 4 | Nebius Group N.V. | `NBIS` | 92.53 | 226.62 | **144.9%** | 21 | USD |
| 5 | Oracle Corporation | `ORCL` | 97.18 | 233.06 | **139.8%** | 40 | USD |
| 6 | SamsungElec | `SAMSUNG` | 182500.00 | 431972.22 | **136.7%** | 36 | KRW |
| 7 | Credo Technology Group Holding  | `CRDO` | 90.85 | 206.59 | **127.4%** | 19 | USD |
| 8 | SK hynix | `SKHYNIX` | 1239000.00 | 2790485.80 | **125.2%** | 39 | KRW |
| 9 | Micron Technology, Inc. | `MU` | 665.15 | 1461.69 | **119.8%** | 45 | USD |
| 10 | Cerebras Systems Inc. | `CBRS` | 96.19 | 208.92 | **117.2%** | 12 | USD |
| 11 | AST SpaceMobile, Inc. | `ASTS` | 27.18 | 55.68 | **104.9%** | 12 | USD |
| 12 | SOFTBANK GROUP CORP | `SOFTBANK` | 3278.00 | 6556.25 | **100.0%** | 18 | JPY |
| 13 | Super Micro Computer, Inc. | `SMCI` | 22.34 | 43.60 | **95.2%** | 15 | USD |
| 14 | Circle Internet Group, Inc. | `CRCL` | 46.42 | 90.51 | **95.0%** | 25 | USD |
| 15 | Western Digital Corporation | `WDC` | 298.52 | 569.50 | **90.8%** | 24 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 256.68 | 166.37 | **-35.2%** | 19 | USD |
| 2 | Apple Inc. | `AAPL` | 354.05 | 348.62 | **-1.5%** | 38 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 3.9 | 4.1 | 20.8% | 12.9 | 26.2% | 15.4% | 5.4% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 43.6 | 35.9 | -27.6% | 798.3 | 77.8% | 36.5% | -0.6% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 41.1 | 40.8 | -80.8% | -61.3 | 40.2% | 11.7% | -0.6% | **0** | **100 CORE** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.4 | 2.2 | 58.0% | 14.4 | 33.8% | 38.1% | 59.5% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 148.0 | 122.1 | -984.3% | -30.4 | 33.8% | 632.4% | -10.7% | **0** | **86 CORE** |
| Marvell Technology, Inc. | `MRVL` | 12.5 | 12.4 | 18.0% | 17.0 | 99.5% | 80.1% | 1.2% | **85 WATCH** | **13** |
| NVIDIA Corporation | `NVDA` | 8.7 | 8.5 | 66.1% | 7.8 | 72.1% | 71.5% | 3.2% | **83 CORE** | **10** |
| Sandisk Corporation | `SNDK` | 3.5 | 3.3 | 72.7% | 2.5 | 24.9% | 22.7% | 11.0% | **82 CORE** | **10** |
| Okta, Inc. | `OKTA` | 12.4 | 11.7 | 10.0% | 51.0 | 11.8% | 11.1% | 2.6% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 76.2 | 69.5 | -393.3% | -19.9 | 24.2% | 241.4% | -17.4% | **0** | **80 WATCH** |
| IonQ, Inc. | `IONQ` | 37.8 | 33.0 | -306.3% | -21.9 | -41.0% | 71.2% | -0.8% | **0** | **79 WATCH** |
| Advanced Micro Devices, Inc. | `AMD` | 15.3 | 15.0 | 17.8% | 23.8 | 117.7% | 83.3% | 1.1% | **77 WATCH** | **13** |
| Corning Incorporated | `GLW` | 5.2 | 5.6 | 16.8% | 23.5 | 34.8% | 21.2% | 0.9% | **77 WATCH** | **13** |
| Robinhood Markets, Inc. | `HOOD` | 12.3 | 11.9 | 45.7% | 20.3 | 39.7% | 29.4% | — | **77 WATCH** | **0** |
| Microsoft Corporation | `MSFT` | 10.2 | 10.4 | 47.1% | 19.7 | 20.8% | 20.8% | 0.1% | **77 WATCH** | **3** |
| Credo Technology Group Holding  | `CRDO` | 9.2 | 8.8 | 30.6% | 9.2 | 56.7% | 58.6% | 2.0% | **75 WATCH** | **18** |
| AXT Inc | `AXT` | 12.8 | 10.5 | 19.6% | 13.1 | 116.3% | 111.5% | 0.9% | **75 WATCH** | **28** |
| Broadcom Inc. | `AVGO` | 16.7 | 17.1 | 48.8% | 16.2 | 65.5% | 64.6% | 2.1% | **75 WATCH** | **18** |
| Western Digital Corporation | `WDC` | 7.7 | 7.7 | 40.9% | 7.5 | 60.8% | 39.0% | 2.4% | **75 WATCH** | **18** |
| Applied Materials, Inc. | `AMAT` | 7.3 | 7.2 | 32.9% | 12.7 | 28.8% | 21.5% | 1.0% | **75 WATCH** | **18** |
| Applovin Corporation | `APP` | 18.9 | 18.9 | 77.8% | 20.7 | 27.6% | 26.0% | 2.6% | **75 CORE** | **10** |
| Cerebras Systems Inc. | `CBRS` | 30.9 | 23.1 | -99.3% | 51.8 | 543.0% | 212.6% | — | **0** | **71 WATCH** |
| Oracle Corporation | `ORCL` | 4.2 | 6.0 | 34.3% | 8.8 | 35.7% | 45.7% | -15.1% | **70 WATCH** | **10** |
| Micron Technology, Inc. | `MU` | 5.7 | 5.4 | 74.6% | 3.3 | 16.8% | 14.2% | 3.9% | **70 CORE** | **30** |
| XIAOMI-W | `XIAOMI` | 1.5 | 1.3 | 3.3% | 17.5 | 39.0% | 15.8% | -5.6% | **70 WATCH** | **10** |
| Adobe Inc. | `ADBE` | 3.3 | 3.3 | 36.3% | 8.0 | 12.8% | 9.1% | 10.9% | **65 WATCH** | **30** |
| Tesla, Inc. | `TSLA` | 13.9 | 13.6 | 3.4% | 168.9 | 25.3% | 14.2% | 0.4% | **30** | **63** |
| Coherent Corp. | `COHR` | 5.7 | 6.1 | 14.1% | 14.6 | 51.8% | 38.8% | -3.7% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 10.7 | 10.8 | 33.0% | 33.5 | 12.3% | 8.0% | 2.1% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 8.2 | 8.7 | 32.2% | 27.5 | 5.5% | -3.2% | 1.0% | **0** | **58** |
| Meta Platforms, Inc. | `META` | 7.0 | 7.1 | 37.8% | 18.6 | 16.3% | 22.0% | 1.0% | **57 WATCH** | **38** |
| Arm Holdings plc | `ARM` | 30.0 | 29.5 | 17.0% | 49.6 | 36.7% | 37.3% | 0.7% | **55 WATCH** | **33** |
| IREN LIMITED | `IREN` | 8.2 | 17.8 | -72.9% | 49.4 | 108.4% | 207.7% | — | **0** | **55** |
| Netflix, Inc. | `NFLX` | 4.9 | 5.1 | 31.3% | 15.8 | 5.3% | 10.7% | 10.4% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.4 | 0.4 | -14.8% | -224.5 | 96.4% | 24.6% | -47.8% | **0** | **50** |
| Palantir Technologies Inc. | `PLTR` | 61.0 | 59.6 | 45.6% | 72.5 | 50.3% | 54.5% | 0.6% | **45** | **48** |
| Bloom Energy Corporation | `BE` | 14.6 | 14.7 | 14.3% | 35.3 | 64.8% | 59.8% | -0.0% | **45** | **35** |
| SamsungElec | `SAMSUNG` | 2.0 | 1.7 | 46.1% | 2.4 | 60.3% | 39.5% | 9.9% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.2 | 6.5% | 11.3% | -55.6% | **35** | **45** |
| Dell Technologies Inc. | `DELL` | 1.2 | 1.3 | 11.2% | 9.8 | 7.6% | 22.0% | -0.2% | **30** | **45** |
| Coinbase Global, Inc. | `COIN` | 4.8 | 4.4 | 0.1% | 39.0 | 1055.3% | 23.8% | 14.1% | **40** | **5** |
| Nebius Group N.V. | `NBIS` | 12.4 | 16.3 | -18.7% | -30.4 | -3930.8% | 290.1% | -75.2% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 2.5 | 8.8 | -0.5% | -24.9 | 25.0% | 107.6% | -78.7% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 2.3 | 5.8 | -6.3% | 11.1 | 174.5% | 6.1% | -5.5% | **0** | **40** |
| SK hynix | `SKHYNIX` | 3.2 | 3.0 | 74.5% | 2.3 | 49.1% | 59.2% | — | **30** | **5** |
| Lumentum Holdings Inc. | `LITE` | 13.5 | 13.4 | 23.4% | 13.9 | 60.1% | 58.4% | 0.3% | **30** | **23** |
| SK hynix | `SKHY` | 3.2 | 3.0 | 74.5% | 2.3 | 49.1% | 59.2% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.4 | 7.2 | 33.3% | 18.6 | -23.8% | 27.4% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.5 | 3.8 | 13.1% | 23.7 | -16.5% | 15.8% | -1.2% | **0** | **30** |
| Intel Corporation | `INTC` | 4.9 | 5.1 | 10.3% | 31.0 | 20.4% | 11.9% | 0.3% | **5** | **28** |
| BitMine Immersion Technologies, | `BMNR` | 58.5 | 56.3 | -216.3% | 12.4 | 137.9% | 197.6% | -1.4% | **25** | **10** |
| Strategy Inc | `MSTR` | 55.9 | 83.1 | -1100.1% | 3.7 | 457.6% | 3.1% | -11.7% | **25** | **25** |
| Applied Optoelectronics, Inc. | `AAOI` | 4.3 | 3.9 | -6.8% | 10.5 | 383.4% | 135.1% | -40.9% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 90.8 | 79.1 | 6252.0% | 34.7 | -79.8% | 22.8% | — | **0** | **25** |
| Circle Internet Group, Inc. | `CRCL` | 3.9 | 3.4 | 11.3% | 33.8 | -1.7% | 22.0% | 2.2% | **5** | **23** |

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
