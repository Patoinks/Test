# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-10 23:00 UTC  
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
| 1 | Marvell Technology, Inc. | MRVL | -5.7% | -10.1% | -7.9% | 90 | +6 | **96** | **CORE** | yes |
| 2 | Taiwan Semiconductor Manufactur | TSM | -5.0% | -13.8% | -9.4% | 88 | +8 | **96** | **CORE** | yes |
| 3 | Credo Technology Group Holding  | CRDO | -7.9% | -23.6% | -15.7% | 82 | +13 | **95** | **CORE** | yes |
| 4 | NVIDIA Corporation | NVDA | -5.5% | -16.6% | -11.0% | 85 | +9 | **94** | **CORE** | yes |
| 5 | Advanced Micro Devices, Inc. | AMD | -6.9% | -16.9% | -11.9% | 84 | +10 | **94** | **CORE** | yes |
| 6 | AXT Inc | AXT | -5.6% | -21.0% | -13.3% | 82 | +11 | **93** | **CORE** | yes |
| 7 | Sandisk Corporation | SNDK | -8.6% | -15.5% | -12.0% | 82 | +10 | **92** | **CORE** | yes |
| 8 | QUALCOMM Incorporated | QCOM | -5.6% | -10.1% | -7.8% | 85 | +6 | **91** | **CORE** | yes |
| 9 | Corning Incorporated | GLW | -6.9% | -15.5% | -11.2% | 80 | +9 | **89** | **CORE** | yes |
| 10 | Robinhood Markets, Inc. | HOOD | -6.9% | -5.5% | -6.2% | 80 | +5 | **85** | **CORE** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Rocket Lab Corporation | RKLB | -2.4% | -5.8% | -4.1% | 100 | -3 | **97** | **CORE** | yes |
| 2 | Moderna, Inc. | MRNA | -4.7% | -3.0% | -3.8% | 94 | -3 | **91** | **CORE** | yes |
| 3 | USA Rare Earth, Inc. | USAR | -7.9% | -18.6% | -13.3% | 86 | -11 | **75** | **CORE** | yes |
| 4 | IonQ, Inc. | IONQ | -6.7% | -13.3% | -10.0% | 79 | -8 | **71** | **WATCH** | yes |
| 5 | AST SpaceMobile, Inc. | ASTS | -7.4% | -18.0% | -12.7% | 80 | -10 | **70** | **WATCH** | yes |
| 6 | Cerebras Systems Inc. | CBRS | -5.0% | -21.4% | -13.2% | 75 | -11 | **64** | **WATCH** | yes |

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
| 2 | Moderna, Inc. | `MRNA` | 94 | 0 | **94** | **WATCH** |
| 3 | USA Rare Earth, Inc. | `USAR` | 86 | 0 | **86** | **CORE** |
| 4 | AST SpaceMobile, Inc. | `ASTS` | 80 | 0 | **80** | **WATCH** |
| 5 | IonQ, Inc. | `IONQ` | 79 | 0 | **79** | **WATCH** |
| 6 | Cerebras Systems Inc. | `CBRS` | 75 | 0 | **75** | **WATCH** |
| 7 | Okta, Inc. | `OKTA` | 80 | 13 | **60** | **WATCH** |

## P/E Compression + Growth — LONG

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | LONG score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Marvell Technology, Inc. | `MRVL` | 90.7 | 16.8 | -81.5% | 99.4% | 80.1% | accelerating | **100** | **CORE** |
| 2 | Credo Technology Group Holding  | `CRDO` | 26.3 | 8.7 | -66.7% | 56.7% | 58.6% | decelerating | **100** | **CORE** |
| 3 | Advanced Micro Devices, Inc. | `AMD` | 87.1 | 23.1 | -73.4% | 118.2% | 83.6% | accelerating | **100** | **CORE** |
| 4 | AXT Inc | `AXT` | 64.1 | 12.8 | -80.0% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 5 | Broadcom Inc. | `AVGO` | 40.9 | 16.7 | -59.1% | 54.7% | 54.7% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 47.5 | 15.2 | -68.0% | 51.8% | 39.1% | decelerating | **100** | **CORE** |
| 7 | Arm Holdings plc | `ARM` | 174.9 | 49.2 | -71.9% | 36.7% | 37.3% | accelerating | **97** | **CORE** |
| 8 | Bloom Energy Corporation | `BE` | 109.3 | 33.7 | -69.2% | 64.8% | 59.8% | decelerating | **96** | **CORE** |
| 9 | Oracle Corporation | `ORCL` | 14.8 | 8.8 | -40.9% | 35.6% | 45.4% | accelerating | **95** | **CORE** |
| 10 | NVIDIA Corporation | `NVDA` | 13.2 | 7.5 | -42.8% | 72.5% | 71.7% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 2.8 | 35.2 | 1173.2% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Alphabet Inc. | `GOOGL` | 14.4 | 17.7 | 22.9% | -23.8% | 27.8% | accelerating | **50** | **WATCH** |
| 3 | Circle Internet Group, Inc. | `CRCL` | 27.6 | 33.4 | 20.7% | -1.4% | 21.8% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 43.2 | 36.5 | -27.6% | 791.7 | 36.5% | -0.6% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **94** | **WATCH** | 38.3 | 39.7 | -80.8% | -57.0 | 11.7% | -0.6% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 151.2 | 138.2 | -984.3% | -10.5 | 632.4% | -10.5% |
| 4 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 10.9 | 10.8 | 10.0% | 44.8 | 11.1% | 3.0% |
| 5 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 69.9 | 68.9 | -393.3% | -18.3 | 241.4% | -18.9% |
| 6 | IonQ, Inc. | `IONQ-USDT-SWAP` | **79** | **WATCH** | 36.5 | 34.3 | -306.3% | -21.1 | 71.5% | -0.9% |
| 7 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **75** | **WATCH** | 32.4 | 26.3 | -99.3% | 54.2 | 213.2% | — |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 3.8 | 4.2 | 20.8% | 12.5 | 15.4% | 5.6% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.3 | 2.3 | 58.0% | 13.8 | 38.1% | 62.0% |
| 3 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **85** | **WATCH** | 12.4 | 13.0 | 18.0% | 16.8 | 80.1% | 1.2% |
| 4 | NVIDIA Corporation | `NVDA-USDT-SWAP` | **83** | **CORE** | 8.4 | 8.7 | 66.1% | 7.5 | 71.7% | 3.3% |
| 5 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.4 | 3.5 | 72.7% | 2.4 | 22.7% | 11.6% |
| 6 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 9.5 | 10.0 | 47.1% | 18.2 | 20.8% | 0.1% |
| 7 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 4.9 | 5.7 | 16.8% | 22.2 | 21.2% | 1.0% |
| 8 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **77** | **WATCH** | 12.3 | 12.7 | 45.7% | 20.2 | 29.4% | — |
| 9 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 14.8 | 15.7 | 17.8% | 23.1 | 83.6% | 1.1% |
| 10 | Applovin Corporation | `APP-USDT-SWAP` | **75** | **CORE** | 19.1 | 19.1 | 77.8% | 20.9 | 26.0% | 2.6% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Sandisk Corporation | `SNDK` | 85.43 | 235.99 | **176.2%** | 24 | USD |
| 2 | AXT Inc | `AXT` | 32.67 | 82.77 | **153.4%** | 7 | USD |
| 3 | Nebius Group N.V. | `NBIS` | 90.23 | 224.95 | **149.3%** | 22 | USD |
| 4 | CoreWeave, Inc. | `CRWV` | 43.93 | 109.29 | **148.8%** | 41 | USD |
| 5 | Credo Technology Group Holding  | `CRDO` | 86.78 | 206.59 | **138.1%** | 19 | USD |
| 6 | Oracle Corporation | `ORCL` | 96.76 | 227.50 | **135.1%** | 41 | USD |
| 7 | SamsungElec | `SAMSUNG` | 186900.00 | 430166.66 | **130.2%** | 36 | KRW |
| 8 | AST SpaceMobile, Inc. | `ASTS` | 24.93 | 55.68 | **123.4%** | 12 | USD |
| 9 | SK hynix | `SKHYNIX` | 1268000.00 | 2778947.20 | **119.2%** | 39 | KRW |
| 10 | Micron Technology, Inc. | `MU` | 709.77 | 1431.69 | **101.7%** | 45 | USD |
| 11 | Cerebras Systems Inc. | `CBRS` | 100.69 | 200.92 | **99.5%** | 13 | USD |
| 12 | Super Micro Computer, Inc. | `SMCI` | 22.37 | 43.60 | **94.9%** | 15 | USD |
| 13 | Circle Internet Group, Inc. | `CRCL` | 45.88 | 89.07 | **94.1%** | 26 | USD |
| 14 | Western Digital Corporation | `WDC` | 296.74 | 569.50 | **91.9%** | 24 | USD |
| 15 | SOFTBANK GROUP CORP | `SOFTBANK` | 3458.00 | 6556.25 | **89.6%** | 18 | JPY |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 238.70 | 166.37 | **-30.3%** | 19 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 3.8 | 4.2 | 20.8% | 12.5 | 26.2% | 15.4% | 5.6% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 43.2 | 36.5 | -27.6% | 791.7 | 77.8% | 36.5% | -0.6% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 38.3 | 39.7 | -80.8% | -57.0 | 40.2% | 11.7% | -0.6% | **0** | **94 WATCH** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.3 | 2.3 | 58.0% | 13.8 | 33.8% | 38.1% | 62.0% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 151.2 | 138.2 | -984.3% | -10.5 | 33.8% | 632.4% | -10.5% | **0** | **86 CORE** |
| Marvell Technology, Inc. | `MRVL` | 12.4 | 13.0 | 18.0% | 16.8 | 99.4% | 80.1% | 1.2% | **85 WATCH** | **13** |
| NVIDIA Corporation | `NVDA` | 8.4 | 8.7 | 66.1% | 7.5 | 72.5% | 71.7% | 3.3% | **83 CORE** | **10** |
| Sandisk Corporation | `SNDK` | 3.4 | 3.5 | 72.7% | 2.4 | 24.9% | 22.7% | 11.6% | **82 CORE** | **10** |
| Okta, Inc. | `OKTA` | 10.9 | 10.8 | 10.0% | 44.8 | 11.8% | 11.1% | 3.0% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 69.9 | 68.9 | -393.3% | -18.3 | 24.2% | 241.4% | -18.9% | **0** | **80 WATCH** |
| IonQ, Inc. | `IONQ` | 36.5 | 34.3 | -306.3% | -21.1 | -41.0% | 71.5% | -0.9% | **0** | **79 WATCH** |
| Advanced Micro Devices, Inc. | `AMD` | 14.8 | 15.7 | 17.8% | 23.1 | 118.2% | 83.6% | 1.1% | **77 WATCH** | **13** |
| Corning Incorporated | `GLW` | 4.9 | 5.7 | 16.8% | 22.2 | 34.8% | 21.2% | 1.0% | **77 WATCH** | **13** |
| Robinhood Markets, Inc. | `HOOD` | 12.3 | 12.7 | 45.7% | 20.2 | 40.1% | 29.4% | — | **77 WATCH** | **0** |
| Microsoft Corporation | `MSFT` | 9.5 | 10.0 | 47.1% | 18.2 | 20.8% | 20.8% | 0.1% | **77 WATCH** | **3** |
| Credo Technology Group Holding  | `CRDO` | 8.8 | 9.1 | 30.6% | 8.7 | 56.7% | 58.6% | 2.1% | **75 WATCH** | **18** |
| AXT Inc | `AXT` | 12.6 | 11.0 | 19.6% | 12.8 | 116.3% | 111.5% | 0.9% | **75 WATCH** | **28** |
| Applied Materials, Inc. | `AMAT` | 6.8 | 7.4 | 32.9% | 11.9 | 28.5% | 21.1% | 1.1% | **75 WATCH** | **18** |
| Broadcom Inc. | `AVGO` | 14.5 | 14.5 | 51.7% | 16.7 | 54.7% | 54.7% | 1.6% | **75 WATCH** | **28** |
| Western Digital Corporation | `WDC` | 7.7 | 8.1 | 40.9% | 7.5 | 60.8% | 39.0% | 2.5% | **75 WATCH** | **18** |
| Applovin Corporation | `APP` | 19.1 | 19.1 | 77.8% | 20.9 | 27.6% | 26.0% | 2.6% | **75 CORE** | **10** |
| Cerebras Systems Inc. | `CBRS` | 32.4 | 26.3 | -99.3% | 54.2 | 573.6% | 213.2% | — | **0** | **75 WATCH** |
| Oracle Corporation | `ORCL` | 4.2 | 6.1 | 34.3% | 8.8 | 35.6% | 45.4% | -15.2% | **70 WATCH** | **10** |
| Micron Technology, Inc. | `MU` | 6.0 | 6.0 | 74.6% | 3.5 | 16.4% | 13.8% | 3.6% | **70 CORE** | **30** |
| XIAOMI-W | `XIAOMI` | 1.4 | 1.3 | 3.3% | 17.0 | 39.0% | 15.8% | -5.8% | **70 WATCH** | **10** |
| Tesla, Inc. | `TSLA` | 13.3 | 13.0 | 3.4% | 160.7 | 25.3% | 14.1% | 0.4% | **30** | **63** |
| Coherent Corp. | `COHR` | 6.0 | 6.4 | 14.1% | 15.2 | 51.8% | 39.1% | -3.6% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 10.4 | 10.8 | 33.0% | 32.3 | 12.4% | 8.1% | 2.1% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 8.0 | 8.6 | 32.2% | 26.9 | 5.5% | -3.2% | 1.1% | **0** | **58** |
| Meta Platforms, Inc. | `META` | 6.9 | 7.0 | 37.8% | 18.3 | 16.3% | 22.0% | 1.0% | **57 WATCH** | **38** |
| Arm Holdings plc | `ARM` | 29.8 | 31.0 | 17.0% | 49.2 | 36.7% | 37.3% | 0.7% | **55 WATCH** | **33** |
| Adobe Inc. | `ADBE` | 3.0 | 3.0 | 35.4% | 6.6 | 9.9% | 7.3% | — | **55** | **15** |
| IREN LIMITED | `IREN` | 8.4 | 18.4 | -72.9% | 50.9 | 108.4% | 207.7% | — | **0** | **55** |
| Netflix, Inc. | `NFLX` | 5.0 | 5.1 | 31.3% | 15.9 | 5.3% | 10.6% | 10.3% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.4 | 0.4 | -14.8% | -220.1 | 96.4% | 24.9% | -48.8% | **0** | **50** |
| Palantir Technologies Inc. | `PLTR` | 59.8 | 60.9 | 45.6% | 71.1 | 50.3% | 54.5% | 0.6% | **45** | **48** |
| Bloom Energy Corporation | `BE` | 13.9 | 15.0 | 14.3% | 33.7 | 64.8% | 59.8% | -0.0% | **45** | **35** |
| SamsungElec | `SAMSUNG` | 2.0 | 1.7 | 46.1% | 2.5 | 59.9% | 39.1% | 9.7% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.2 | 6.5% | 11.3% | -55.5% | **35** | **45** |
| Dell Technologies Inc. | `DELL` | 1.3 | 1.4 | 11.2% | 9.5 | 7.6% | 22.0% | -0.2% | **30** | **45** |
| Nebius Group N.V. | `NBIS` | 12.1 | 17.4 | -18.7% | -31.0 | -3930.8% | 286.0% | -77.2% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 2.5 | 8.9 | -0.5% | -27.3 | 28.6% | 107.7% | -80.4% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 2.4 | 5.9 | -6.3% | 11.7 | 174.5% | 6.1% | -5.2% | **0** | **40** |
| Coinbase Global, Inc. | `COIN` | 4.9 | 4.9 | 0.1% | 40.4 | 1055.3% | 24.3% | 13.8% | **35** | **25** |
| SK hynix | `SKHYNIX` | 3.3 | 3.0 | 74.5% | 2.4 | 48.5% | 58.8% | — | **30** | **5** |
| Lumentum Holdings Inc. | `LITE` | 13.4 | 14.0 | 23.4% | 13.8 | 60.1% | 58.9% | 0.3% | **30** | **23** |
| SK hynix | `SKHY` | 3.3 | 3.0 | 74.5% | 2.4 | 48.5% | 58.8% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.1 | 7.2 | 33.3% | 17.7 | -23.8% | 27.8% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.4 | 3.7 | 13.1% | 22.9 | -16.5% | 15.8% | -1.3% | **0** | **30** |
| Intel Corporation | `INTC` | 4.7 | 5.3 | 10.3% | 29.8 | 20.4% | 11.9% | 0.3% | **12** | **28** |
| Strategy Inc | `MSTR` | 55.9 | 87.9 | -1100.1% | 3.7 | 457.6% | 3.1% | -11.7% | **25** | **25** |
| BitMine Immersion Technologies, | `BMNR` | 58.5 | 60.6 | -216.3% | 12.4 | 137.9% | 197.6% | -1.4% | **25** | **10** |
| Applied Optoelectronics, Inc. | `AAOI` | 4.2 | 4.2 | -6.8% | 10.3 | 383.4% | 135.1% | -41.9% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 92.0 | 88.7 | 6252.0% | 35.2 | -79.8% | 22.8% | — | **0** | **25** |
| Circle Internet Group, Inc. | `CRCL` | 3.9 | 3.6 | 11.3% | 33.4 | -1.4% | 21.8% | 2.2% | **5** | **23** |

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
