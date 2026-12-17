# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-17 23:40 UTC  
**Availability scope:** user-confirmed OKX EEA Stock Futures / X-Perp  
**OKX stock/ETF markets in configured universe:** 72  
**Public companies analysed:** 55  
**SHORT CORE:** 3  
**LONG CORE:** 4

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
| 1 | Taiwan Semiconductor Manufactur | TSM | 7.1% | 10.1% | 8.6% | 88 | -7 | **81** | **CORE** | yes |
| 2 | QUALCOMM Incorporated | QCOM | 6.9% | 10.6% | 8.7% | 85 | -7 | **78** | **CORE** | yes |
| 3 | Sandisk Corporation | SNDK | 4.9% | 13.0% | 9.0% | 82 | -7 | **75** | **CORE** | yes |
| 4 | Microsoft Corporation | MSFT | 4.0% | -0.5% | 1.7% | 76 | -1 | **75** | **CORE** | yes |
| 5 | Robinhood Markets, Inc. | HOOD | 12.1% | 4.7% | 8.4% | 80 | -7 | **73** | **WATCH** | yes |
| 6 | Corning Incorporated | GLW | 6.1% | 10.8% | 8.4% | 80 | -7 | **73** | **WATCH** | yes |
| 7 | Marvell Technology, Inc. | MRVL | 11.0% | 21.7% | 16.4% | 84 | -13 | **71** | **WATCH** | yes |
| 8 | Broadcom Inc. | AVGO | 7.9% | 20.6% | 14.2% | 82 | -11 | **71** | **WATCH** | yes |
| 9 | AXT Inc | AXT | 9.4% | 18.0% | 13.7% | 82 | -11 | **71** | **WATCH** | yes |
| 10 | NVIDIA Corporation | NVDA | 11.8% | 9.7% | 10.7% | 80 | -9 | **71** | **WATCH** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Rocket Lab Corporation | RKLB | 5.5% | 0.1% | 2.8% | 100 | +2 | **100** | **CORE** | yes |
| 2 | Cerebras Systems Inc. | CBRS | 10.9% | 40.5% | 25.7% | 82 | +20 | **100** | **CORE** | yes |
| 3 | Moderna, Inc. | MRNA | 9.6% | 1.4% | 5.5% | 94 | +4 | **98** | **CORE** | yes |
| 4 | IonQ, Inc. | IONQ | 10.3% | 10.1% | 10.2% | 82 | +8 | **90** | **CORE** | yes |
| 5 | AST SpaceMobile, Inc. | ASTS | 12.8% | 4.1% | 8.5% | 80 | +7 | **87** | **CORE** | yes |
| 6 | USA Rare Earth, Inc. | USAR | 11.0% | -24.0% | -6.5% | 86 | -5 | **81** | **CORE** | yes |
| 7 | Okta, Inc. | OKTA | 1.5% | 8.4% | 5.0% | 60 | +4 | **64** | **WATCH** | yes |
| 8 | IREN LIMITED | IREN | 7.3% | -4.0% | 1.7% | 55 | +1 | **56** | **WATCH** | yes |

## Combined model — LONG

Weighted score: **70% fundamental + 30% P/E trend**.

| Rank | Company | OKX | Fundamental LONG | P/E trend LONG | Combined | Signal |
|---:|---|---|---:|---:|---:|---|
| 1 | Taiwan Semiconductor Manufactur | `TSM` | 90 | 85 | **88** | **CORE** |
| 2 | QUALCOMM Incorporated | `QCOM` | 100 | 50 | **85** | **CORE** |
| 3 | Marvell Technology, Inc. | `MRVL` | 77 | 100 | **84** | **CORE** |
| 4 | Advanced Micro Devices, Inc. | `AMD` | 77 | 100 | **84** | **CORE** |
| 5 | Sandisk Corporation | `SNDK` | 82 | 82 | **82** | **CORE** |
| 6 | AXT Inc | `AXT` | 75 | 100 | **82** | **CORE** |
| 7 | Broadcom Inc. | `AVGO` | 75 | 100 | **82** | **CORE** |
| 8 | Credo Technology Group Holding  | `CRDO` | 75 | 100 | **82** | **CORE** |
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
| 7 | Okta, Inc. | `OKTA` | 80 | 13 | **60** | **WATCH** |

## P/E Compression + Growth — LONG

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | LONG score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | AXT Inc | `AXT` | 78.7 | 15.1 | -80.8% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 2 | Broadcom Inc. | `AVGO` | 41.6 | 12.7 | -69.5% | 55.3% | 56.5% | decelerating | **100** | **CORE** |
| 3 | Marvell Technology, Inc. | `MRVL` | 110.4 | 20.4 | -81.5% | 99.5% | 80.1% | accelerating | **100** | **CORE** |
| 4 | Advanced Micro Devices, Inc. | `AMD` | 108.4 | 28.8 | -73.4% | 118.2% | 83.6% | accelerating | **100** | **CORE** |
| 5 | Credo Technology Group Holding  | `CRDO` | 33.7 | 10.9 | -67.8% | 56.7% | 57.6% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 59.5 | 18.2 | -69.4% | 52.4% | 39.5% | decelerating | **100** | **CORE** |
| 7 | Oracle Corporation | `ORCL` | 20.5 | 11.1 | -46.0% | 32.3% | 44.8% | accelerating | **95** | **CORE** |
| 8 | Arm Holdings plc | `ARM` | 221.4 | 62.2 | -71.9% | 36.6% | 37.2% | accelerating | **95** | **CORE** |
| 9 | Bloom Energy Corporation | `BE` | 128.6 | 39.6 | -69.2% | 64.8% | 59.8% | decelerating | **92** | **CORE** |
| 10 | NVIDIA Corporation | `NVDA` | 14.8 | 8.3 | -44.0% | 72.3% | 71.5% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.4 | 39.1 | 1051.2% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Circle Internet Group, Inc. | `CRCL` | 27.0 | 36.4 | 34.6% | -1.6% | 21.8% | accelerating | **60** | **WATCH** |
| 3 | Alphabet Inc. | `GOOGL` | 14.6 | 18.2 | 24.3% | -23.8% | 27.8% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 43.3 | 33.5 | -27.6% | 792.8 | 36.5% | -0.6% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **94** | **WATCH** | 38.8 | 35.0 | -80.8% | -57.8 | 11.5% | -0.6% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 114.9 | 77.6 | -984.3% | -8.0 | 739.8% | -13.8% |
| 4 | IonQ, Inc. | `IONQ-USDT-SWAP` | **82** | **WATCH** | 40.2 | 31.8 | -306.3% | -22.9 | 71.5% | -0.8% |
| 5 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **82** | **WATCH** | 45.5 | 33.2 | -99.3% | 75.7 | 213.4% | — |
| 6 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 11.8 | 10.9 | 10.0% | 47.8 | 11.1% | 2.8% |
| 7 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 72.8 | 60.7 | -393.3% | -17.1 | 241.4% | -18.2% |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 4.2 | 4.1 | 20.8% | 13.8 | 15.4% | 5.1% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.4 | 2.2 | 58.0% | 15.2 | 38.1% | 56.3% |
| 3 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.8 | 3.4 | 72.7% | 2.7 | 22.6% | 10.2% |
| 4 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 9.4 | 9.3 | 47.1% | 18.1 | 20.8% | 0.1% |
| 5 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 5.4 | 5.5 | 16.8% | 24.6 | 21.2% | 0.9% |
| 6 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **77** | **WATCH** | 12.8 | 11.0 | 45.7% | 22.2 | 28.8% | — |
| 7 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 18.5 | 16.3 | 17.8% | 28.8 | 83.6% | 0.9% |
| 8 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **77** | **WATCH** | 15.1 | 13.4 | 18.0% | 20.4 | 80.1% | 1.0% |
| 9 | Applied Materials, Inc. | `AMAT-USDT-SWAP` | **75** | **WATCH** | 7.5 | 6.9 | 32.9% | 13.1 | 20.7% | 0.9% |
| 10 | Broadcom Inc. | `AVGO-USDT-SWAP` | **75** | **WATCH** | 17.4 | 16.4 | 51.7% | 12.7 | 56.5% | 1.7% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 8.02 | 22.50 | **180.5%** | 4 | USD |
| 2 | Applied Optoelectronics, Inc. | `AAOI` | 37.24 | 97.00 | **160.5%** | 6 | USD |
| 3 | SamsungElec | `SAMSUNG` | 179000.00 | 422388.88 | **136.0%** | 36 | KRW |
| 4 | Sandisk Corporation | `SNDK` | 96.55 | 223.07 | **131.0%** | 24 | USD |
| 5 | SK hynix | `SKHYNIX` | 1224000.00 | 2719844.80 | **122.2%** | 39 | KRW |
| 6 | Nebius Group N.V. | `NBIS` | 102.34 | 220.86 | **115.8%** | 22 | USD |
| 7 | AXT Inc | `AXT` | 38.56 | 82.77 | **114.7%** | 7 | USD |
| 8 | AST SpaceMobile, Inc. | `ASTS` | 25.96 | 55.68 | **114.5%** | 12 | USD |
| 9 | CoreWeave, Inc. | `CRWV` | 51.61 | 106.10 | **105.6%** | 41 | USD |
| 10 | Circle Internet Group, Inc. | `CRCL` | 44.86 | 88.34 | **96.9%** | 26 | USD |
| 11 | Coinbase Global, Inc. | `COIN` | 92.87 | 175.28 | **88.7%** | 35 | USD |
| 12 | Credo Technology Group Holding  | `CRDO` | 107.14 | 197.01 | **83.9%** | 21 | USD |
| 13 | Super Micro Computer, Inc. | `SMCI` | 25.44 | 43.60 | **71.4%** | 15 | USD |
| 14 | Oracle Corporation | `ORCL` | 120.01 | 204.36 | **70.3%** | 40 | USD |
| 15 | NVIDIA Corporation | `NVDA` | 137.77 | 232.07 | **68.4%** | 58 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 242.05 | 158.33 | **-34.6%** | 18 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 4.2 | 4.1 | 20.8% | 13.8 | 26.2% | 15.4% | 5.1% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 43.3 | 33.5 | -27.6% | 792.8 | 77.8% | 36.5% | -0.6% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 38.8 | 35.0 | -80.8% | -57.8 | 39.8% | 11.5% | -0.6% | **0** | **94 WATCH** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.4 | 2.2 | 58.0% | 15.2 | 33.8% | 38.1% | 56.3% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 114.9 | 77.6 | -984.3% | -8.0 | 33.8% | 739.8% | -13.8% | **0** | **86 CORE** |
| Sandisk Corporation | `SNDK` | 3.8 | 3.4 | 72.7% | 2.7 | 24.9% | 22.6% | 10.2% | **82 CORE** | **10** |
| Cerebras Systems Inc. | `CBRS` | 45.5 | 33.2 | -99.3% | 75.7 | 589.0% | 213.4% | — | **0** | **82 WATCH** |
| IonQ, Inc. | `IONQ` | 40.2 | 31.8 | -306.3% | -22.9 | -40.1% | 71.5% | -0.8% | **0** | **82 WATCH** |
| Okta, Inc. | `OKTA` | 11.8 | 10.9 | 10.0% | 47.8 | 11.8% | 11.1% | 2.8% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 72.8 | 60.7 | -393.3% | -17.1 | 24.2% | 241.4% | -18.2% | **0** | **80 WATCH** |
| Microsoft Corporation | `MSFT` | 9.4 | 9.3 | 47.1% | 18.1 | 20.8% | 20.8% | 0.1% | **77 WATCH** | **3** |
| Robinhood Markets, Inc. | `HOOD` | 12.8 | 11.0 | 45.7% | 22.2 | 39.4% | 28.8% | — | **77 WATCH** | **0** |
| Corning Incorporated | `GLW` | 5.4 | 5.5 | 16.8% | 24.6 | 34.7% | 21.2% | 0.9% | **77 WATCH** | **13** |
| Marvell Technology, Inc. | `MRVL` | 15.1 | 13.4 | 18.0% | 20.4 | 99.5% | 80.1% | 1.0% | **77 WATCH** | **13** |
| Advanced Micro Devices, Inc. | `AMD` | 18.5 | 16.3 | 17.8% | 28.8 | 118.2% | 83.6% | 0.9% | **77 WATCH** | **13** |
| NVIDIA Corporation | `NVDA` | 9.1 | 8.1 | 66.1% | 8.3 | 72.3% | 71.5% | 2.3% | **75 WATCH** | **18** |
| AXT Inc | `AXT` | 14.8 | 11.2 | 19.6% | 15.1 | 116.3% | 111.5% | 0.7% | **75 WATCH** | **28** |
| Broadcom Inc. | `AVGO` | 17.4 | 16.4 | 51.7% | 12.7 | 55.3% | 56.5% | 1.7% | **75 WATCH** | **28** |
| Applied Materials, Inc. | `AMAT` | 7.5 | 6.9 | 32.9% | 13.1 | 27.9% | 20.7% | 0.9% | **75 WATCH** | **18** |
| Credo Technology Group Holding  | `CRDO` | 10.9 | 8.9 | 30.6% | 10.9 | 56.7% | 57.6% | 1.7% | **75 WATCH** | **18** |
| Western Digital Corporation | `WDC` | 9.8 | 9.0 | 40.9% | 9.6 | 60.8% | 39.0% | 1.9% | **75 WATCH** | **18** |
| XIAOMI-W | `XIAOMI` | 1.4 | 1.3 | 3.3% | 16.9 | 38.7% | 15.7% | -5.8% | **70 WATCH** | **10** |
| Oracle Corporation | `ORCL` | 4.8 | 6.6 | 35.3% | 11.1 | 32.3% | 44.8% | -14.3% | **70 WATCH** | **10** |
| Micron Technology, Inc. | `MU` | 7.3 | 6.5 | 74.6% | 4.2 | 16.4% | 14.4% | 3.0% | **70 CORE** | **30** |
| Applovin Corporation | `APP` | 19.6 | 19.6 | 77.8% | 21.4 | 27.8% | 26.1% | 2.5% | **67 WATCH** | **18** |
| Tesla, Inc. | `TSLA` | 14.4 | 13.6 | 3.4% | 173.7 | 25.3% | 14.3% | 0.4% | **30** | **63** |
| Coherent Corp. | `COHR` | 7.2 | 6.8 | 14.1% | 18.2 | 52.4% | 39.5% | -3.0% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 10.0 | 10.0 | 33.0% | 31.1 | 12.4% | 8.1% | 2.2% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 7.8 | 8.4 | 32.2% | 26.3 | 5.4% | -3.3% | 1.1% | **0** | **58** |
| Meta Platforms, Inc. | `META` | 7.4 | 7.3 | 37.8% | 19.8 | 16.3% | 22.0% | 0.9% | **57 WATCH** | **38** |
| IREN LIMITED | `IREN` | 8.1 | 17.1 | -72.9% | 48.9 | 113.0% | 211.3% | — | **0** | **55** |
| Netflix, Inc. | `NFLX` | 5.0 | 5.1 | 31.3% | 16.1 | 4.8% | 10.6% | 10.3% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.5 | 0.5 | -14.8% | -272.1 | 96.4% | 24.9% | -39.5% | **0** | **50** |
| Palantir Technologies Inc. | `PLTR` | 64.4 | 59.1 | 45.6% | 76.5 | 50.3% | 54.5% | 0.6% | **33** | **48** |
| Dell Technologies Inc. | `DELL` | 1.2 | 1.3 | 11.3% | 10.1 | 8.0% | 21.8% | 2.4% | **45** | **38** |
| Bloom Energy Corporation | `BE` | 16.4 | 14.9 | 14.3% | 39.6 | 64.8% | 59.8% | -0.0% | **45** | **35** |
| Adobe Inc. | `ADBE` | 3.0 | 2.9 | 35.4% | 6.6 | 9.9% | 5.0% | — | **45** | **30** |
| SamsungElec | `SAMSUNG` | 2.0 | 1.6 | 46.1% | 2.4 | 58.8% | 38.4% | 10.1% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.7 | 6.5% | 11.3% | -48.8% | **35** | **45** |
| Arm Holdings plc | `ARM` | 37.7 | 32.9 | 17.0% | 62.2 | 36.6% | 37.2% | 0.6% | **43** | **33** |
| Lumentum Holdings Inc. | `LITE` | 16.9 | 15.1 | 23.4% | 17.4 | 60.2% | 58.6% | 0.2% | **10** | **43** |
| Coinbase Global, Inc. | `COIN` | 4.5 | 3.9 | 0.1% | 37.3 | 945.9% | 23.5% | 15.0% | **40** | **5** |
| Nebius Group N.V. | `NBIS` | 13.7 | 16.5 | -18.7% | -35.2 | -3930.8% | 286.2% | -68.0% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 2.9 | 8.9 | -0.5% | -32.2 | 30.1% | 107.7% | -67.6% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 2.9 | 6.4 | -6.3% | 14.2 | 174.5% | 5.9% | -4.3% | **0** | **40** |
| SK hynix | `SKHYNIX` | 3.2 | 2.9 | 74.5% | 2.3 | 47.7% | 57.8% | — | **30** | **5** |
| SK hynix | `SKHY` | 3.2 | 2.9 | 74.5% | 2.3 | 47.7% | 57.8% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.3 | 6.7 | 33.3% | 18.2 | -23.8% | 27.8% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.5 | 3.6 | 13.1% | 23.7 | -16.5% | 15.8% | -1.2% | **0** | **30** |
| Intel Corporation | `INTC` | 5.2 | 5.0 | 10.3% | 32.7 | 20.8% | 12.0% | 0.3% | **5** | **28** |
| BitMine Immersion Technologies, | `BMNR` | 62.8 | 51.3 | -216.3% | 13.3 | 137.9% | 197.6% | -1.3% | **25** | **10** |
| Strategy Inc | `MSTR` | 51.7 | 73.9 | -1100.1% | 3.4 | 457.6% | 3.1% | -12.7% | **25** | **25** |
| Applied Optoelectronics, Inc. | `AAOI` | 4.5 | 3.7 | -6.8% | 10.7 | 398.5% | 137.8% | -38.7% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 102.3 | 85.4 | 6252.0% | 39.1 | -79.8% | 22.8% | — | **0** | **25** |
| Circle Internet Group, Inc. | `CRCL` | 3.8 | 2.9 | 11.3% | 36.4 | -1.6% | 21.8% | 2.3% | **5** | **23** |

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
