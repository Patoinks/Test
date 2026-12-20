# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-20 06:32 UTC  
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
| 1 | Taiwan Semiconductor Manufactur | TSM | 0.0% | 7.3% | 3.6% | 88 | -3 | **85** | **CORE** | yes |
| 2 | QUALCOMM Incorporated | QCOM | -0.0% | 8.5% | 4.2% | 85 | -3 | **82** | **CORE** | yes |
| 3 | Sandisk Corporation | SNDK | 0.0% | 7.9% | 3.9% | 82 | -3 | **79** | **CORE** | yes |
| 4 | Marvell Technology, Inc. | MRVL | 0.0% | 17.7% | 8.8% | 84 | -7 | **77** | **CORE** | yes |
| 5 | Broadcom Inc. | AVGO | 0.0% | 11.5% | 5.7% | 82 | -5 | **77** | **CORE** | yes |
| 6 | Credo Technology Group Holding  | CRDO | -0.0% | 15.9% | 7.9% | 82 | -6 | **76** | **CORE** | yes |
| 7 | NVIDIA Corporation | NVDA | -0.0% | 10.7% | 5.4% | 80 | -4 | **76** | **CORE** | yes |
| 8 | Corning Incorporated | GLW | -0.0% | 9.6% | 4.8% | 80 | -4 | **76** | **CORE** | yes |
| 9 | Robinhood Markets, Inc. | HOOD | 0.0% | 9.0% | 4.5% | 80 | -4 | **76** | **CORE** | yes |
| 10 | Advanced Micro Devices, Inc. | AMD | -0.0% | 22.0% | 11.0% | 84 | -9 | **75** | **CORE** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Rocket Lab Corporation | RKLB | -0.0% | 7.3% | 3.7% | 100 | +3 | **100** | **CORE** | yes |
| 2 | Cerebras Systems Inc. | CBRS | -0.0% | 35.3% | 17.7% | 82 | +14 | **96** | **CORE** | yes |
| 3 | Moderna, Inc. | MRNA | 0.0% | 2.4% | 1.2% | 94 | +1 | **95** | **CORE** | yes |
| 4 | IonQ, Inc. | IONQ | -0.0% | 26.6% | 13.3% | 82 | +11 | **93** | **CORE** | yes |
| 5 | AST SpaceMobile, Inc. | ASTS | -0.0% | 17.6% | 8.8% | 80 | +7 | **87** | **CORE** | yes |
| 6 | USA Rare Earth, Inc. | USAR | -0.0% | -20.2% | -10.1% | 86 | -8 | **78** | **CORE** | yes |
| 7 | Okta, Inc. | OKTA | -0.0% | 14.5% | 7.3% | 61 | +6 | **67** | **WATCH** | yes |
| 8 | IREN LIMITED | IREN | -0.0% | 17.6% | 8.8% | 55 | +7 | **62** | **WATCH** | yes |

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
| 5 | IonQ, Inc. | `IONQ` | 82 | 0 | **82** | **WATCH** |
| 6 | AST SpaceMobile, Inc. | `ASTS` | 80 | 0 | **80** | **WATCH** |
| 7 | Okta, Inc. | `OKTA` | 80 | 18 | **61** | **WATCH** |

## P/E Compression + Growth — LONG

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | LONG score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Broadcom Inc. | `AVGO` | 41.8 | 12.7 | -69.5% | 55.4% | 56.5% | decelerating | **100** | **CORE** |
| 2 | Marvell Technology, Inc. | `MRVL` | 109.5 | 20.2 | -81.5% | 99.5% | 80.1% | accelerating | **100** | **CORE** |
| 3 | Credo Technology Group Holding  | `CRDO` | 33.7 | 10.4 | -69.2% | 56.5% | 57.8% | decelerating | **100** | **CORE** |
| 4 | Advanced Micro Devices, Inc. | `AMD` | 109.6 | 29.1 | -73.4% | 118.2% | 83.6% | accelerating | **100** | **CORE** |
| 5 | AXT Inc | `AXT` | 79.3 | 16.2 | -79.6% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 59.5 | 18.6 | -68.8% | 52.4% | 39.5% | decelerating | **100** | **CORE** |
| 7 | Oracle Corporation | `ORCL` | 20.5 | 11.1 | -45.8% | 32.3% | 44.8% | accelerating | **95** | **CORE** |
| 8 | Arm Holdings plc | `ARM` | 224.4 | 63.1 | -71.9% | 36.7% | 37.3% | accelerating | **95** | **CORE** |
| 9 | Bloom Energy Corporation | `BE` | 129.0 | 39.8 | -69.2% | 64.8% | 59.8% | decelerating | **92** | **CORE** |
| 10 | NVIDIA Corporation | `NVDA` | 14.8 | 8.5 | -42.6% | 72.3% | 71.5% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.4 | 39.8 | 1070.7% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Circle Internet Group, Inc. | `CRCL` | 27.5 | 37.0 | 34.6% | -1.6% | 21.8% | accelerating | **60** | **WATCH** |
| 3 | Alphabet Inc. | `GOOGL` | 14.8 | 18.3 | 24.3% | -23.8% | 27.7% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 45.7 | 37.9 | -27.6% | 837.2 | 36.5% | -0.5% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **94** | **WATCH** | 38.6 | 38.2 | -80.8% | -57.5 | 11.0% | -0.6% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 118.2 | 92.2 | -984.3% | -8.2 | 739.8% | -13.4% |
| 4 | IonQ, Inc. | `IONQ-USDT-SWAP` | **82** | **WATCH** | 44.7 | 39.4 | -306.3% | -25.5 | 71.5% | -0.7% |
| 5 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **82** | **WATCH** | 45.8 | 38.0 | -99.3% | 76.3 | 213.4% | — |
| 6 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 12.4 | 11.7 | 10.0% | 50.3 | 11.1% | 2.6% |
| 7 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 78.9 | 71.5 | -393.3% | -18.5 | 242.1% | -16.8% |
| 8 | Tesla, Inc. | `TSLA-USDT-SWAP` | **63** | **WATCH** | 15.0 | 14.7 | 3.4% | 182.6 | 14.3% | 0.3% |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 4.2 | 4.4 | 20.8% | 13.9 | 15.4% | 5.0% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.4 | 2.4 | 58.0% | 15.2 | 38.1% | 56.6% |
| 3 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.6 | 3.5 | 72.7% | 2.6 | 22.6% | 10.7% |
| 4 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 9.7 | 9.9 | 47.1% | 18.7 | 20.8% | 0.1% |
| 5 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 5.4 | 5.8 | 16.8% | 24.5 | 21.2% | 0.9% |
| 6 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **77** | **WATCH** | 13.0 | 12.5 | 45.7% | 22.6 | 28.5% | — |
| 7 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 18.7 | 18.4 | 17.8% | 29.1 | 83.6% | 0.9% |
| 8 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **77** | **WATCH** | 15.0 | 14.7 | 18.0% | 20.2 | 80.1% | 1.0% |
| 9 | Applied Materials, Inc. | `AMAT-USDT-SWAP` | **75** | **WATCH** | 7.5 | 7.4 | 32.9% | 13.2 | 20.7% | 0.9% |
| 10 | Broadcom Inc. | `AVGO-USDT-SWAP` | **75** | **WATCH** | 17.6 | 17.8 | 51.7% | 12.7 | 56.5% | 1.8% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 8.16 | 22.50 | **175.7%** | 4 | USD |
| 2 | Applied Optoelectronics, Inc. | `AAOI` | 35.40 | 97.00 | **174.0%** | 6 | USD |
| 3 | Sandisk Corporation | `SNDK` | 92.32 | 220.45 | **138.8%** | 24 | USD |
| 4 | SamsungElec | `SAMSUNG` | 178100.00 | 422388.88 | **137.2%** | 36 | KRW |
| 5 | SK hynix | `SKHYNIX` | 1225000.00 | 2719844.80 | **122.0%** | 39 | KRW |
| 6 | Nebius Group N.V. | `NBIS` | 106.17 | 220.86 | **108.0%** | 22 | USD |
| 7 | AXT Inc | `AXT` | 41.22 | 82.77 | **100.8%** | 7 | USD |
| 8 | Circle Internet Group, Inc. | `CRCL` | 45.58 | 88.34 | **93.8%** | 26 | USD |
| 9 | Credo Technology Group Holding  | `CRDO` | 102.41 | 197.01 | **92.4%** | 21 | USD |
| 10 | CoreWeave, Inc. | `CRWV` | 55.51 | 106.10 | **91.1%** | 41 | USD |
| 11 | AST SpaceMobile, Inc. | `ASTS` | 28.12 | 53.32 | **89.6%** | 13 | USD |
| 12 | Coinbase Global, Inc. | `COIN` | 93.67 | 173.36 | **85.1%** | 35 | USD |
| 13 | Oracle Corporation | `ORCL` | 120.46 | 204.36 | **69.6%** | 40 | USD |
| 14 | Super Micro Computer, Inc. | `SMCI` | 26.06 | 43.60 | **67.3%** | 15 | USD |
| 15 | Taiwan Semiconductor Manufactur | `TSM` | 355.06 | 592.09 | **66.8%** | 20 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 240.76 | 168.84 | **-29.9%** | 19 | USD |
| 2 | Fluence Energy, Inc. | `FLNC` | 6.55 | 6.46 | **-1.4%** | 20 | USD |
| 3 | Applovin Corporation | `APP` | 491.71 | 488.92 | **-0.6%** | 34 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 4.2 | 4.4 | 20.8% | 13.9 | 26.2% | 15.4% | 5.0% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 45.7 | 37.9 | -27.6% | 837.2 | 77.7% | 36.5% | -0.5% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 38.6 | 38.2 | -80.8% | -57.5 | 39.3% | 11.0% | -0.6% | **0** | **94 WATCH** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.4 | 2.4 | 58.0% | 15.2 | 33.8% | 38.1% | 56.6% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 118.2 | 92.2 | -984.3% | -8.2 | 35.9% | 739.8% | -13.4% | **0** | **86 CORE** |
| Sandisk Corporation | `SNDK` | 3.6 | 3.5 | 72.7% | 2.6 | 24.9% | 22.6% | 10.7% | **82 CORE** | **10** |
| Cerebras Systems Inc. | `CBRS` | 45.8 | 38.0 | -99.3% | 76.3 | 589.0% | 213.4% | — | **0** | **82 WATCH** |
| IonQ, Inc. | `IONQ` | 44.7 | 39.4 | -306.3% | -25.5 | -40.1% | 71.5% | -0.7% | **0** | **82 WATCH** |
| Okta, Inc. | `OKTA` | 12.4 | 11.7 | 10.0% | 50.3 | 11.8% | 11.1% | 2.6% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 78.9 | 71.5 | -393.3% | -18.5 | 21.6% | 242.1% | -16.8% | **0** | **80 WATCH** |
| Marvell Technology, Inc. | `MRVL` | 15.0 | 14.7 | 18.0% | 20.2 | 99.5% | 80.1% | 1.0% | **77 WATCH** | **13** |
| Robinhood Markets, Inc. | `HOOD` | 13.0 | 12.5 | 45.7% | 22.6 | 39.5% | 28.5% | — | **77 WATCH** | **0** |
| Corning Incorporated | `GLW` | 5.4 | 5.8 | 16.8% | 24.5 | 34.7% | 21.2% | 0.9% | **77 WATCH** | **13** |
| Advanced Micro Devices, Inc. | `AMD` | 18.7 | 18.4 | 17.8% | 29.1 | 118.2% | 83.6% | 0.9% | **77 WATCH** | **13** |
| Microsoft Corporation | `MSFT` | 9.7 | 9.9 | 47.1% | 18.7 | 20.9% | 20.8% | 0.1% | **77 WATCH** | **3** |
| Broadcom Inc. | `AVGO` | 17.6 | 17.8 | 51.7% | 12.7 | 55.4% | 56.5% | 1.8% | **75 WATCH** | **28** |
| NVIDIA Corporation | `NVDA` | 9.4 | 9.3 | 66.1% | 8.5 | 72.3% | 71.5% | 2.3% | **75 WATCH** | **18** |
| Credo Technology Group Holding  | `CRDO` | 10.4 | 9.9 | 30.6% | 10.4 | 56.5% | 57.8% | 1.8% | **75 WATCH** | **18** |
| Applied Materials, Inc. | `AMAT` | 7.5 | 7.4 | 32.9% | 13.2 | 27.9% | 20.7% | 0.9% | **75 WATCH** | **18** |
| AXT Inc | `AXT` | 15.8 | 13.5 | 19.6% | 16.2 | 116.3% | 111.5% | 0.7% | **75 WATCH** | **28** |
| Western Digital Corporation | `WDC` | 9.4 | 9.4 | 40.9% | 9.2 | 60.8% | 39.0% | 2.0% | **75 WATCH** | **18** |
| XIAOMI-W | `XIAOMI` | 1.4 | 1.3 | 3.3% | 17.0 | 38.7% | 15.7% | -5.8% | **70 WATCH** | **10** |
| Oracle Corporation | `ORCL` | 4.9 | 6.9 | 35.3% | 11.1 | 32.3% | 44.8% | -14.2% | **70 WATCH** | **10** |
| Applovin Corporation | `APP` | 21.4 | 21.5 | 77.8% | 23.4 | 27.8% | 26.2% | 2.3% | **67 WATCH** | **18** |
| Micron Technology, Inc. | `MU` | 5.0 | 4.6 | 79.7% | 3.9 | 14.2% | 13.0% | 4.8% | **65 WATCH** | **30** |
| Tesla, Inc. | `TSLA` | 15.0 | 14.7 | 3.4% | 182.6 | 24.8% | 14.3% | 0.3% | **22** | **63 WATCH** |
| Coherent Corp. | `COHR` | 7.3 | 7.7 | 14.1% | 18.6 | 52.4% | 39.5% | -2.9% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 10.3 | 10.3 | 33.0% | 31.9 | 12.4% | 8.1% | 2.2% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 7.9 | 8.4 | 32.2% | 26.4 | 5.3% | -3.3% | 1.1% | **0** | **58** |
| IREN LIMITED | `IREN` | 8.7 | 18.3 | -72.9% | 52.5 | 113.0% | 211.3% | — | **0** | **55** |
| Netflix, Inc. | `NFLX` | 5.1 | 5.3 | 31.3% | 16.4 | 4.8% | 10.6% | 10.1% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.5 | 0.5 | -14.8% | -286.2 | 96.4% | 23.2% | -37.5% | **0** | **50** |
| Meta Platforms, Inc. | `META` | 7.5 | 7.7 | 37.8% | 20.0 | 16.3% | 22.0% | 0.9% | **49** | **38** |
| Palantir Technologies Inc. | `PLTR` | 67.5 | 66.1 | 45.6% | 80.3 | 50.3% | 55.0% | 0.5% | **33** | **48** |
| Dell Technologies Inc. | `DELL` | 1.2 | 1.4 | 11.3% | 10.1 | 8.0% | 21.8% | 2.3% | **45** | **38** |
| Bloom Energy Corporation | `BE` | 16.4 | 16.5 | 14.3% | 39.8 | 64.8% | 59.8% | -0.0% | **45** | **35** |
| Adobe Inc. | `ADBE` | 3.0 | 3.0 | 35.4% | 6.7 | 9.9% | 5.0% | — | **45** | **30** |
| SamsungElec | `SAMSUNG` | 2.0 | 1.6 | 46.1% | 2.4 | 58.8% | 38.4% | 10.2% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.8 | 6.5% | 11.3% | -47.7% | **35** | **45** |
| Arm Holdings plc | `ARM` | 38.2 | 37.7 | 17.0% | 63.1 | 36.7% | 37.3% | 0.5% | **43** | **33** |
| Lumentum Holdings Inc. | `LITE` | 16.7 | 16.6 | 23.4% | 17.2 | 60.2% | 58.6% | 0.2% | **10** | **43** |
| Coinbase Global, Inc. | `COIN` | 4.6 | 4.2 | 0.1% | 37.6 | 938.3% | 23.5% | 14.8% | **40** | **5** |
| Nebius Group N.V. | `NBIS` | 14.2 | 18.2 | -18.7% | -36.5 | -3930.8% | 286.2% | -65.6% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 3.2 | 9.4 | -0.5% | -34.6 | 30.1% | 107.7% | -62.9% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 2.9 | 6.4 | -6.3% | 14.3 | 174.5% | 5.9% | -4.3% | **0** | **40** |
| SK hynix | `SKHYNIX` | 3.2 | 2.9 | 74.5% | 2.3 | 47.7% | 57.8% | — | **30** | **5** |
| SK hynix | `SKHY` | 3.2 | 2.9 | 74.5% | 2.3 | 47.7% | 57.8% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.4 | 7.2 | 33.3% | 18.3 | -23.8% | 27.7% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.6 | 3.8 | 13.1% | 24.2 | -16.4% | 15.9% | -1.2% | **0** | **30** |
| Intel Corporation | `INTC` | 5.2 | 5.4 | 10.3% | 32.8 | 20.8% | 12.0% | 0.3% | **5** | **28** |
| Strategy Inc | `MSTR` | 52.0 | 78.6 | -1100.1% | 3.4 | 209.9% | 3.1% | -12.6% | **25** | **25** |
| BitMine Immersion Technologies, | `BMNR` | 63.6 | 61.4 | -216.3% | 13.5 | 137.9% | 197.6% | -1.3% | **25** | **10** |
| Applied Optoelectronics, Inc. | `AAOI` | 4.3 | 4.0 | -6.8% | 10.1 | 398.5% | 137.8% | -40.7% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 104.1 | 92.4 | 6252.0% | 39.8 | -79.8% | 22.8% | — | **0** | **25** |
| Circle Internet Group, Inc. | `CRCL` | 3.9 | 3.3 | 11.3% | 37.0 | -1.6% | 21.8% | 2.2% | **5** | **23** |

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
