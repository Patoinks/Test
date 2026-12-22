# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-22 18:00 UTC  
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
| 1 | Marvell Technology, Inc. | MRVL | -9.2% | 6.4% | -1.4% | 90 | +1 | **91** | **CORE** | yes |
| 2 | Taiwan Semiconductor Manufactur | TSM | -4.3% | 8.0% | 1.9% | 88 | -1 | **87** | **CORE** | yes |
| 3 | AXT Inc | AXT | -15.4% | 8.7% | -3.3% | 82 | +3 | **85** | **CORE** | yes |
| 4 | QUALCOMM Incorporated | QCOM | -3.4% | 9.2% | 2.9% | 85 | -2 | **83** | **CORE** | yes |
| 5 | Sandisk Corporation | SNDK | -7.1% | 3.7% | -1.7% | 82 | +1 | **83** | **CORE** | yes |
| 6 | Advanced Micro Devices, Inc. | AMD | -7.3% | 12.6% | 2.6% | 84 | -2 | **82** | **CORE** | yes |
| 7 | Credo Technology Group Holding  | CRDO | -8.3% | 9.7% | 0.7% | 82 | -1 | **81** | **CORE** | yes |
| 8 | Broadcom Inc. | AVGO | -3.4% | 10.3% | 3.4% | 82 | -3 | **79** | **CORE** | yes |
| 9 | Corning Incorporated | GLW | -4.4% | 6.7% | 1.1% | 80 | -1 | **79** | **CORE** | yes |
| 10 | Coherent Corp. | COHR | -14.4% | -3.1% | -8.7% | 72 | +7 | **79** | **CORE** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Moderna, Inc. | MRNA | 0.3% | 12.7% | 6.5% | 94 | +5 | **99** | **CORE** | yes |
| 2 | Rocket Lab Corporation | RKLB | -7.8% | -1.2% | -4.5% | 100 | -4 | **96** | **CORE** | yes |
| 3 | USA Rare Earth, Inc. | USAR | 5.3% | 16.7% | 11.0% | 86 | +9 | **95** | **CORE** | yes |
| 4 | AST SpaceMobile, Inc. | ASTS | -8.0% | 31.5% | 11.8% | 80 | +9 | **89** | **CORE** | yes |
| 5 | Cerebras Systems Inc. | CBRS | -10.4% | 16.3% | 3.0% | 82 | +2 | **84** | **CORE** | yes |
| 6 | IonQ, Inc. | IONQ | -9.3% | 10.4% | 0.5% | 79 | +0 | **79** | **CORE** | yes |
| 7 | Okta, Inc. | OKTA | -0.0% | 8.5% | 4.3% | 61 | +3 | **64** | **WATCH** | yes |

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
| 5 | AST SpaceMobile, Inc. | `ASTS` | 80 | 0 | **80** | **WATCH** |
| 6 | IonQ, Inc. | `IONQ` | 79 | 0 | **79** | **WATCH** |
| 7 | Okta, Inc. | `OKTA` | 80 | 18 | **61** | **WATCH** |

## P/E Compression + Growth — LONG

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | LONG score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Marvell Technology, Inc. | `MRVL` | 99.9 | 18.3 | -81.7% | 99.5% | 80.1% | accelerating | **100** | **CORE** |
| 2 | AXT Inc | `AXT` | 70.3 | 13.5 | -80.8% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 3 | Advanced Micro Devices, Inc. | `AMD` | 100.0 | 26.5 | -73.5% | 118.1% | 83.7% | accelerating | **100** | **CORE** |
| 4 | Credo Technology Group Holding  | `CRDO` | 29.1 | 9.4 | -67.8% | 56.5% | 57.8% | decelerating | **100** | **CORE** |
| 5 | Coherent Corp. | `COHR` | 50.4 | 15.4 | -69.4% | 52.4% | 39.5% | decelerating | **100** | **CORE** |
| 6 | Broadcom Inc. | `AVGO` | 41.5 | 12.5 | -69.8% | 56.0% | 56.5% | decelerating | **100** | **CORE** |
| 7 | Oracle Corporation | `ORCL` | 19.9 | 10.7 | -46.1% | 32.5% | 45.0% | accelerating | **95** | **CORE** |
| 8 | Arm Holdings plc | `ARM` | 214.7 | 60.4 | -71.9% | 36.7% | 37.3% | accelerating | **95** | **CORE** |
| 9 | Bloom Energy Corporation | `BE` | 121.3 | 37.4 | -69.2% | 64.8% | 59.8% | decelerating | **92** | **CORE** |
| 10 | NVIDIA Corporation | `NVDA` | 14.5 | 8.1 | -44.0% | 72.3% | 71.5% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.3 | 38.0 | 1051.2% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Alphabet Inc. | `GOOGL` | 14.9 | 18.7 | 25.5% | -23.6% | 27.9% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 43.0 | 38.7 | -27.6% | 787.4 | 36.4% | -0.6% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **94** | **WATCH** | 39.5 | 39.0 | -80.8% | -60.8 | 12.2% | -0.6% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 127.1 | 94.8 | -984.3% | -26.1 | 738.8% | -12.4% |
| 4 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **82** | **WATCH** | 40.8 | 37.6 | -99.3% | 67.6 | 213.4% | — |
| 5 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 12.4 | 11.7 | 10.0% | 51.2 | 11.1% | 2.6% |
| 6 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 84.8 | 81.4 | -393.3% | -19.9 | 242.1% | -15.6% |
| 7 | IonQ, Inc. | `IONQ-USDT-SWAP` | **79** | **WATCH** | 40.0 | 38.9 | -306.3% | -22.8 | 71.5% | -0.8% |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 4.0 | 4.3 | 20.8% | 13.1 | 15.4% | 5.3% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.4 | 2.4 | 58.0% | 14.6 | 38.1% | 58.7% |
| 3 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **85** | **WATCH** | 13.6 | 14.7 | 18.0% | 18.3 | 80.1% | 1.1% |
| 4 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.4 | 3.4 | 72.7% | 2.4 | 22.6% | 11.6% |
| 5 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 9.8 | 10.0 | 47.1% | 18.9 | 20.8% | 0.1% |
| 6 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 5.1 | 5.8 | 16.8% | 23.2 | 21.2% | 1.0% |
| 7 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **77** | **WATCH** | 13.1 | 12.9 | 45.7% | 22.8 | 28.5% | — |
| 8 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 17.0 | 18.1 | 17.8% | 26.5 | 83.7% | 0.9% |
| 9 | Applied Materials, Inc. | `AMAT-USDT-SWAP` | **75** | **WATCH** | 6.7 | 7.2 | 32.9% | 11.9 | 20.7% | 1.0% |
| 10 | Broadcom Inc. | `AVGO-USDT-SWAP` | **75** | **WATCH** | 17.3 | 18.2 | 51.7% | 12.5 | 56.5% | 1.8% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 7.79 | 22.50 | **188.8%** | 4 | USD |
| 2 | Sandisk Corporation | `SNDK` | 85.30 | 220.45 | **158.4%** | 24 | USD |
| 3 | AXT Inc | `AXT` | 34.45 | 82.77 | **140.3%** | 7 | USD |
| 4 | SamsungElec | `SAMSUNG` | 178900.00 | 422388.88 | **136.1%** | 36 | KRW |
| 5 | Nebius Group N.V. | `NBIS` | 92.49 | 218.27 | **136.0%** | 22 | USD |
| 6 | SK hynix | `SKHYNIX` | 1182000.00 | 2719844.80 | **130.1%** | 39 | KRW |
| 7 | Credo Technology Group Holding  | `CRDO` | 92.51 | 197.01 | **113.0%** | 21 | USD |
| 8 | CoreWeave, Inc. | `CRWV` | 51.27 | 105.68 | **106.1%** | 41 | USD |
| 9 | Circle Internet Group, Inc. | `CRCL` | 44.92 | 88.34 | **96.7%** | 26 | USD |
| 10 | Coinbase Global, Inc. | `COIN` | 93.08 | 172.36 | **85.2%** | 35 | USD |
| 11 | Applied Materials, Inc. | `AMAT` | 294.94 | 539.69 | **83.0%** | 35 | USD |
| 12 | AST SpaceMobile, Inc. | `ASTS` | 30.22 | 53.32 | **76.4%** | 13 | USD |
| 13 | Oracle Corporation | `ORCL` | 116.66 | 204.25 | **75.1%** | 41 | USD |
| 14 | Taiwan Semiconductor Manufactur | `TSM` | 342.74 | 592.09 | **72.8%** | 20 | USD |
| 15 | NVIDIA Corporation | `NVDA` | 134.71 | 231.21 | **71.6%** | 58 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 246.48 | 169.89 | **-31.1%** | 19 | USD |
| 2 | Applovin Corporation | `APP` | 494.09 | 490.69 | **-0.7%** | 34 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 4.0 | 4.3 | 20.8% | 13.1 | 26.3% | 15.4% | 5.3% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 43.0 | 38.7 | -27.6% | 787.4 | 77.3% | 36.4% | -0.6% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 39.5 | 39.0 | -80.8% | -60.8 | 39.9% | 12.2% | -0.6% | **0** | **94 WATCH** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.4 | 2.4 | 58.0% | 14.6 | 33.8% | 38.1% | 58.7% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 127.1 | 94.8 | -984.3% | -26.1 | 35.9% | 738.8% | -12.4% | **0** | **86 CORE** |
| Marvell Technology, Inc. | `MRVL` | 13.6 | 14.7 | 18.0% | 18.3 | 99.5% | 80.1% | 1.1% | **85 WATCH** | **13** |
| Sandisk Corporation | `SNDK` | 3.4 | 3.4 | 72.7% | 2.4 | 24.9% | 22.6% | 11.6% | **82 CORE** | **10** |
| Cerebras Systems Inc. | `CBRS` | 40.8 | 37.6 | -99.3% | 67.6 | 589.0% | 213.4% | — | **0** | **82 WATCH** |
| Okta, Inc. | `OKTA` | 12.4 | 11.7 | 10.0% | 51.2 | 11.8% | 11.1% | 2.6% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 84.8 | 81.4 | -393.3% | -19.9 | 21.6% | 242.1% | -15.6% | **0** | **80 WATCH** |
| IonQ, Inc. | `IONQ` | 40.0 | 38.9 | -306.3% | -22.8 | -40.1% | 71.5% | -0.8% | **0** | **79 WATCH** |
| Advanced Micro Devices, Inc. | `AMD` | 17.0 | 18.1 | 17.8% | 26.5 | 118.1% | 83.7% | 0.9% | **77 WATCH** | **13** |
| Corning Incorporated | `GLW` | 5.1 | 5.8 | 16.8% | 23.2 | 34.7% | 21.2% | 1.0% | **77 WATCH** | **13** |
| Robinhood Markets, Inc. | `HOOD` | 13.1 | 12.9 | 45.7% | 22.8 | 39.6% | 28.5% | — | **77 WATCH** | **0** |
| Microsoft Corporation | `MSFT` | 9.8 | 10.0 | 47.1% | 18.9 | 20.9% | 20.8% | 0.1% | **77 WATCH** | **3** |
| AXT Inc | `AXT` | 13.2 | 13.3 | 19.6% | 13.5 | 116.3% | 111.5% | 0.8% | **75 WATCH** | **28** |
| Credo Technology Group Holding  | `CRDO` | 9.4 | 9.8 | 30.6% | 9.4 | 56.5% | 57.8% | 2.0% | **75 WATCH** | **18** |
| Broadcom Inc. | `AVGO` | 17.3 | 18.2 | 51.7% | 12.5 | 56.0% | 56.5% | 1.8% | **75 WATCH** | **28** |
| Applied Materials, Inc. | `AMAT` | 6.7 | 7.2 | 32.9% | 11.9 | 27.9% | 20.7% | 1.0% | **75 WATCH** | **18** |
| NVIDIA Corporation | `NVDA` | 8.9 | 9.3 | 66.1% | 8.1 | 72.3% | 71.5% | 2.4% | **75 WATCH** | **18** |
| Western Digital Corporation | `WDC` | 8.9 | 9.4 | 40.9% | 8.7 | 60.8% | 39.0% | 2.1% | **75 WATCH** | **18** |
| Oracle Corporation | `ORCL` | 4.7 | 6.9 | 35.3% | 10.7 | 32.5% | 45.0% | -14.7% | **70 WATCH** | **10** |
| XIAOMI-W | `XIAOMI` | 1.5 | 1.3 | 3.3% | 17.2 | 38.7% | 15.7% | -5.7% | **70 WATCH** | **10** |
| Applovin Corporation | `APP` | 21.5 | 21.6 | 77.8% | 23.5 | 27.8% | 26.2% | 2.3% | **67 WATCH** | **18** |
| Micron Technology, Inc. | `MU` | 4.7 | 4.6 | 79.7% | 3.7 | 14.3% | 13.0% | 5.4% | **65 WATCH** | **30** |
| Tesla, Inc. | `TSLA` | 14.9 | 14.7 | 3.4% | 179.9 | 25.1% | 14.5% | 0.3% | **30** | **63** |
| Coherent Corp. | `COHR` | 6.1 | 7.5 | 14.1% | 15.4 | 52.4% | 39.5% | -3.5% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 10.4 | 10.5 | 33.0% | 32.3 | 12.4% | 8.1% | 2.1% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 7.8 | 8.4 | 32.2% | 26.4 | 5.3% | -3.3% | 1.1% | **0** | **58** |
| IREN LIMITED | `IREN` | 7.4 | 17.9 | -72.9% | 44.9 | 113.0% | 211.3% | — | **0** | **55** |
| Netflix, Inc. | `NFLX` | 5.2 | 5.4 | 31.3% | 16.8 | 4.8% | 10.6% | 9.8% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.5 | 0.5 | -14.8% | -266.6 | 96.4% | 23.2% | -40.3% | **0** | **50** |
| Meta Platforms, Inc. | `META` | 7.8 | 7.8 | 37.8% | 20.7 | 16.3% | 22.0% | 0.9% | **49** | **38** |
| Palantir Technologies Inc. | `PLTR` | 67.8 | 67.0 | 45.6% | 79.9 | 50.3% | 55.0% | 0.5% | **33** | **48** |
| Bloom Energy Corporation | `BE` | 15.5 | 16.4 | 14.3% | 37.4 | 64.8% | 59.8% | -0.0% | **45** | **35** |
| Dell Technologies Inc. | `DELL` | 1.2 | 1.4 | 11.3% | 9.8 | 8.0% | 21.8% | 2.4% | **45** | **38** |
| Adobe Inc. | `ADBE` | 3.0 | 3.0 | 35.4% | 6.6 | 9.9% | 5.0% | — | **45** | **30** |
| SamsungElec | `SAMSUNG` | 2.0 | 1.6 | 46.1% | 2.4 | 58.8% | 38.4% | 10.1% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.7 | 7.0% | 11.7% | -48.0% | **35** | **45** |
| Arm Holdings plc | `ARM` | 36.6 | 38.0 | 17.0% | 60.4 | 36.7% | 37.3% | 0.6% | **43** | **33** |
| Lumentum Holdings Inc. | `LITE` | 15.0 | 16.5 | 23.4% | 15.5 | 60.2% | 58.6% | 0.3% | **10** | **43** |
| Coinbase Global, Inc. | `COIN` | 4.5 | 4.4 | 0.1% | 37.4 | 872.3% | 23.5% | 14.9% | **40** | **5** |
| Nebius Group N.V. | `NBIS` | 12.4 | 17.3 | -18.7% | -31.7 | -6713.0% | 284.0% | -75.3% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 2.9 | 9.4 | -0.5% | -31.6 | 29.7% | 107.3% | -68.1% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 3.0 | 6.6 | -6.3% | 15.0 | 174.5% | 5.9% | -4.1% | **0** | **40** |
| SK hynix | `SKHYNIX` | 3.1 | 2.8 | 74.5% | 2.2 | 47.7% | 57.8% | — | **30** | **5** |
| SK hynix | `SKHY` | 3.1 | 2.8 | 74.5% | 2.2 | 47.7% | 57.8% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.5 | 7.4 | 33.3% | 18.7 | -23.6% | 27.9% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.7 | 3.9 | 13.1% | 24.8 | -16.4% | 15.9% | -1.2% | **0** | **30** |
| Intel Corporation | `INTC` | 4.9 | 5.5 | 10.3% | 31.1 | 20.8% | 12.0% | 0.3% | **5** | **28** |
| Strategy Inc | `MSTR` | 50.4 | 77.6 | -1100.1% | 3.3 | 209.9% | 3.1% | -13.0% | **25** | **25** |
| BitMine Immersion Technologies, | `BMNR` | 60.9 | 61.7 | -216.3% | 12.9 | 137.9% | 197.6% | -1.3% | **25** | **10** |
| Applied Optoelectronics, Inc. | `AAOI` | 3.8 | 3.8 | -6.8% | 8.9 | 398.5% | 137.8% | -46.6% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 99.4 | 90.5 | 6252.0% | 38.0 | -79.8% | 22.8% | — | **0** | **25** |
| Circle Internet Group, Inc. | `CRCL` | 3.8 | 3.4 | 11.3% | 31.7 | -1.6% | 21.2% | 2.3% | **5** | **23** |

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
