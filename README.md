# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-06 20:41 UTC  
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
| 1 | QUALCOMM Incorporated | QCOM | -0.0% | -9.7% | -4.8% | 85 | +4 | **89** | **CORE** | yes |
| 2 | NVIDIA Corporation | NVDA | 0.0% | -7.8% | -3.9% | 85 | +3 | **88** | **CORE** | yes |
| 3 | Marvell Technology, Inc. | MRVL | -0.0% | 8.1% | 4.0% | 90 | -3 | **87** | **CORE** | yes |
| 4 | Taiwan Semiconductor Manufactur | TSM | -0.0% | 1.4% | 0.7% | 88 | -1 | **87** | **CORE** | yes |
| 5 | Credo Technology Group Holding  | CRDO | 0.0% | -11.5% | -5.8% | 82 | +5 | **87** | **CORE** | yes |
| 6 | AXT Inc | AXT | -0.0% | 0.9% | 0.5% | 82 | +0 | **82** | **CORE** | yes |
| 7 | Oracle Corporation | ORCL | 0.0% | -9.0% | -4.5% | 78 | +4 | **82** | **CORE** | yes |
| 8 | Advanced Micro Devices, Inc. | AMD | -0.0% | 6.3% | 3.1% | 84 | -3 | **81** | **CORE** | yes |
| 9 | Broadcom Inc. | AVGO | 0.0% | 1.5% | 0.8% | 82 | -1 | **81** | **CORE** | yes |
| 10 | Applovin Corporation | APP | 0.0% | -2.9% | -1.5% | 79 | +1 | **80** | **CORE** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Moderna, Inc. | MRNA | 0.0% | 10.8% | 5.4% | 100 | +4 | **100** | **CORE** | yes |
| 2 | Rocket Lab Corporation | RKLB | -0.0% | 9.9% | 5.0% | 100 | +4 | **100** | **CORE** | yes |
| 3 | USA Rare Earth, Inc. | USAR | -0.0% | 12.0% | 6.0% | 86 | +5 | **91** | **CORE** | yes |
| 4 | IonQ, Inc. | IONQ | 0.0% | 24.1% | 12.1% | 79 | +10 | **89** | **CORE** | yes |
| 5 | AST SpaceMobile, Inc. | ASTS | -0.0% | 4.1% | 2.0% | 80 | +2 | **82** | **CORE** | yes |
| 6 | Cerebras Systems Inc. | CBRS | -0.0% | 11.8% | 5.9% | 75 | +5 | **80** | **CORE** | yes |
| 7 | Okta, Inc. | OKTA | -0.0% | 10.1% | 5.0% | 61 | +4 | **65** | **WATCH** | yes |
| 8 | IREN LIMITED | IREN | 0.0% | 6.4% | 3.2% | 55 | +3 | **58** | **WATCH** | yes |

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
| 10 | Robinhood Markets, Inc. | `HOOD` | 77 | 86 | **80** | **CORE** |

## Combined model — SHORT

Weighted score: **70% fundamental + 30% P/E trend**.

| Rank | Company | OKX | Fundamental SHORT | P/E trend SHORT | Combined | Signal |
|---:|---|---|---:|---:|---:|---|
| 1 | Rocket Lab Corporation | `RKLB` | 100 | 0 | **100** | **CORE** |
| 2 | Moderna, Inc. | `MRNA` | 100 | 0 | **100** | **CORE** |
| 3 | USA Rare Earth, Inc. | `USAR` | 86 | 0 | **86** | **CORE** |
| 4 | AST SpaceMobile, Inc. | `ASTS` | 80 | 0 | **80** | **WATCH** |
| 5 | IonQ, Inc. | `IONQ` | 79 | 0 | **79** | **WATCH** |
| 6 | Cerebras Systems Inc. | `CBRS` | 75 | 0 | **75** | **WATCH** |
| 7 | Okta, Inc. | `OKTA` | 80 | 18 | **61** | **WATCH** |

## P/E Compression + Growth — LONG

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | LONG score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Credo Technology Group Holding  | `CRDO` | 32.2 | 10.3 | -68.0% | 56.7% | 58.1% | decelerating | **100** | **CORE** |
| 2 | Marvell Technology, Inc. | `MRVL` | 94.9 | 17.6 | -81.5% | 99.7% | 80.0% | accelerating | **100** | **CORE** |
| 3 | AXT Inc | `AXT` | 74.9 | 14.4 | -80.8% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 4 | Advanced Micro Devices, Inc. | `AMD` | 96.4 | 25.6 | -73.4% | 117.7% | 83.3% | accelerating | **100** | **CORE** |
| 5 | Broadcom Inc. | `AVGO` | 38.4 | 16.4 | -57.3% | 65.4% | 64.5% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 50.6 | 15.5 | -69.3% | 51.8% | 38.8% | decelerating | **100** | **CORE** |
| 7 | Oracle Corporation | `ORCL` | 15.3 | 8.8 | -42.3% | 35.7% | 45.7% | accelerating | **95** | **CORE** |
| 8 | Arm Holdings plc | `ARM` | 185.5 | 52.2 | -71.9% | 36.5% | 37.3% | accelerating | **95** | **CORE** |
| 9 | Bloom Energy Corporation | `BE` | 130.6 | 40.3 | -69.2% | 64.8% | 59.8% | decelerating | **92** | **CORE** |
| 10 | NVIDIA Corporation | `NVDA` | 14.9 | 8.4 | -43.9% | 72.0% | 71.6% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.1 | 36.2 | 1051.2% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Alphabet Inc. | `GOOGL` | 14.9 | 18.7 | 25.2% | -23.8% | 27.4% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 42.7 | 35.0 | -27.6% | 781.4 | 36.5% | -0.6% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **100** | **CORE** | 40.6 | 40.2 | -80.8% | -60.5 | 11.7% | -0.6% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 174.4 | 148.4 | -984.3% | -35.8 | 632.4% | -9.1% |
| 4 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 12.6 | 11.9 | 10.0% | 52.2 | 11.1% | 2.6% |
| 5 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 78.4 | 71.1 | -393.3% | -20.5 | 241.4% | -16.9% |
| 6 | IonQ, Inc. | `IONQ-USDT-SWAP` | **79** | **WATCH** | 37.7 | 32.9 | -306.3% | -21.8 | 71.2% | -0.8% |
| 7 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **75** | **WATCH** | 33.9 | 26.1 | -99.3% | 56.7 | 214.4% | — |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 4.0 | 4.2 | 20.8% | 13.3 | 15.4% | 5.3% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.4 | 2.4 | 58.0% | 15.3 | 38.1% | 56.1% |
| 3 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **85** | **WATCH** | 13.0 | 12.8 | 18.0% | 17.6 | 80.0% | 1.2% |
| 4 | Applovin Corporation | `APP-USDT-SWAP` | **83** | **CORE** | 16.9 | 16.9 | 77.8% | 18.5 | 25.7% | 2.9% |
| 5 | NVIDIA Corporation | `NVDA-USDT-SWAP` | **83** | **CORE** | 9.3 | 9.1 | 66.1% | 8.4 | 71.6% | 3.0% |
| 6 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 4.0 | 3.9 | 72.7% | 2.9 | 22.7% | 9.6% |
| 7 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 9.6 | 9.8 | 47.1% | 18.6 | 20.8% | 0.1% |
| 8 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 5.5 | 5.9 | 16.8% | 24.8 | 21.2% | 0.9% |
| 9 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **77** | **WATCH** | 12.2 | 11.8 | 45.7% | 20.2 | 29.4% | — |
| 10 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 16.4 | 16.1 | 17.8% | 25.6 | 83.3% | 1.0% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Applied Optoelectronics, Inc. | `AAOI` | 39.25 | 109.00 | **177.7%** | 5 | USD |
| 2 | Oracle Corporation | `ORCL` | 97.52 | 236.18 | **142.2%** | 40 | USD |
| 3 | SamsungElec | `SAMSUNG` | 188800.00 | 444472.22 | **135.4%** | 36 | KRW |
| 4 | CoreWeave, Inc. | `CRWV` | 47.94 | 111.22 | **132.0%** | 40 | USD |
| 5 | Sandisk Corporation | `SNDK` | 102.46 | 236.00 | **130.3%** | 24 | USD |
| 6 | SK hynix | `SKHYNIX` | 1253000.00 | 2852024.20 | **127.6%** | 39 | KRW |
| 7 | AXT Inc | `AXT` | 36.70 | 82.77 | **125.5%** | 7 | USD |
| 8 | Nebius Group N.V. | `NBIS` | 101.65 | 226.62 | **122.9%** | 21 | USD |
| 9 | Credo Technology Group Holding  | `CRDO` | 102.25 | 213.10 | **108.4%** | 19 | USD |
| 10 | Circle Internet Group, Inc. | `CRCL` | 44.70 | 92.91 | **107.9%** | 25 | USD |
| 11 | SOFTBANK GROUP CORP | `SOFTBANK` | 3169.00 | 6556.25 | **106.9%** | 18 | JPY |
| 12 | Micron Technology, Inc. | `MU` | 727.08 | 1499.69 | **106.3%** | 45 | USD |
| 13 | Coinbase Global, Inc. | `COIN` | 91.32 | 185.55 | **103.2%** | 36 | USD |
| 14 | Cerebras Systems Inc. | `CBRS` | 105.36 | 210.18 | **99.5%** | 11 | USD |
| 15 | AST SpaceMobile, Inc. | `ASTS` | 27.94 | 55.68 | **99.3%** | 12 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 253.34 | 166.37 | **-34.3%** | 19 | USD |
| 2 | Okta, Inc. | `OKTA` | 228.41 | 225.31 | **-1.4%** | 42 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 4.0 | 4.2 | 20.8% | 13.3 | 26.2% | 15.4% | 5.3% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 42.7 | 35.0 | -27.6% | 781.4 | 77.8% | 36.5% | -0.6% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 40.6 | 40.2 | -80.8% | -60.5 | 40.2% | 11.7% | -0.6% | **0** | **100 CORE** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.4 | 2.4 | 58.0% | 15.3 | 33.8% | 38.1% | 56.1% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 174.4 | 148.4 | -984.3% | -35.8 | 33.8% | 632.4% | -9.1% | **0** | **86 CORE** |
| Marvell Technology, Inc. | `MRVL` | 13.0 | 12.8 | 18.0% | 17.6 | 99.7% | 80.0% | 1.2% | **85 WATCH** | **13** |
| NVIDIA Corporation | `NVDA` | 9.3 | 9.1 | 66.1% | 8.4 | 72.0% | 71.6% | 3.0% | **83 CORE** | **10** |
| Applovin Corporation | `APP` | 16.9 | 16.9 | 77.8% | 18.5 | 27.4% | 25.7% | 2.9% | **83 CORE** | **10** |
| Sandisk Corporation | `SNDK` | 4.0 | 3.9 | 72.7% | 2.9 | 24.9% | 22.7% | 9.6% | **82 CORE** | **10** |
| Okta, Inc. | `OKTA` | 12.6 | 11.9 | 10.0% | 52.2 | 11.8% | 11.1% | 2.6% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 78.4 | 71.1 | -393.3% | -20.5 | 24.2% | 241.4% | -16.9% | **0** | **80 WATCH** |
| IonQ, Inc. | `IONQ` | 37.7 | 32.9 | -306.3% | -21.8 | -41.0% | 71.2% | -0.8% | **0** | **79 WATCH** |
| Advanced Micro Devices, Inc. | `AMD` | 16.4 | 16.1 | 17.8% | 25.6 | 117.7% | 83.3% | 1.0% | **77 WATCH** | **13** |
| Robinhood Markets, Inc. | `HOOD` | 12.2 | 11.8 | 45.7% | 20.2 | 39.7% | 29.4% | — | **77 WATCH** | **0** |
| Microsoft Corporation | `MSFT` | 9.6 | 9.8 | 47.1% | 18.6 | 20.8% | 20.8% | 0.1% | **77 WATCH** | **3** |
| Corning Incorporated | `GLW` | 5.5 | 5.9 | 16.8% | 24.8 | 34.8% | 21.2% | 0.9% | **77 WATCH** | **13** |
| Credo Technology Group Holding  | `CRDO` | 10.4 | 9.9 | 30.6% | 10.3 | 56.7% | 58.1% | 1.8% | **75 WATCH** | **18** |
| AXT Inc | `AXT` | 14.1 | 11.8 | 19.6% | 14.4 | 116.3% | 111.5% | 0.8% | **75 WATCH** | **28** |
| Broadcom Inc. | `AVGO` | 17.0 | 17.4 | 48.8% | 16.4 | 65.4% | 64.5% | 2.0% | **75 WATCH** | **18** |
| Applied Materials, Inc. | `AMAT` | 7.4 | 7.3 | 32.9% | 13.0 | 28.4% | 21.1% | 1.0% | **75 WATCH** | **18** |
| Western Digital Corporation | `WDC` | 8.2 | 8.1 | 40.9% | 8.0 | 60.8% | 39.1% | 2.3% | **75 WATCH** | **18** |
| Cerebras Systems Inc. | `CBRS` | 33.9 | 26.1 | -99.3% | 56.7 | 543.0% | 214.4% | — | **0** | **75 WATCH** |
| Oracle Corporation | `ORCL` | 4.2 | 6.0 | 34.3% | 8.8 | 35.7% | 45.7% | -15.1% | **70 WATCH** | **10** |
| XIAOMI-W | `XIAOMI` | 1.4 | 1.3 | 3.3% | 16.9 | 39.0% | 15.8% | -5.8% | **70 WATCH** | **10** |
| Micron Technology, Inc. | `MU` | 6.2 | 5.9 | 74.6% | 3.6 | 16.8% | 14.7% | 3.5% | **70 CORE** | **30** |
| Adobe Inc. | `ADBE` | 3.3 | 3.3 | 36.3% | 8.0 | 12.7% | 9.1% | 11.0% | **65 WATCH** | **30** |
| Tesla, Inc. | `TSLA` | 15.7 | 15.4 | 3.4% | 190.2 | 25.3% | 14.2% | 0.3% | **30** | **63** |
| Coherent Corp. | `COHR` | 6.1 | 6.5 | 14.1% | 15.5 | 51.8% | 38.8% | -3.5% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 10.5 | 10.6 | 33.0% | 32.7 | 12.4% | 8.1% | 2.1% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 8.1 | 8.6 | 32.2% | 27.1 | 5.5% | -3.1% | 1.1% | **0** | **58** |
| Meta Platforms, Inc. | `META` | 6.6 | 6.8 | 37.8% | 17.6 | 16.5% | 21.9% | 1.1% | **57 WATCH** | **38** |
| Arm Holdings plc | `ARM` | 31.6 | 31.0 | 17.0% | 52.2 | 36.5% | 37.3% | 0.7% | **55 WATCH** | **33** |
| Bloom Energy Corporation | `BE` | 16.6 | 16.7 | 14.3% | 40.3 | 64.8% | 59.8% | -0.0% | **40** | **55** |
| IREN LIMITED | `IREN` | 8.8 | 18.5 | -72.9% | 53.6 | 116.3% | 207.7% | — | **0** | **55** |
| Netflix, Inc. | `NFLX` | 4.8 | 5.0 | 31.3% | 15.4 | 5.4% | 10.7% | 10.7% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.4 | 0.4 | -14.8% | -226.6 | 96.4% | 24.6% | -47.4% | **0** | **50** |
| Palantir Technologies Inc. | `PLTR` | 58.8 | 57.4 | 45.6% | 69.9 | 50.3% | 54.5% | 0.6% | **45** | **48** |
| SamsungElec | `SAMSUNG` | 2.1 | 1.8 | 46.1% | 2.5 | 61.4% | 40.6% | 9.6% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.5 | 6.5% | 11.3% | -50.7% | **35** | **45** |
| Dell Technologies Inc. | `DELL` | 1.3 | 1.4 | 11.2% | 10.2 | 7.6% | 21.8% | -0.2% | **30** | **45** |
| Circle Internet Group, Inc. | `CRCL` | 3.8 | 3.2 | 11.3% | 32.5 | 1.2% | 22.6% | 2.3% | **20** | **43** |
| Coinbase Global, Inc. | `COIN` | 4.4 | 4.1 | 0.1% | 36.1 | 1063.3% | 24.7% | 15.2% | **40** | **5** |
| Nebius Group N.V. | `NBIS` | 13.6 | 17.6 | -18.7% | -33.4 | -3930.8% | 290.1% | -68.5% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 2.7 | 9.0 | -0.5% | -26.6 | 25.0% | 107.6% | -73.7% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 2.2 | 5.7 | -6.3% | 10.7 | 174.5% | 6.1% | -5.7% | **0** | **40** |
| SK hynix | `SKHYNIX` | 3.3 | 3.0 | 74.5% | 2.3 | 49.9% | 60.2% | — | **30** | **5** |
| Lumentum Holdings Inc. | `LITE` | 14.0 | 13.9 | 23.4% | 14.4 | 60.1% | 58.4% | 0.3% | **30** | **23** |
| SK hynix | `SKHY` | 3.3 | 3.0 | 74.5% | 2.3 | 49.9% | 60.2% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.4 | 7.2 | 33.3% | 18.7 | -23.8% | 27.4% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.5 | 3.7 | 13.1% | 23.3 | -16.6% | 15.8% | -1.3% | **0** | **30** |
| Intel Corporation | `INTC` | 5.2 | 5.4 | 10.3% | 32.7 | 20.4% | 11.9% | 0.3% | **5** | **28** |
| Strategy Inc | `MSTR` | 55.4 | 83.1 | -1100.1% | 3.7 | 457.6% | 3.1% | -11.8% | **25** | **25** |
| BitMine Immersion Technologies, | `BMNR` | 61.6 | 59.4 | -216.3% | 13.1 | 137.9% | 197.6% | -1.3% | **25** | **10** |
| Applied Optoelectronics, Inc. | `AAOI` | 4.8 | 4.4 | -6.8% | 11.7 | 383.4% | 135.1% | -36.7% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 94.7 | 82.9 | 6252.0% | 36.2 | -79.8% | 22.8% | — | **0** | **25** |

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
