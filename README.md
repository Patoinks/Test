# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-30 17:44 UTC  
**Availability scope:** user-confirmed OKX EEA Stock Futures / X-Perp  
**OKX stock/ETF markets in configured universe:** 72  
**Public companies analysed:** 55  
**SHORT CORE:** 4  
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
| 1 | Marvell Technology, Inc. | MRVL | -0.8% | -3.8% | -2.3% | 90 | +2 | **92** | **CORE** | yes |
| 2 | Taiwan Semiconductor Manufactur | TSM | -0.3% | -2.3% | -1.3% | 88 | +1 | **89** | **CORE** | yes |
| 3 | AXT Inc | AXT | -3.2% | -13.2% | -8.2% | 82 | +7 | **89** | **CORE** | yes |
| 4 | QUALCOMM Incorporated | QCOM | -1.4% | -2.1% | -1.8% | 85 | +1 | **86** | **CORE** | yes |
| 5 | Credo Technology Group Holding  | CRDO | -1.2% | -8.8% | -5.0% | 82 | +4 | **86** | **CORE** | yes |
| 6 | Advanced Micro Devices, Inc. | AMD | -0.2% | -2.4% | -1.3% | 84 | +1 | **85** | **CORE** | yes |
| 7 | Robinhood Markets, Inc. | HOOD | -2.1% | -6.9% | -4.5% | 80 | +4 | **84** | **CORE** | yes |
| 8 | Sandisk Corporation | SNDK | -0.5% | -1.4% | -1.0% | 82 | +1 | **83** | **CORE** | yes |
| 9 | Broadcom Inc. | AVGO | -0.7% | -1.1% | -0.9% | 82 | +1 | **83** | **CORE** | yes |
| 10 | Corning Incorporated | GLW | -1.3% | -4.2% | -2.7% | 80 | +2 | **82** | **CORE** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Moderna, Inc. | MRNA | 3.0% | 2.6% | 2.8% | 97 | +2 | **99** | **CORE** | yes |
| 2 | Rocket Lab Corporation | RKLB | -2.3% | -8.6% | -5.4% | 100 | -4 | **96** | **CORE** | yes |
| 3 | USA Rare Earth, Inc. | USAR | -8.5% | 13.8% | 2.7% | 86 | +2 | **88** | **CORE** | yes |
| 4 | IonQ, Inc. | IONQ | 5.2% | 8.0% | 6.6% | 82 | +5 | **87** | **CORE** | yes |
| 5 | Okta, Inc. | OKTA | 7.6% | 12.9% | 10.2% | 67 | +8 | **75** | **CORE** | yes |
| 6 | Cerebras Systems Inc. | CBRS | -4.0% | -12.4% | -8.2% | 79 | -7 | **72** | **WATCH** | yes |
| 7 | AST SpaceMobile, Inc. | ASTS | -7.4% | -14.2% | -10.8% | 80 | -9 | **71** | **WATCH** | yes |
| 8 | IREN LIMITED | IREN | -5.8% | 5.1% | -0.3% | 55 | +0 | **55** | **WATCH** | no |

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
| 2 | Moderna, Inc. | `MRNA` | 97 | 0 | **97** | **CORE** |
| 3 | USA Rare Earth, Inc. | `USAR` | 86 | 0 | **86** | **CORE** |
| 4 | IonQ, Inc. | `IONQ` | 82 | 0 | **82** | **WATCH** |
| 5 | AST SpaceMobile, Inc. | `ASTS` | 80 | 0 | **80** | **WATCH** |
| 6 | Cerebras Systems Inc. | `CBRS` | 79 | 0 | **79** | **WATCH** |
| 7 | Okta, Inc. | `OKTA` | 88 | 18 | **67** | **WATCH** |

## P/E Compression + Growth — LONG

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | LONG score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Marvell Technology, Inc. | `MRVL` | 98.9 | 18.3 | -81.5% | 99.5% | 80.1% | accelerating | **100** | **CORE** |
| 2 | AXT Inc | `AXT` | 64.8 | 12.5 | -80.8% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 3 | Credo Technology Group Holding  | `CRDO` | 27.8 | 9.0 | -67.8% | 56.5% | 57.8% | decelerating | **100** | **CORE** |
| 4 | Advanced Micro Devices, Inc. | `AMD` | 101.7 | 27.0 | -73.5% | 118.1% | 83.7% | accelerating | **100** | **CORE** |
| 5 | Broadcom Inc. | `AVGO` | 42.5 | 12.8 | -69.8% | 56.0% | 56.5% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 50.7 | 15.5 | -69.4% | 52.4% | 39.5% | decelerating | **100** | **CORE** |
| 7 | Oracle Corporation | `ORCL` | 19.4 | 10.5 | -46.1% | 32.5% | 45.0% | accelerating | **95** | **CORE** |
| 8 | Arm Holdings plc | `ARM` | 201.9 | 56.8 | -71.9% | 36.7% | 37.3% | accelerating | **95** | **CORE** |
| 9 | Bloom Energy Corporation | `BE` | 128.3 | 38.6 | -69.9% | 64.8% | 60.4% | decelerating | **92** | **CORE** |
| 10 | NVIDIA Corporation | `NVDA` | 14.7 | 8.2 | -44.1% | 72.4% | 71.7% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.3 | 37.8 | 1051.2% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Alphabet Inc. | `GOOGL` | 14.7 | 18.2 | 23.7% | -23.6% | 28.1% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 40.0 | 33.4 | -27.6% | 732.7 | 36.4% | -0.6% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **97** | **CORE** | 41.4 | 39.8 | -80.8% | -63.6 | 12.2% | -0.6% |
| 3 | Okta, Inc. | `OKTA-USDT-SWAP` | **88** | **CORE** | 14.4 | 12.7 | 10.0% | 59.5 | 11.1% | 2.3% |
| 4 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 153.8 | 142.2 | -984.3% | -31.5 | 653.3% | -10.3% |
| 5 | IonQ, Inc. | `IONQ-USDT-SWAP` | **82** | **WATCH** | 41.0 | 34.1 | -306.3% | -23.4 | 71.5% | -0.8% |
| 6 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 68.7 | 68.0 | -393.3% | -16.1 | 242.1% | -19.3% |
| 7 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **79** | **WATCH** | 36.7 | 30.4 | -99.3% | 60.9 | 213.4% | — |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 4.0 | 4.2 | 20.8% | 13.2 | 15.4% | 5.3% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.4 | 2.3 | 58.0% | 14.6 | 38.1% | 58.8% |
| 3 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **85** | **WATCH** | 13.5 | 13.4 | 18.0% | 18.3 | 80.1% | 1.1% |
| 4 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.4 | 3.2 | 72.7% | 2.4 | 22.6% | 11.5% |
| 5 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 9.9 | 10.1 | 47.1% | 19.0 | 20.8% | 0.1% |
| 6 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 5.1 | 5.6 | 16.8% | 23.0 | 21.2% | 1.0% |
| 7 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **77** | **WATCH** | 12.5 | 12.3 | 45.7% | 22.3 | 28.6% | — |
| 8 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 17.3 | 17.1 | 17.8% | 27.0 | 83.7% | 0.9% |
| 9 | Micron Technology, Inc. | `MU-USDT-SWAP` | **77** | **CORE** | 4.3 | 4.0 | 79.7% | 3.4 | 14.1% | 6.0% |
| 10 | Applied Materials, Inc. | `AMAT-USDT-SWAP` | **75** | **WATCH** | 6.6 | 6.8 | 32.9% | 11.7 | 20.7% | 1.0% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 7.75 | 22.50 | **190.5%** | 4 | USD |
| 2 | USA Rare Earth, Inc. | `USAR` | 6.62 | 17.90 | **170.2%** | 6 | USD |
| 3 | AXT Inc | `AXT` | 31.75 | 82.77 | **160.7%** | 7 | USD |
| 4 | Sandisk Corporation | `SNDK` | 86.07 | 220.45 | **156.1%** | 24 | USD |
| 5 | Nebius Group N.V. | `NBIS` | 89.03 | 218.27 | **145.2%** | 22 | USD |
| 6 | SK hynix | `SKHYNIX` | 1124000.00 | 2691639.50 | **139.5%** | 39 | KRW |
| 7 | SamsungElec | `SAMSUNG` | 176100.00 | 418777.78 | **137.8%** | 36 | KRW |
| 8 | Credo Technology Group Holding  | `CRDO` | 88.48 | 197.01 | **122.7%** | 21 | USD |
| 9 | AST SpaceMobile, Inc. | `ASTS` | 24.50 | 53.32 | **117.6%** | 13 | USD |
| 10 | Circle Internet Group, Inc. | `CRCL` | 43.50 | 86.80 | **99.5%** | 26 | USD |
| 11 | CoreWeave, Inc. | `CRWV` | 54.03 | 105.68 | **95.6%** | 41 | USD |
| 12 | Applied Materials, Inc. | `AMAT` | 290.46 | 539.69 | **85.8%** | 35 | USD |
| 13 | Micron Technology, Inc. | `MU` | 700.24 | 1287.37 | **83.8%** | 46 | USD |
| 14 | Oracle Corporation | `ORCL` | 113.68 | 204.25 | **79.7%** | 41 | USD |
| 15 | Coinbase Global, Inc. | `COIN` | 93.62 | 167.02 | **78.4%** | 35 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 258.61 | 169.89 | **-34.3%** | 19 | USD |
| 2 | Okta, Inc. | `OKTA` | 260.81 | 227.57 | **-12.7%** | 42 | USD |
| 3 | Applovin Corporation | `APP` | 499.75 | 491.28 | **-1.7%** | 34 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 4.0 | 4.2 | 20.8% | 13.2 | 26.3% | 15.4% | 5.3% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 40.0 | 33.4 | -27.6% | 732.7 | 77.3% | 36.4% | -0.6% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 41.4 | 39.8 | -80.8% | -63.6 | 39.9% | 12.2% | -0.6% | **0** | **97 CORE** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.4 | 2.3 | 58.0% | 14.6 | 33.8% | 38.1% | 58.8% | **90 CORE** | **10** |
| Okta, Inc. | `OKTA` | 14.4 | 12.7 | 10.0% | 59.5 | 11.8% | 11.1% | 2.3% | **0** | **88 CORE** |
| USA Rare Earth, Inc. | `USAR` | 153.8 | 142.2 | -984.3% | -31.5 | 42.8% | 653.3% | -10.3% | **0** | **86 CORE** |
| Marvell Technology, Inc. | `MRVL` | 13.5 | 13.4 | 18.0% | 18.3 | 99.5% | 80.1% | 1.1% | **85 WATCH** | **13** |
| Sandisk Corporation | `SNDK` | 3.4 | 3.2 | 72.7% | 2.4 | 24.9% | 22.6% | 11.5% | **82 CORE** | **10** |
| IonQ, Inc. | `IONQ` | 41.0 | 34.1 | -306.3% | -23.4 | -40.1% | 71.5% | -0.8% | **0** | **82 WATCH** |
| AST SpaceMobile, Inc. | `ASTS` | 68.7 | 68.0 | -393.3% | -16.1 | 21.6% | 242.1% | -19.3% | **0** | **80 WATCH** |
| Cerebras Systems Inc. | `CBRS` | 36.7 | 30.4 | -99.3% | 60.9 | 589.0% | 213.4% | — | **0** | **79 WATCH** |
| Advanced Micro Devices, Inc. | `AMD` | 17.3 | 17.1 | 17.8% | 27.0 | 118.1% | 83.7% | 0.9% | **77 WATCH** | **13** |
| Robinhood Markets, Inc. | `HOOD` | 12.5 | 12.3 | 45.7% | 22.3 | 39.6% | 28.6% | — | **77 WATCH** | **0** |
| Corning Incorporated | `GLW` | 5.1 | 5.6 | 16.8% | 23.0 | 34.7% | 21.2% | 1.0% | **77 WATCH** | **13** |
| Micron Technology, Inc. | `MU` | 4.3 | 4.0 | 79.7% | 3.4 | 15.2% | 14.1% | 6.0% | **77 CORE** | **30** |
| Microsoft Corporation | `MSFT` | 9.9 | 10.1 | 47.1% | 19.0 | 20.9% | 20.8% | 0.1% | **77 WATCH** | **3** |
| AXT Inc | `AXT` | 12.2 | 10.3 | 19.6% | 12.5 | 116.3% | 111.5% | 0.9% | **75 WATCH** | **28** |
| Credo Technology Group Holding  | `CRDO` | 9.0 | 8.6 | 30.6% | 9.0 | 56.5% | 57.8% | 2.0% | **75 WATCH** | **18** |
| Broadcom Inc. | `AVGO` | 17.8 | 18.1 | 51.7% | 12.8 | 56.0% | 56.5% | 1.8% | **75 WATCH** | **28** |
| NVIDIA Corporation | `NVDA` | 9.1 | 9.2 | 66.1% | 8.2 | 72.4% | 71.7% | 2.4% | **75 WATCH** | **18** |
| Applied Materials, Inc. | `AMAT` | 6.6 | 6.8 | 32.9% | 11.7 | 27.9% | 20.7% | 1.0% | **75 WATCH** | **18** |
| Western Digital Corporation | `WDC` | 9.1 | 9.0 | 40.9% | 8.8 | 60.8% | 39.0% | 2.1% | **75 WATCH** | **18** |
| Oracle Corporation | `ORCL` | 4.6 | 6.7 | 35.3% | 10.5 | 32.5% | 45.0% | -15.1% | **70 WATCH** | **10** |
| XIAOMI-W | `XIAOMI` | 1.4 | 1.3 | 3.3% | 17.0 | 38.7% | 15.7% | -5.8% | **70 WATCH** | **10** |
| Applovin Corporation | `APP` | 21.8 | 21.6 | 77.8% | 23.1 | 27.8% | 26.5% | 2.2% | **67 WATCH** | **18** |
| Tesla, Inc. | `TSLA` | 14.7 | 14.4 | 3.4% | 177.4 | 25.1% | 14.5% | 0.3% | **30** | **63** |
| Coherent Corp. | `COHR` | 6.1 | 6.6 | 14.1% | 15.5 | 52.4% | 39.5% | -3.5% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 10.3 | 10.5 | 33.0% | 32.1 | 12.4% | 8.1% | 2.1% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 7.9 | 8.5 | 32.2% | 26.6 | 5.3% | -3.4% | 1.1% | **0** | **58** |
| Meta Platforms, Inc. | `META` | 7.5 | 7.8 | 37.8% | 19.8 | 16.2% | 22.0% | 0.9% | **57 WATCH** | **38** |
| IREN LIMITED | `IREN` | 8.1 | 18.3 | -72.9% | 49.3 | 113.0% | 211.3% | — | **0** | **55** |
| Netflix, Inc. | `NFLX` | 5.2 | 5.4 | 31.3% | 16.7 | 4.8% | 10.6% | 9.9% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.5 | 0.5 | -14.8% | -259.6 | 96.4% | 23.2% | -41.4% | **0** | **50** |
| Palantir Technologies Inc. | `PLTR` | 69.9 | 67.5 | 45.6% | 82.5 | 50.4% | 55.1% | 0.5% | **33** | **48** |
| Bloom Energy Corporation | `BE` | 16.0 | 16.2 | 14.3% | 38.6 | 64.8% | 60.4% | -0.0% | **45** | **35** |
| Dell Technologies Inc. | `DELL` | 1.2 | 1.4 | 11.3% | 10.3 | 8.0% | 21.8% | 2.3% | **45** | **38** |
| Adobe Inc. | `ADBE` | 3.0 | 3.0 | 35.4% | 6.6 | 9.9% | 5.0% | — | **45** | **30** |
| SamsungElec | `SAMSUNG` | 1.9 | 1.6 | 46.1% | 2.3 | 59.2% | 38.2% | 10.3% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.8 | 7.0% | 11.7% | -47.5% | **35** | **45** |
| Arm Holdings plc | `ARM` | 34.4 | 34.6 | 17.0% | 56.8 | 36.7% | 37.3% | 0.6% | **43** | **33** |
| Lumentum Holdings Inc. | `LITE` | 15.0 | 15.0 | 23.4% | 15.5 | 60.2% | 58.6% | 0.3% | **10** | **43** |
| Nebius Group N.V. | `NBIS` | 11.9 | 16.1 | -18.7% | -30.5 | -6713.0% | 288.1% | -78.2% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 3.1 | 9.4 | -0.5% | -33.3 | 29.7% | 107.3% | -64.6% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 3.0 | 6.5 | -6.3% | 14.9 | 153.2% | 6.0% | -4.1% | **0** | **40** |
| Coinbase Global, Inc. | `COIN` | 4.6 | 4.3 | 0.1% | 41.8 | 951.9% | 21.0% | 14.9% | **35** | **25** |
| SK hynix | `SKHYNIX` | 2.9 | 2.6 | 74.5% | 2.1 | 47.5% | 57.7% | — | **30** | **5** |
| SK hynix | `SKHY` | 2.9 | 2.6 | 74.5% | 2.1 | 47.5% | 57.7% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.4 | 7.2 | 33.3% | 18.2 | -23.6% | 28.1% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.7 | 4.0 | 13.1% | 24.9 | -16.4% | 15.9% | -1.2% | **0** | **30** |
| Intel Corporation | `INTC` | 5.0 | 5.3 | 10.3% | 31.6 | 20.8% | 12.0% | 0.3% | **5** | **28** |
| Strategy Inc | `MSTR` | 55.6 | 81.5 | -1100.1% | 3.6 | 209.9% | 3.1% | -11.8% | **25** | **25** |
| BitMine Immersion Technologies, | `BMNR` | 63.5 | 61.8 | -216.3% | 13.5 | 137.9% | 197.6% | -1.3% | **25** | **10** |
| Applied Optoelectronics, Inc. | `AAOI` | 3.6 | 3.4 | -6.8% | 8.5 | 398.5% | 137.8% | -48.5% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 98.8 | 83.6 | 6252.0% | 37.8 | -79.8% | 22.8% | — | **0** | **25** |
| Circle Internet Group, Inc. | `CRCL` | 3.7 | 3.3 | 11.3% | 30.7 | -3.9% | 21.0% | 2.3% | **5** | **23** |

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
