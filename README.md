# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-29 03:45 UTC  
**Availability scope:** user-confirmed OKX EEA Stock Futures / X-Perp  
**OKX stock/ETF markets in configured universe:** 72  
**Public companies analysed:** 55  
**SHORT CORE:** 3  
**LONG CORE:** 3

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
| 1 | Marvell Technology, Inc. | MRVL | 0.8% | -7.4% | -3.3% | 90 | +3 | **93** | **CORE** | yes |
| 2 | AXT Inc | AXT | -3.7% | -16.7% | -10.2% | 82 | +8 | **90** | **CORE** | yes |
| 3 | Taiwan Semiconductor Manufactur | TSM | -0.0% | -2.8% | -1.4% | 88 | +1 | **89** | **CORE** | yes |
| 4 | QUALCOMM Incorporated | QCOM | -0.3% | -0.4% | -0.4% | 85 | +0 | **85** | **CORE** | yes |
| 5 | Advanced Micro Devices, Inc. | AMD | 0.6% | -4.1% | -1.7% | 84 | +1 | **85** | **CORE** | yes |
| 6 | Credo Technology Group Holding  | CRDO | -0.9% | -7.4% | -4.1% | 82 | +3 | **85** | **CORE** | yes |
| 7 | Sandisk Corporation | SNDK | 0.3% | -4.5% | -2.1% | 82 | +2 | **84** | **CORE** | yes |
| 8 | Robinhood Markets, Inc. | HOOD | -3.7% | -1.6% | -2.6% | 80 | +2 | **82** | **CORE** | yes |
| 9 | Broadcom Inc. | AVGO | 1.4% | 1.1% | 1.3% | 82 | -1 | **81** | **CORE** | yes |
| 10 | Corning Incorporated | GLW | -0.0% | -3.3% | -1.7% | 80 | +1 | **81** | **CORE** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | USA Rare Earth, Inc. | USAR | 13.1% | 32.6% | 22.9% | 86 | +18 | **100** | **CORE** | yes |
| 2 | Rocket Lab Corporation | RKLB | -4.0% | -11.3% | -7.6% | 100 | -6 | **94** | **CORE** | yes |
| 3 | Moderna, Inc. | MRNA | -6.4% | -4.4% | -5.4% | 94 | -4 | **90** | **CORE** | yes |
| 4 | Cerebras Systems Inc. | CBRS | -5.1% | -11.9% | -8.5% | 82 | -7 | **75** | **CORE** | yes |
| 5 | AST SpaceMobile, Inc. | ASTS | -4.8% | -19.3% | -12.0% | 80 | -10 | **70** | **WATCH** | yes |
| 6 | IonQ, Inc. | IONQ | -4.7% | -18.4% | -11.5% | 79 | -9 | **70** | **WATCH** | yes |
| 7 | Okta, Inc. | OKTA | 0.2% | 3.0% | 1.6% | 61 | +1 | **62** | **WATCH** | yes |

## Combined model — LONG

Weighted score: **70% fundamental + 30% P/E trend**.

| Rank | Company | OKX | Fundamental LONG | P/E trend LONG | Combined | Signal |
|---:|---|---|---:|---:|---:|---|
| 1 | Marvell Technology, Inc. | `MRVL` | 85 | 100 | **90** | **CORE** |
| 2 | Taiwan Semiconductor Manufactur | `TSM` | 90 | 85 | **88** | **CORE** |
| 3 | QUALCOMM Incorporated | `QCOM` | 100 | 50 | **85** | **CORE** |
| 4 | Advanced Micro Devices, Inc. | `AMD` | 77 | 100 | **84** | **CORE** |
| 5 | Sandisk Corporation | `SNDK` | 82 | 82 | **82** | **CORE** |
| 6 | AXT Inc | `AXT` | 75 | 100 | **82** | **CORE** |
| 7 | Credo Technology Group Holding  | `CRDO` | 75 | 100 | **82** | **CORE** |
| 8 | Broadcom Inc. | `AVGO` | 75 | 100 | **82** | **CORE** |
| 9 | Robinhood Markets, Inc. | `HOOD` | 77 | 86 | **80** | **CORE** |
| 10 | Corning Incorporated | `GLW` | 77 | 86 | **80** | **CORE** |

## Combined model — SHORT

Weighted score: **70% fundamental + 30% P/E trend**.

| Rank | Company | OKX | Fundamental SHORT | P/E trend SHORT | Combined | Signal |
|---:|---|---|---:|---:|---:|---|
| 1 | Rocket Lab Corporation | `RKLB` | 100 | 0 | **100** | **CORE** |
| 2 | Moderna, Inc. | `MRNA` | 94 | 0 | **94** | **WATCH** |
| 3 | USA Rare Earth, Inc. | `USAR` | 86 | 0 | **86** | **CORE** |
| 4 | Cerebras Systems Inc. | `CBRS` | 82 | 0 | **82** | **WATCH** |
| 5 | AST SpaceMobile, Inc. | `ASTS` | 80 | 0 | **80** | **WATCH** |
| 6 | IonQ, Inc. | `IONQ` | 79 | 0 | **79** | **WATCH** |
| 7 | Okta, Inc. | `OKTA` | 80 | 18 | **61** | **WATCH** |

## P/E Compression + Growth — LONG

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | LONG score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Marvell Technology, Inc. | `MRVL` | 101.2 | 18.7 | -81.5% | 99.5% | 80.1% | accelerating | **100** | **CORE** |
| 2 | AXT Inc | `AXT` | 69.2 | 13.3 | -80.8% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 3 | Advanced Micro Devices, Inc. | `AMD` | 103.4 | 27.4 | -73.5% | 118.1% | 83.7% | accelerating | **100** | **CORE** |
| 4 | Credo Technology Group Holding  | `CRDO` | 29.4 | 9.4 | -67.8% | 56.5% | 57.8% | decelerating | **100** | **CORE** |
| 5 | Broadcom Inc. | `AVGO` | 43.4 | 13.1 | -69.8% | 56.0% | 56.5% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 52.2 | 16.0 | -69.4% | 52.4% | 39.5% | decelerating | **100** | **CORE** |
| 7 | Oracle Corporation | `ORCL` | 20.1 | 10.8 | -46.1% | 32.5% | 45.0% | accelerating | **95** | **CORE** |
| 8 | Arm Holdings plc | `ARM` | 215.1 | 60.5 | -71.9% | 36.7% | 37.3% | accelerating | **95** | **CORE** |
| 9 | Bloom Energy Corporation | `BE` | 132.2 | 39.8 | -69.9% | 64.8% | 60.4% | decelerating | **92** | **CORE** |
| 10 | NVIDIA Corporation | `NVDA` | 15.2 | 8.5 | -44.1% | 72.4% | 71.7% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.5 | 39.8 | 1051.2% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Circle Internet Group, Inc. | `CRCL` | 27.9 | 37.5 | 34.6% | -2.8% | 21.2% | accelerating | **60** | **WATCH** |
| 3 | Alphabet Inc. | `GOOGL` | 15.2 | 18.8 | 23.8% | -23.6% | 27.9% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 41.4 | 33.8 | -27.6% | 757.3 | 36.4% | -0.6% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **94** | **WATCH** | 37.6 | 37.3 | -80.8% | -56.1 | 12.2% | -0.6% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 160.1 | 134.1 | -984.3% | -11.1 | 653.3% | -9.9% |
| 4 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **82** | **WATCH** | 40.0 | 32.2 | -99.3% | 66.4 | 213.4% | — |
| 5 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 12.8 | 12.1 | 10.0% | 51.9 | 11.1% | 2.6% |
| 6 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 74.3 | 68.1 | -393.3% | -17.5 | 242.1% | -17.8% |
| 7 | IonQ, Inc. | `IONQ-USDT-SWAP` | **79** | **WATCH** | 36.0 | 31.3 | -306.3% | -20.5 | 71.5% | -0.9% |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 4.1 | 4.3 | 20.8% | 13.5 | 15.4% | 5.2% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.4 | 2.3 | 58.0% | 14.9 | 38.1% | 57.8% |
| 3 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **85** | **WATCH** | 13.8 | 13.6 | 18.0% | 18.7 | 80.1% | 1.1% |
| 4 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.4 | 3.3 | 72.7% | 2.5 | 22.6% | 11.3% |
| 5 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 9.9 | 10.1 | 47.1% | 19.1 | 20.8% | 0.1% |
| 6 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 5.2 | 5.6 | 16.8% | 23.5 | 21.2% | 0.9% |
| 7 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **77** | **WATCH** | 13.1 | 12.6 | 45.7% | 23.3 | 28.6% | — |
| 8 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 17.6 | 17.3 | 17.8% | 27.4 | 83.7% | 0.9% |
| 9 | Applied Materials, Inc. | `AMAT-USDT-SWAP` | **75** | **WATCH** | 6.9 | 6.9 | 32.9% | 12.3 | 20.7% | 1.0% |
| 10 | Broadcom Inc. | `AVGO-USDT-SWAP` | **75** | **WATCH** | 18.1 | 18.4 | 51.7% | 13.1 | 56.5% | 1.7% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | USA Rare Earth, Inc. | `USAR` | 6.89 | 20.34 | **195.0%** | 7 | USD |
| 2 | Hyperliquid Strategies Inc | `PURR` | 8.16 | 22.50 | **175.7%** | 4 | USD |
| 3 | Sandisk Corporation | `SNDK` | 87.70 | 220.45 | **151.4%** | 24 | USD |
| 4 | AXT Inc | `AXT` | 33.90 | 82.77 | **144.2%** | 7 | USD |
| 5 | SamsungElec | `SAMSUNG` | 180500.00 | 422388.88 | **134.0%** | 36 | KRW |
| 6 | Nebius Group N.V. | `NBIS` | 93.86 | 218.27 | **132.6%** | 22 | USD |
| 7 | SK hynix | `SKHYNIX` | 1171000.00 | 2719844.80 | **132.3%** | 39 | KRW |
| 8 | Credo Technology Group Holding  | `CRDO` | 93.34 | 197.01 | **111.1%** | 21 | USD |
| 9 | AST SpaceMobile, Inc. | `ASTS` | 26.50 | 53.32 | **101.2%** | 13 | USD |
| 10 | Circle Internet Group, Inc. | `CRCL` | 46.28 | 86.80 | **87.6%** | 26 | USD |
| 11 | CoreWeave, Inc. | `CRWV` | 57.79 | 105.68 | **82.9%** | 41 | USD |
| 12 | IonQ, Inc. | `IONQ` | 29.57 | 53.46 | **80.8%** | 15 | USD |
| 13 | Applied Materials, Inc. | `AMAT` | 303.99 | 539.69 | **77.5%** | 35 | USD |
| 14 | Oracle Corporation | `ORCL` | 117.71 | 204.25 | **73.5%** | 41 | USD |
| 15 | Micron Technology, Inc. | `MU` | 746.26 | 1287.37 | **72.5%** | 46 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 234.82 | 169.89 | **-27.6%** | 19 | USD |
| 2 | Applovin Corporation | `APP` | 499.06 | 491.28 | **-1.6%** | 34 | USD |
| 3 | Okta, Inc. | `OKTA` | 230.97 | 227.57 | **-1.5%** | 42 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 4.1 | 4.3 | 20.8% | 13.5 | 26.3% | 15.4% | 5.2% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 41.4 | 33.8 | -27.6% | 757.3 | 77.3% | 36.4% | -0.6% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 37.6 | 37.3 | -80.8% | -56.1 | 39.9% | 12.2% | -0.6% | **0** | **94 WATCH** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.4 | 2.3 | 58.0% | 14.9 | 33.8% | 38.1% | 57.8% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 160.1 | 134.1 | -984.3% | -11.1 | 35.9% | 653.3% | -9.9% | **0** | **86 CORE** |
| Marvell Technology, Inc. | `MRVL` | 13.8 | 13.6 | 18.0% | 18.7 | 99.5% | 80.1% | 1.1% | **85 WATCH** | **13** |
| Sandisk Corporation | `SNDK` | 3.4 | 3.3 | 72.7% | 2.5 | 24.9% | 22.6% | 11.3% | **82 CORE** | **10** |
| Cerebras Systems Inc. | `CBRS` | 40.0 | 32.2 | -99.3% | 66.4 | 589.0% | 213.4% | — | **0** | **82 WATCH** |
| Okta, Inc. | `OKTA` | 12.8 | 12.1 | 10.0% | 51.9 | 11.8% | 11.1% | 2.6% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 74.3 | 68.1 | -393.3% | -17.5 | 21.6% | 242.1% | -17.8% | **0** | **80 WATCH** |
| IonQ, Inc. | `IONQ` | 36.0 | 31.3 | -306.3% | -20.5 | -40.1% | 71.5% | -0.9% | **0** | **79 WATCH** |
| Advanced Micro Devices, Inc. | `AMD` | 17.6 | 17.3 | 17.8% | 27.4 | 118.1% | 83.7% | 0.9% | **77 WATCH** | **13** |
| Robinhood Markets, Inc. | `HOOD` | 13.1 | 12.6 | 45.7% | 23.3 | 39.6% | 28.6% | — | **77 WATCH** | **0** |
| Corning Incorporated | `GLW` | 5.2 | 5.6 | 16.8% | 23.5 | 34.7% | 21.2% | 0.9% | **77 WATCH** | **13** |
| Microsoft Corporation | `MSFT` | 9.9 | 10.1 | 47.1% | 19.1 | 20.9% | 20.8% | 0.1% | **77 WATCH** | **3** |
| AXT Inc | `AXT` | 13.0 | 10.7 | 19.6% | 13.3 | 116.3% | 111.5% | 0.8% | **75 WATCH** | **28** |
| Credo Technology Group Holding  | `CRDO` | 9.5 | 9.0 | 30.6% | 9.4 | 56.5% | 57.8% | 1.9% | **75 WATCH** | **18** |
| Broadcom Inc. | `AVGO` | 18.1 | 18.4 | 51.7% | 13.1 | 56.0% | 56.5% | 1.7% | **75 WATCH** | **28** |
| NVIDIA Corporation | `NVDA` | 9.4 | 9.3 | 66.1% | 8.5 | 72.4% | 71.7% | 2.3% | **75 WATCH** | **18** |
| Western Digital Corporation | `WDC` | 9.3 | 9.2 | 40.9% | 9.0 | 60.8% | 39.0% | 2.0% | **75 WATCH** | **18** |
| Applied Materials, Inc. | `AMAT` | 6.9 | 6.9 | 32.9% | 12.3 | 27.9% | 20.7% | 1.0% | **75 WATCH** | **18** |
| Oracle Corporation | `ORCL` | 4.7 | 6.8 | 35.3% | 10.8 | 32.5% | 45.0% | -14.6% | **70 WATCH** | **10** |
| XIAOMI-W | `XIAOMI` | 1.4 | 1.3 | 3.3% | 17.0 | 38.7% | 15.7% | -5.8% | **70 WATCH** | **10** |
| Applovin Corporation | `APP` | 21.7 | 21.8 | 77.8% | 23.1 | 27.8% | 26.5% | 2.2% | **67 WATCH** | **18** |
| Micron Technology, Inc. | `MU` | 4.6 | 4.2 | 79.7% | 3.6 | 14.2% | 13.4% | 5.6% | **65 WATCH** | **30** |
| Tesla, Inc. | `TSLA` | 14.7 | 14.5 | 3.4% | 178.6 | 25.1% | 14.5% | 0.3% | **30** | **63** |
| Coherent Corp. | `COHR` | 6.3 | 6.6 | 14.1% | 16.0 | 52.4% | 39.5% | -3.4% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 10.4 | 10.5 | 33.0% | 32.5 | 12.4% | 8.1% | 2.1% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 8.0 | 8.5 | 32.2% | 26.8 | 5.3% | -3.4% | 1.1% | **0** | **58** |
| Netflix, Inc. | `NFLX` | 5.3 | 5.5 | 31.3% | 17.2 | 4.8% | 10.6% | 9.6% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.5 | 0.5 | -14.8% | -276.4 | 96.4% | 23.2% | -38.9% | **0** | **50** |
| Meta Platforms, Inc. | `META` | 7.7 | 7.8 | 37.8% | 20.5 | 16.2% | 22.0% | 0.9% | **49** | **38** |
| Palantir Technologies Inc. | `PLTR` | 68.4 | 67.0 | 45.6% | 80.6 | 50.4% | 55.1% | 0.5% | **33** | **48** |
| Bloom Energy Corporation | `BE` | 16.5 | 16.6 | 14.3% | 39.8 | 64.8% | 60.4% | -0.0% | **45** | **35** |
| Dell Technologies Inc. | `DELL` | 1.2 | 1.4 | 11.3% | 10.2 | 8.0% | 21.8% | 2.3% | **45** | **38** |
| Adobe Inc. | `ADBE` | 3.0 | 3.0 | 35.4% | 6.7 | 9.9% | 5.0% | — | **45** | **30** |
| SamsungElec | `SAMSUNG` | 2.0 | 1.6 | 46.1% | 2.4 | 58.8% | 38.4% | 10.1% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.8 | 7.0% | 11.7% | -46.5% | **35** | **45** |
| Arm Holdings plc | `ARM` | 36.6 | 36.1 | 17.0% | 60.5 | 36.7% | 37.3% | 0.6% | **43** | **33** |
| Lumentum Holdings Inc. | `LITE` | 15.4 | 15.2 | 23.4% | 15.8 | 60.2% | 58.9% | 0.2% | **10** | **43** |
| Coinbase Global, Inc. | `COIN` | 4.8 | 4.4 | 0.1% | 39.4 | 872.3% | 22.0% | 14.2% | **40** | **5** |
| Nebius Group N.V. | `NBIS` | 12.6 | 16.5 | -18.7% | -32.3 | -6713.0% | 288.1% | -74.2% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 3.3 | 9.5 | -0.5% | -35.6 | 29.7% | 107.3% | -60.4% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 3.0 | 6.5 | -6.3% | 14.6 | 174.5% | 5.9% | -4.2% | **0** | **40** |
| IREN LIMITED | `IREN` | 8.5 | 18.2 | -72.9% | 31.0 | 113.0% | 211.3% | — | **0** | **35** |
| SK hynix | `SKHYNIX` | 3.1 | 2.6 | 74.5% | 2.2 | 47.7% | 57.8% | — | **30** | **5** |
| SK hynix | `SKHY` | 3.1 | 2.6 | 74.5% | 2.2 | 47.7% | 57.8% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.6 | 7.4 | 33.3% | 18.8 | -23.6% | 27.9% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.7 | 4.0 | 13.1% | 25.1 | -16.4% | 15.9% | -1.2% | **0** | **30** |
| Intel Corporation | `INTC` | 5.2 | 5.4 | 10.3% | 32.6 | 20.8% | 12.0% | 0.3% | **5** | **28** |
| Strategy Inc | `MSTR` | 56.0 | 82.4 | -1100.1% | 3.7 | 209.9% | 3.1% | -11.7% | **25** | **25** |
| BitMine Immersion Technologies, | `BMNR` | 66.7 | 64.5 | -216.3% | 14.1 | 137.9% | 197.6% | -1.2% | **25** | **10** |
| Applied Optoelectronics, Inc. | `AAOI` | 3.9 | 3.5 | -6.8% | 9.1 | 398.5% | 137.8% | -45.3% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 104.1 | 92.4 | 6252.0% | 39.8 | -79.8% | 22.8% | — | **0** | **25** |
| Circle Internet Group, Inc. | `CRCL` | 3.9 | 3.4 | 11.3% | 37.5 | -2.8% | 21.2% | 2.2% | **5** | **23** |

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
