# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-16 07:01 UTC  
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
| 1 | Robinhood Markets, Inc. | HOOD | -4.5% | -14.0% | -9.3% | 86 | +7 | **93** | **CORE** | yes |
| 2 | Taiwan Semiconductor Manufactur | TSM | -1.8% | -7.0% | -4.4% | 88 | +4 | **92** | **CORE** | yes |
| 3 | Marvell Technology, Inc. | MRVL | 1.1% | -3.1% | -1.0% | 90 | +1 | **91** | **CORE** | yes |
| 4 | NVIDIA Corporation | NVDA | -3.6% | -10.2% | -6.9% | 85 | +6 | **91** | **CORE** | yes |
| 5 | QUALCOMM Incorporated | QCOM | -1.6% | -9.3% | -5.5% | 85 | +4 | **89** | **CORE** | yes |
| 6 | Sandisk Corporation | SNDK | -4.6% | -12.0% | -8.3% | 82 | +7 | **89** | **CORE** | yes |
| 7 | AXT Inc | AXT | -2.3% | -8.5% | -5.4% | 82 | +4 | **86** | **CORE** | yes |
| 8 | Credo Technology Group Holding  | CRDO | 0.7% | -10.5% | -4.9% | 82 | +4 | **86** | **CORE** | yes |
| 9 | Advanced Micro Devices, Inc. | AMD | 1.8% | -5.0% | -1.6% | 84 | +1 | **85** | **CORE** | yes |
| 10 | Corning Incorporated | GLW | -1.1% | -8.6% | -4.9% | 80 | +4 | **84** | **CORE** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Rocket Lab Corporation | RKLB | 0.2% | -1.8% | -0.8% | 100 | -1 | **99** | **CORE** | yes |
| 2 | Moderna, Inc. | MRNA | -3.8% | -12.7% | -8.2% | 94 | -7 | **87** | **CORE** | yes |
| 3 | Cerebras Systems Inc. | CBRS | 6.8% | 2.8% | 4.8% | 75 | +4 | **79** | **CORE** | yes |
| 4 | IonQ, Inc. | IONQ | 4.8% | -7.5% | -1.4% | 79 | -1 | **78** | **CORE** | yes |
| 5 | AST SpaceMobile, Inc. | ASTS | -1.9% | -14.6% | -8.3% | 80 | -7 | **73** | **WATCH** | yes |
| 6 | USA Rare Earth, Inc. | USAR | -13.3% | -33.7% | -23.5% | 86 | -19 | **67** | **WATCH** | yes |
| 7 | Okta, Inc. | OKTA | 5.2% | -1.0% | 2.1% | 60 | +2 | **62** | **WATCH** | yes |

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
| 8 | AXT Inc | `AXT` | 75 | 100 | **82** | **CORE** |
| 9 | Credo Technology Group Holding  | `CRDO` | 75 | 100 | **82** | **CORE** |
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
| 1 | Marvell Technology, Inc. | `MRVL` | 93.2 | 17.2 | -81.5% | 99.5% | 80.1% | accelerating | **100** | **CORE** |
| 2 | AXT Inc | `AXT` | 64.7 | 12.4 | -80.8% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 3 | Credo Technology Group Holding  | `CRDO` | 26.5 | 8.5 | -67.8% | 56.7% | 57.6% | decelerating | **100** | **CORE** |
| 4 | Advanced Micro Devices, Inc. | `AMD` | 88.8 | 23.6 | -73.4% | 118.2% | 83.6% | accelerating | **100** | **CORE** |
| 5 | Broadcom Inc. | `AVGO` | 37.6 | 11.4 | -69.7% | 55.3% | 56.5% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 52.0 | 15.9 | -69.4% | 52.4% | 39.5% | decelerating | **100** | **CORE** |
| 7 | Bloom Energy Corporation | `BE` | 108.0 | 33.3 | -69.2% | 64.8% | 59.8% | decelerating | **96** | **CORE** |
| 8 | Oracle Corporation | `ORCL` | 18.5 | 10.0 | -46.0% | 32.7% | 44.8% | accelerating | **95** | **CORE** |
| 9 | Arm Holdings plc | `ARM` | 179.8 | 50.6 | -71.9% | 36.6% | 37.2% | accelerating | **95** | **CORE** |
| 10 | Robinhood Markets, Inc. | `HOOD` | 29.5 | 19.6 | -33.6% | 39.7% | 29.1% | accelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.2 | 37.1 | 1051.2% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Circle Internet Group, Inc. | `CRCL` | 24.6 | 33.1 | 34.6% | -1.6% | 21.8% | accelerating | **60** | **WATCH** |
| 3 | Alphabet Inc. | `GOOGL` | 13.7 | 17.0 | 24.3% | -23.8% | 27.8% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 43.5 | 35.8 | -27.6% | 796.6 | 36.5% | -0.6% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **94** | **WATCH** | 35.0 | 34.7 | -80.8% | -52.2 | 11.5% | -0.7% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 108.9 | 82.9 | -984.3% | -7.5 | 739.8% | -14.5% |
| 4 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 11.4 | 10.7 | 10.0% | 46.4 | 11.1% | 2.9% |
| 5 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 64.5 | 60.7 | -393.3% | -15.1 | 241.4% | -20.6% |
| 6 | IonQ, Inc. | `IONQ-USDT-SWAP` | **79** | **WATCH** | 36.2 | 31.5 | -306.3% | -20.9 | 71.5% | -0.9% |
| 7 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **75** | **WATCH** | 35.0 | 27.2 | -99.3% | 58.3 | 213.2% | — |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 3.6 | 3.8 | 20.8% | 12.0 | 15.4% | 5.8% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.3 | 2.1 | 58.0% | 13.6 | 38.1% | 63.3% |
| 3 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **85** | **WATCH** | 11.3 | 10.9 | 45.7% | 19.6 | 29.1% | — |
| 4 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **85** | **WATCH** | 12.7 | 12.6 | 18.0% | 17.2 | 80.1% | 1.2% |
| 5 | NVIDIA Corporation | `NVDA-USDT-SWAP` | **83** | **CORE** | 7.9 | 7.8 | 66.1% | 7.2 | 71.5% | 2.7% |
| 6 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.2 | 3.1 | 72.7% | 2.3 | 22.2% | 12.0% |
| 7 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 9.1 | 9.3 | 47.1% | 17.4 | 20.8% | 0.1% |
| 8 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 4.8 | 5.2 | 16.8% | 21.8 | 21.2% | 1.0% |
| 9 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 15.1 | 14.9 | 17.8% | 23.6 | 83.6% | 1.1% |
| 10 | Applovin Corporation | `APP-USDT-SWAP` | **75** | **CORE** | 18.8 | 18.9 | 77.8% | 20.6 | 26.1% | 2.6% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 7.61 | 22.50 | **195.7%** | 4 | USD |
| 2 | Sandisk Corporation | `SNDK` | 82.25 | 233.28 | **183.6%** | 24 | USD |
| 3 | Nebius Group N.V. | `NBIS` | 85.57 | 224.95 | **162.9%** | 22 | USD |
| 4 | AXT Inc | `AXT` | 31.68 | 82.77 | **161.3%** | 7 | USD |
| 5 | CoreWeave, Inc. | `CRWV` | 41.24 | 106.34 | **157.9%** | 41 | USD |
| 6 | SamsungElec | `SAMSUNG` | 174000.00 | 423777.78 | **143.6%** | 36 | KRW |
| 7 | AST SpaceMobile, Inc. | `ASTS` | 22.98 | 55.68 | **142.3%** | 12 | USD |
| 8 | Credo Technology Group Holding  | `CRDO` | 84.31 | 197.01 | **133.7%** | 21 | USD |
| 9 | SK hynix | `SKHYNIX` | 1176000.00 | 2728306.20 | **132.0%** | 39 | KRW |
| 10 | Circle Internet Group, Inc. | `CRCL` | 40.77 | 88.34 | **116.7%** | 26 | USD |
| 11 | Super Micro Computer, Inc. | `SMCI` | 21.09 | 43.60 | **106.7%** | 15 | USD |
| 12 | NVIDIA Corporation | `NVDA` | 119.22 | 232.07 | **94.7%** | 58 | USD |
| 13 | Coinbase Global, Inc. | `COIN` | 90.30 | 175.28 | **94.1%** | 35 | USD |
| 14 | Oracle Corporation | `ORCL` | 108.32 | 208.48 | **92.5%** | 40 | USD |
| 15 | Applied Materials, Inc. | `AMAT` | 290.13 | 549.54 | **89.4%** | 35 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 218.63 | 166.05 | **-24.0%** | 19 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 3.6 | 3.8 | 20.8% | 12.0 | 26.2% | 15.4% | 5.8% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 43.5 | 35.8 | -27.6% | 796.6 | 77.8% | 36.5% | -0.6% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 35.0 | 34.7 | -80.8% | -52.2 | 39.8% | 11.5% | -0.7% | **0** | **94 WATCH** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.3 | 2.1 | 58.0% | 13.6 | 33.8% | 38.1% | 63.3% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 108.9 | 82.9 | -984.3% | -7.5 | 33.8% | 739.8% | -14.5% | **0** | **86 CORE** |
| Robinhood Markets, Inc. | `HOOD` | 11.3 | 10.9 | 45.7% | 19.6 | 39.7% | 29.1% | — | **85 WATCH** | **0** |
| Marvell Technology, Inc. | `MRVL` | 12.7 | 12.6 | 18.0% | 17.2 | 99.5% | 80.1% | 1.2% | **85 WATCH** | **13** |
| NVIDIA Corporation | `NVDA` | 7.9 | 7.8 | 66.1% | 7.2 | 72.3% | 71.5% | 2.7% | **83 CORE** | **10** |
| Sandisk Corporation | `SNDK` | 3.2 | 3.1 | 72.7% | 2.3 | 24.4% | 22.2% | 12.0% | **82 CORE** | **10** |
| Okta, Inc. | `OKTA` | 11.4 | 10.7 | 10.0% | 46.4 | 11.8% | 11.1% | 2.9% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 64.5 | 60.7 | -393.3% | -15.1 | 24.2% | 241.4% | -20.6% | **0** | **80 WATCH** |
| IonQ, Inc. | `IONQ` | 36.2 | 31.5 | -306.3% | -20.9 | -41.0% | 71.5% | -0.9% | **0** | **79 WATCH** |
| Advanced Micro Devices, Inc. | `AMD` | 15.1 | 14.9 | 17.8% | 23.6 | 118.2% | 83.6% | 1.1% | **77 WATCH** | **13** |
| Corning Incorporated | `GLW` | 4.8 | 5.2 | 16.8% | 21.8 | 34.7% | 21.2% | 1.0% | **77 WATCH** | **13** |
| Microsoft Corporation | `MSFT` | 9.1 | 9.3 | 47.1% | 17.4 | 20.8% | 20.8% | 0.1% | **77 WATCH** | **3** |
| AXT Inc | `AXT` | 12.2 | 9.9 | 19.6% | 12.4 | 116.3% | 111.5% | 0.9% | **75 WATCH** | **28** |
| Credo Technology Group Holding  | `CRDO` | 8.6 | 8.1 | 30.6% | 8.5 | 56.7% | 57.6% | 2.1% | **75 WATCH** | **18** |
| Applied Materials, Inc. | `AMAT` | 6.6 | 6.6 | 32.9% | 11.7 | 28.3% | 21.0% | 1.0% | **75 WATCH** | **18** |
| Broadcom Inc. | `AVGO` | 15.7 | 16.0 | 51.7% | 11.4 | 55.3% | 56.5% | 1.9% | **75 WATCH** | **18** |
| Western Digital Corporation | `WDC` | 8.1 | 8.1 | 40.9% | 7.9 | 60.8% | 39.0% | 2.3% | **75 WATCH** | **18** |
| Applovin Corporation | `APP` | 18.8 | 18.9 | 77.8% | 20.6 | 27.8% | 26.1% | 2.6% | **75 CORE** | **10** |
| Cerebras Systems Inc. | `CBRS` | 35.0 | 27.2 | -99.3% | 58.3 | 573.6% | 213.2% | — | **0** | **75 WATCH** |
| Micron Technology, Inc. | `MU` | 6.3 | 6.0 | 74.6% | 3.6 | 16.4% | 14.4% | 3.5% | **70 CORE** | **30** |
| Oracle Corporation | `ORCL` | 4.3 | 6.0 | 35.2% | 10.0 | 32.7% | 44.8% | -14.3% | **70 WATCH** | **10** |
| XIAOMI-W | `XIAOMI` | 1.5 | 1.3 | 3.3% | 17.3 | 38.7% | 15.7% | -5.7% | **70 WATCH** | **10** |
| Tesla, Inc. | `TSLA` | 14.0 | 13.7 | 3.4% | 169.1 | 25.3% | 14.3% | 0.4% | **30** | **63** |
| Coherent Corp. | `COHR` | 6.3 | 6.6 | 14.1% | 15.9 | 52.4% | 39.5% | -3.4% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 9.9 | 10.0 | 33.0% | 31.0 | 12.4% | 8.1% | 2.2% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 7.9 | 8.4 | 32.2% | 26.4 | 5.5% | -3.2% | 1.1% | **0** | **58** |
| Meta Platforms, Inc. | `META` | 7.0 | 7.1 | 37.8% | 18.5 | 16.3% | 22.0% | 1.0% | **57 WATCH** | **38** |
| Arm Holdings plc | `ARM` | 30.6 | 30.1 | 17.0% | 50.6 | 36.6% | 37.2% | 0.7% | **55 WATCH** | **33** |
| IREN LIMITED | `IREN` | 7.2 | 16.9 | -72.9% | 43.9 | 113.0% | 211.3% | — | **0** | **55** |
| Dell Technologies Inc. | `DELL` | 1.0 | 1.2 | 11.3% | 8.6 | 7.6% | 22.1% | 2.8% | **53** | **30** |
| Netflix, Inc. | `NFLX` | 4.8 | 5.0 | 31.3% | 15.6 | 4.8% | 10.6% | 10.6% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.4 | 0.4 | -14.8% | -235.4 | 96.4% | 24.9% | -45.6% | **0** | **50** |
| Palantir Technologies Inc. | `PLTR` | 58.8 | 57.4 | 45.6% | 69.9 | 50.3% | 54.5% | 0.6% | **45** | **48** |
| Bloom Energy Corporation | `BE` | 13.8 | 13.8 | 14.3% | 33.3 | 64.8% | 59.8% | -0.0% | **45** | **35** |
| Adobe Inc. | `ADBE` | 2.9 | 2.9 | 35.4% | 6.4 | 9.9% | 5.0% | — | **45** | **30** |
| SamsungElec | `SAMSUNG` | 1.9 | 1.6 | 46.1% | 2.3 | 59.1% | 38.6% | 10.4% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.0 | 6.5% | 11.3% | -58.9% | **35** | **45** |
| Coinbase Global, Inc. | `COIN` | 4.4 | 4.0 | 0.1% | 36.3 | 945.9% | 23.5% | 15.4% | **40** | **5** |
| Nebius Group N.V. | `NBIS` | 11.4 | 15.4 | -18.7% | -29.4 | -3930.8% | 286.0% | -81.4% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 2.3 | 8.6 | -0.5% | -25.7 | 30.1% | 107.7% | -84.6% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 2.6 | 5.9 | -6.3% | 12.8 | 174.5% | 5.9% | -4.8% | **0** | **40** |
| SK hynix | `SKHYNIX` | 3.1 | 2.7 | 74.5% | 2.2 | 47.7% | 57.9% | — | **30** | **5** |
| Lumentum Holdings Inc. | `LITE` | 14.2 | 14.0 | 23.4% | 14.6 | 60.2% | 58.6% | 0.3% | **30** | **23** |
| SK hynix | `SKHY` | 3.1 | 2.7 | 74.5% | 2.2 | 47.7% | 57.9% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 6.9 | 6.6 | 33.3% | 17.0 | -23.8% | 27.8% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.4 | 3.6 | 13.1% | 22.9 | -16.5% | 15.8% | -1.3% | **0** | **30** |
| Intel Corporation | `INTC` | 4.6 | 4.8 | 10.3% | 28.6 | 20.8% | 12.0% | 0.3% | **12** | **28** |
| Strategy Inc | `MSTR` | 49.9 | 76.6 | -1100.1% | 3.3 | 457.6% | 3.1% | -13.1% | **25** | **25** |
| BitMine Immersion Technologies, | `BMNR` | 54.5 | 52.3 | -216.3% | 11.6 | 137.9% | 197.6% | -1.5% | **25** | **10** |
| Applied Optoelectronics, Inc. | `AAOI` | 3.9 | 3.5 | -6.8% | 9.1 | 398.5% | 137.8% | -45.5% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 97.1 | 85.4 | 6252.0% | 37.1 | -79.8% | 22.8% | — | **0** | **25** |
| Circle Internet Group, Inc. | `CRCL` | 3.5 | 2.9 | 11.3% | 33.1 | -1.6% | 21.8% | 2.5% | **13** | **15** |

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
