# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-18 18:11 UTC  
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
| 1 | Taiwan Semiconductor Manufactur | TSM | -0.2% | 7.7% | 3.8% | 88 | -3 | **85** | **CORE** | yes |
| 2 | Sandisk Corporation | SNDK | -7.6% | 4.2% | -1.7% | 82 | +1 | **83** | **CORE** | yes |
| 3 | QUALCOMM Incorporated | QCOM | 0.8% | 8.8% | 4.8% | 85 | -4 | **81** | **CORE** | yes |
| 4 | Marvell Technology, Inc. | MRVL | -1.3% | 17.2% | 7.9% | 84 | -6 | **78** | **CORE** | yes |
| 5 | Credo Technology Group Holding  | CRDO | -4.0% | 16.3% | 6.1% | 82 | -5 | **77** | **CORE** | yes |
| 6 | Broadcom Inc. | AVGO | 0.3% | 11.2% | 5.8% | 82 | -5 | **77** | **CORE** | yes |
| 7 | Corning Incorporated | GLW | -0.7% | 9.1% | 4.2% | 80 | -3 | **77** | **CORE** | yes |
| 8 | Robinhood Markets, Inc. | HOOD | 1.2% | 9.2% | 5.2% | 80 | -4 | **76** | **CORE** | yes |
| 9 | NVIDIA Corporation | NVDA | 0.8% | 8.9% | 4.9% | 80 | -4 | **76** | **CORE** | yes |
| 10 | Advanced Micro Devices, Inc. | AMD | 1.0% | 21.9% | 11.4% | 84 | -9 | **75** | **CORE** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Rocket Lab Corporation | RKLB | 2.7% | 4.4% | 3.6% | 100 | +3 | **100** | **CORE** | yes |
| 2 | Cerebras Systems Inc. | CBRS | 1.5% | 36.4% | 19.0% | 82 | +15 | **97** | **CORE** | yes |
| 3 | Moderna, Inc. | MRNA | 1.5% | 4.5% | 3.0% | 94 | +2 | **96** | **CORE** | yes |
| 4 | IonQ, Inc. | IONQ | 9.0% | 24.2% | 16.6% | 82 | +13 | **95** | **CORE** | yes |
| 5 | AST SpaceMobile, Inc. | ASTS | 1.6% | 10.4% | 6.0% | 80 | +5 | **85** | **CORE** | yes |
| 6 | USA Rare Earth, Inc. | USAR | 0.6% | -21.9% | -10.7% | 86 | -9 | **77** | **CORE** | yes |
| 7 | Okta, Inc. | OKTA | 4.7% | 14.0% | 9.4% | 61 | +8 | **69** | **WATCH** | yes |
| 8 | IREN LIMITED | IREN | 3.8% | 13.5% | 8.6% | 55 | +7 | **62** | **WATCH** | yes |

## Combined model — LONG

Weighted score: **70% fundamental + 30% P/E trend**.

| Rank | Company | OKX | Fundamental LONG | P/E trend LONG | Combined | Signal |
|---:|---|---|---:|---:|---:|---|
| 1 | Taiwan Semiconductor Manufactur | `TSM` | 90 | 85 | **88** | **CORE** |
| 2 | QUALCOMM Incorporated | `QCOM` | 100 | 50 | **85** | **CORE** |
| 3 | Marvell Technology, Inc. | `MRVL` | 77 | 100 | **84** | **CORE** |
| 4 | Advanced Micro Devices, Inc. | `AMD` | 77 | 100 | **84** | **CORE** |
| 5 | Sandisk Corporation | `SNDK` | 82 | 82 | **82** | **CORE** |
| 6 | Broadcom Inc. | `AVGO` | 75 | 100 | **82** | **CORE** |
| 7 | Credo Technology Group Holding  | `CRDO` | 75 | 100 | **82** | **CORE** |
| 8 | AXT Inc | `AXT` | 75 | 100 | **82** | **CORE** |
| 9 | Corning Incorporated | `GLW` | 77 | 86 | **80** | **CORE** |
| 10 | Robinhood Markets, Inc. | `HOOD` | 77 | 86 | **80** | **CORE** |

## Combined model — SHORT

Weighted score: **70% fundamental + 30% P/E trend**.

| Rank | Company | OKX | Fundamental SHORT | P/E trend SHORT | Combined | Signal |
|---:|---|---|---:|---:|---:|---|
| 1 | Rocket Lab Corporation | `RKLB` | 100 | 0 | **100** | **CORE** |
| 2 | Moderna, Inc. | `MRNA` | 94 | 0 | **94** | **WATCH** |
| 3 | USA Rare Earth, Inc. | `USAR` | 86 | 0 | **86** | **CORE** |
| 4 | Cerebras Systems Inc. | `CBRS` | 82 | 0 | **82** | **WATCH** |
| 5 | IonQ, Inc. | `IONQ` | 82 | 0 | **82** | **WATCH** |
| 6 | AST SpaceMobile, Inc. | `ASTS` | 80 | 0 | **80** | **WATCH** |
| 7 | Okta, Inc. | `OKTA` | 80 | 18 | **61** | **WATCH** |

## P/E Compression + Growth — LONG

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | LONG score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Marvell Technology, Inc. | `MRVL` | 109.0 | 20.2 | -81.5% | 99.5% | 80.1% | accelerating | **100** | **CORE** |
| 2 | Broadcom Inc. | `AVGO` | 41.7 | 12.7 | -69.5% | 55.3% | 56.5% | decelerating | **100** | **CORE** |
| 3 | Credo Technology Group Holding  | `CRDO` | 32.3 | 10.4 | -67.8% | 56.7% | 57.6% | decelerating | **100** | **CORE** |
| 4 | Advanced Micro Devices, Inc. | `AMD` | 109.4 | 29.1 | -73.4% | 118.2% | 83.6% | accelerating | **100** | **CORE** |
| 5 | AXT Inc | `AXT` | 81.5 | 15.7 | -80.8% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 60.8 | 18.6 | -69.4% | 52.4% | 39.5% | decelerating | **100** | **CORE** |
| 7 | Oracle Corporation | `ORCL` | 20.4 | 11.0 | -46.0% | 32.3% | 44.8% | accelerating | **95** | **CORE** |
| 8 | Arm Holdings plc | `ARM` | 222.6 | 62.6 | -71.9% | 36.6% | 37.2% | accelerating | **95** | **CORE** |
| 9 | Bloom Energy Corporation | `BE` | 128.2 | 39.5 | -69.2% | 64.8% | 59.8% | decelerating | **92** | **CORE** |
| 10 | NVIDIA Corporation | `NVDA` | 14.9 | 8.4 | -44.0% | 72.3% | 71.5% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.4 | 39.1 | 1051.2% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Circle Internet Group, Inc. | `CRCL` | 27.5 | 37.0 | 34.6% | -1.6% | 21.8% | accelerating | **60** | **WATCH** |
| 3 | Alphabet Inc. | `GOOGL` | 14.7 | 18.3 | 24.3% | -23.8% | 27.8% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 44.5 | 35.6 | -27.6% | 814.6 | 36.5% | -0.6% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **94** | **WATCH** | 39.4 | 38.4 | -80.8% | -58.6 | 11.5% | -0.6% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 115.6 | 89.0 | -984.3% | -8.0 | 739.8% | -13.7% |
| 4 | IonQ, Inc. | `IONQ-USDT-SWAP` | **82** | **WATCH** | 43.8 | 35.3 | -306.3% | -25.0 | 71.5% | -0.7% |
| 5 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **82** | **WATCH** | 46.2 | 37.7 | -99.3% | 76.9 | 213.4% | — |
| 6 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 12.3 | 11.1 | 10.0% | 50.0 | 11.1% | 2.7% |
| 7 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 74.0 | 66.9 | -393.3% | -17.4 | 241.4% | -17.9% |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 4.2 | 4.4 | 20.8% | 13.9 | 15.4% | 5.0% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.4 | 2.4 | 58.0% | 15.2 | 38.1% | 56.4% |
| 3 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.5 | 3.6 | 72.7% | 2.5 | 22.6% | 11.1% |
| 4 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 9.6 | 9.6 | 47.1% | 18.5 | 20.8% | 0.1% |
| 5 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 5.4 | 5.9 | 16.8% | 24.4 | 21.2% | 0.9% |
| 6 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **77** | **WATCH** | 13.0 | 12.4 | 45.7% | 22.4 | 28.8% | — |
| 7 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 18.7 | 18.2 | 17.8% | 29.1 | 83.6% | 0.9% |
| 8 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **77** | **WATCH** | 14.9 | 14.9 | 18.0% | 20.2 | 80.1% | 1.0% |
| 9 | Applied Materials, Inc. | `AMAT-USDT-SWAP` | **75** | **WATCH** | 7.4 | 7.4 | 32.9% | 13.0 | 20.7% | 0.9% |
| 10 | Broadcom Inc. | `AVGO-USDT-SWAP` | **75** | **WATCH** | 17.5 | 17.7 | 51.7% | 12.7 | 56.5% | 1.8% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 8.03 | 22.50 | **180.4%** | 4 | USD |
| 2 | Applied Optoelectronics, Inc. | `AAOI` | 35.27 | 97.00 | **175.0%** | 6 | USD |
| 3 | Sandisk Corporation | `SNDK` | 89.21 | 223.07 | **150.1%** | 24 | USD |
| 4 | SamsungElec | `SAMSUNG` | 178100.00 | 422388.88 | **137.2%** | 36 | KRW |
| 5 | SK hynix | `SKHYNIX` | 1225000.00 | 2719844.80 | **122.0%** | 39 | KRW |
| 6 | AST SpaceMobile, Inc. | `ASTS` | 26.39 | 55.68 | **111.0%** | 12 | USD |
| 7 | Nebius Group N.V. | `NBIS` | 105.62 | 220.86 | **109.1%** | 22 | USD |
| 8 | AXT Inc | `AXT` | 39.92 | 82.77 | **107.3%** | 7 | USD |
| 9 | CoreWeave, Inc. | `CRWV` | 54.75 | 106.10 | **93.8%** | 41 | USD |
| 10 | Circle Internet Group, Inc. | `CRCL` | 45.63 | 88.34 | **93.6%** | 26 | USD |
| 11 | Credo Technology Group Holding  | `CRDO` | 102.82 | 197.01 | **91.6%** | 21 | USD |
| 12 | Coinbase Global, Inc. | `COIN` | 92.69 | 175.28 | **89.1%** | 35 | USD |
| 13 | Oracle Corporation | `ORCL` | 119.83 | 204.36 | **70.5%** | 40 | USD |
| 14 | Super Micro Computer, Inc. | `SMCI` | 25.60 | 43.60 | **70.3%** | 15 | USD |
| 15 | Micron Technology, Inc. | `MU` | 798.62 | 1352.80 | **69.4%** | 45 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 245.65 | 166.05 | **-32.4%** | 19 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 4.2 | 4.4 | 20.8% | 13.9 | 26.2% | 15.4% | 5.0% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 44.5 | 35.6 | -27.6% | 814.6 | 77.7% | 36.5% | -0.6% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 39.4 | 38.4 | -80.8% | -58.6 | 39.7% | 11.5% | -0.6% | **0** | **94 WATCH** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.4 | 2.4 | 58.0% | 15.2 | 33.8% | 38.1% | 56.4% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 115.6 | 89.0 | -984.3% | -8.0 | 33.8% | 739.8% | -13.7% | **0** | **86 CORE** |
| Sandisk Corporation | `SNDK` | 3.5 | 3.6 | 72.7% | 2.5 | 24.9% | 22.6% | 11.1% | **82 CORE** | **10** |
| Cerebras Systems Inc. | `CBRS` | 46.2 | 37.7 | -99.3% | 76.9 | 589.0% | 213.4% | — | **0** | **82 WATCH** |
| IonQ, Inc. | `IONQ` | 43.8 | 35.3 | -306.3% | -25.0 | -40.1% | 71.5% | -0.7% | **0** | **82 WATCH** |
| Okta, Inc. | `OKTA` | 12.3 | 11.1 | 10.0% | 50.0 | 11.8% | 11.1% | 2.7% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 74.0 | 66.9 | -393.3% | -17.4 | 24.2% | 241.4% | -17.9% | **0** | **80 WATCH** |
| Marvell Technology, Inc. | `MRVL` | 14.9 | 14.9 | 18.0% | 20.2 | 99.5% | 80.1% | 1.0% | **77 WATCH** | **13** |
| Corning Incorporated | `GLW` | 5.4 | 5.9 | 16.8% | 24.4 | 34.7% | 21.2% | 0.9% | **77 WATCH** | **13** |
| Robinhood Markets, Inc. | `HOOD` | 13.0 | 12.4 | 45.7% | 22.4 | 39.4% | 28.8% | — | **77 WATCH** | **0** |
| Advanced Micro Devices, Inc. | `AMD` | 18.7 | 18.2 | 17.8% | 29.1 | 118.2% | 83.6% | 0.9% | **77 WATCH** | **13** |
| Microsoft Corporation | `MSFT` | 9.6 | 9.6 | 47.1% | 18.5 | 20.8% | 20.8% | 0.1% | **77 WATCH** | **3** |
| Broadcom Inc. | `AVGO` | 17.5 | 17.7 | 51.7% | 12.7 | 55.3% | 56.5% | 1.8% | **75 WATCH** | **28** |
| Credo Technology Group Holding  | `CRDO` | 10.4 | 10.4 | 30.6% | 10.4 | 56.7% | 57.6% | 1.8% | **75 WATCH** | **18** |
| NVIDIA Corporation | `NVDA` | 9.2 | 9.0 | 66.1% | 8.4 | 72.3% | 71.5% | 2.3% | **75 WATCH** | **18** |
| Applied Materials, Inc. | `AMAT` | 7.4 | 7.4 | 32.9% | 13.0 | 27.9% | 20.7% | 0.9% | **75 WATCH** | **18** |
| AXT Inc | `AXT` | 15.3 | 12.5 | 19.6% | 15.7 | 116.3% | 111.5% | 0.7% | **75 WATCH** | **28** |
| Western Digital Corporation | `WDC` | 9.3 | 9.8 | 40.9% | 9.1 | 60.8% | 39.0% | 2.0% | **75 WATCH** | **18** |
| Oracle Corporation | `ORCL` | 4.8 | 6.9 | 35.3% | 11.0 | 32.3% | 44.8% | -14.3% | **70 WATCH** | **10** |
| XIAOMI-W | `XIAOMI` | 1.4 | 1.3 | 3.3% | 17.0 | 38.7% | 15.7% | -5.8% | **70 WATCH** | **10** |
| Applovin Corporation | `APP` | 21.0 | 19.6 | 77.8% | 23.0 | 27.8% | 26.1% | 2.3% | **67 WATCH** | **18** |
| Tesla, Inc. | `TSLA` | 14.9 | 14.1 | 3.4% | 180.4 | 25.3% | 14.3% | 0.3% | **30** | **63** |
| Coherent Corp. | `COHR` | 7.3 | 7.5 | 14.1% | 18.6 | 52.4% | 39.5% | -2.9% | **60 WATCH** | **35** |
| Micron Technology, Inc. | `MU` | 6.8 | 7.0 | 74.6% | 3.9 | 12.8% | 13.7% | 3.2% | **58 WATCH** | **30** |
| Apple Inc. | `AAPL` | 10.2 | 10.1 | 33.0% | 31.9 | 12.4% | 8.1% | 2.2% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 7.9 | 8.4 | 32.2% | 26.5 | 5.3% | -3.3% | 1.1% | **0** | **58** |
| IREN LIMITED | `IREN` | 8.4 | 17.7 | -72.9% | 50.7 | 113.0% | 211.3% | — | **0** | **55** |
| Netflix, Inc. | `NFLX` | 5.1 | 5.2 | 31.3% | 16.4 | 4.8% | 10.6% | 10.0% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.5 | 0.5 | -14.8% | -279.5 | 96.4% | 24.9% | -38.4% | **0** | **50** |
| Meta Platforms, Inc. | `META` | 7.6 | 7.6 | 37.8% | 20.1 | 16.3% | 22.0% | 0.9% | **49** | **38** |
| Palantir Technologies Inc. | `PLTR` | 67.3 | 63.0 | 45.6% | 80.0 | 50.3% | 54.5% | 0.5% | **33** | **48** |
| Dell Technologies Inc. | `DELL` | 1.2 | 1.4 | 11.3% | 10.2 | 8.0% | 21.8% | 2.3% | **45** | **38** |
| Bloom Energy Corporation | `BE` | 16.3 | 16.5 | 14.3% | 39.5 | 64.8% | 59.8% | -0.0% | **45** | **35** |
| Adobe Inc. | `ADBE` | 3.0 | 3.0 | 35.4% | 6.6 | 9.9% | 5.0% | — | **45** | **30** |
| SamsungElec | `SAMSUNG` | 2.0 | 1.6 | 46.1% | 2.4 | 58.8% | 38.4% | 10.2% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.7 | 6.5% | 11.3% | -48.5% | **35** | **45** |
| Arm Holdings plc | `ARM` | 37.9 | 37.1 | 17.0% | 62.6 | 36.6% | 37.2% | 0.5% | **43** | **33** |
| Lumentum Holdings Inc. | `LITE` | 16.7 | 16.8 | 23.4% | 17.2 | 60.2% | 58.6% | 0.2% | **10** | **43** |
| Coinbase Global, Inc. | `COIN` | 4.5 | 4.2 | 0.1% | 37.2 | 945.9% | 23.5% | 15.0% | **40** | **5** |
| Nebius Group N.V. | `NBIS` | 14.1 | 17.6 | -18.7% | -36.3 | -3930.8% | 286.2% | -65.9% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 3.1 | 9.2 | -0.5% | -34.1 | 30.1% | 107.7% | -63.7% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 2.9 | 6.4 | -6.3% | 14.3 | 174.5% | 5.9% | -4.3% | **0** | **40** |
| SK hynix | `SKHYNIX` | 3.2 | 2.9 | 74.5% | 2.3 | 47.7% | 57.8% | — | **30** | **5** |
| SK hynix | `SKHY` | 3.2 | 2.9 | 74.5% | 2.3 | 47.7% | 57.8% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.4 | 7.1 | 33.3% | 18.3 | -23.8% | 27.8% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.6 | 3.8 | 13.1% | 24.3 | -16.5% | 15.8% | -1.2% | **0** | **30** |
| Intel Corporation | `INTC` | 5.2 | 5.4 | 10.3% | 32.4 | 20.8% | 12.0% | 0.3% | **5** | **28** |
| BitMine Immersion Technologies, | `BMNR` | 63.1 | 60.6 | -216.3% | 13.4 | 137.9% | 197.6% | -1.3% | **25** | **10** |
| Strategy Inc | `MSTR` | 51.0 | 78.3 | -1100.1% | 3.4 | 455.0% | 3.1% | -12.8% | **25** | **25** |
| Applied Optoelectronics, Inc. | `AAOI` | 4.3 | 4.2 | -6.8% | 10.1 | 398.5% | 137.8% | -40.9% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 102.4 | 90.6 | 6252.0% | 39.1 | -79.8% | 22.8% | — | **0** | **25** |
| Circle Internet Group, Inc. | `CRCL` | 3.9 | 3.2 | 11.3% | 37.0 | -1.6% | 21.8% | 2.2% | **5** | **23** |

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
