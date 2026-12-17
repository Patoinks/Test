# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-17 15:10 UTC  
**Availability scope:** user-confirmed OKX EEA Stock Futures / X-Perp  
**OKX stock/ETF markets in configured universe:** 72  
**Public companies analysed:** 55  
**SHORT CORE:** 4  
**LONG CORE:** 5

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
| 1 | Taiwan Semiconductor Manufactur | TSM | 5.4% | 8.4% | 6.9% | 88 | -6 | **82** | **CORE** | yes |
| 2 | Marvell Technology, Inc. | MRVL | 7.0% | 17.3% | 12.1% | 90 | -10 | **80** | **CORE** | yes |
| 3 | QUALCOMM Incorporated | QCOM | 5.4% | 9.1% | 7.3% | 85 | -6 | **79** | **CORE** | yes |
| 4 | Sandisk Corporation | SNDK | 3.5% | 11.5% | 7.5% | 82 | -6 | **76** | **CORE** | yes |
| 5 | Robinhood Markets, Inc. | HOOD | 9.1% | 1.9% | 5.5% | 80 | -4 | **76** | **CORE** | yes |
| 6 | Microsoft Corporation | MSFT | 3.2% | -1.3% | 1.0% | 76 | -1 | **75** | **CORE** | yes |
| 7 | Advanced Micro Devices, Inc. | AMD | 6.9% | 19.3% | 13.1% | 84 | -10 | **74** | **WATCH** | yes |
| 8 | Corning Incorporated | GLW | 5.5% | 10.3% | 7.9% | 80 | -6 | **74** | **WATCH** | yes |
| 9 | NVIDIA Corporation | NVDA | 8.7% | 6.7% | 7.7% | 80 | -6 | **74** | **WATCH** | yes |
| 10 | Applovin Corporation | APP | -2.8% | -0.6% | -1.7% | 72 | +1 | **73** | **WATCH** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Rocket Lab Corporation | RKLB | 6.0% | 0.6% | 3.3% | 100 | +3 | **100** | **CORE** | yes |
| 2 | Moderna, Inc. | MRNA | 18.6% | 9.7% | 14.2% | 97 | +11 | **100** | **CORE** | yes |
| 3 | Cerebras Systems Inc. | CBRS | 8.8% | 37.9% | 23.3% | 82 | +19 | **100** | **CORE** | yes |
| 4 | AST SpaceMobile, Inc. | ASTS | 13.7% | 5.0% | 9.3% | 80 | +7 | **87** | **CORE** | yes |
| 5 | IonQ, Inc. | IONQ | 8.1% | 8.0% | 8.1% | 79 | +6 | **85** | **CORE** | yes |
| 6 | USA Rare Earth, Inc. | USAR | 13.9% | -22.0% | -4.0% | 86 | -3 | **83** | **CORE** | yes |
| 7 | Okta, Inc. | OKTA | 2.5% | 9.4% | 5.9% | 60 | +5 | **65** | **WATCH** | yes |
| 8 | IREN LIMITED | IREN | 11.5% | -0.3% | 5.6% | 55 | +5 | **60** | **WATCH** | no |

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
| 7 | Broadcom Inc. | `AVGO` | 75 | 100 | **82** | **CORE** |
| 8 | Credo Technology Group Holding  | `CRDO` | 75 | 100 | **82** | **CORE** |
| 9 | Robinhood Markets, Inc. | `HOOD` | 77 | 86 | **80** | **CORE** |
| 10 | Corning Incorporated | `GLW` | 77 | 86 | **80** | **CORE** |

## Combined model — SHORT

Weighted score: **70% fundamental + 30% P/E trend**.

| Rank | Company | OKX | Fundamental SHORT | P/E trend SHORT | Combined | Signal |
|---:|---|---|---:|---:|---:|---|
| 1 | Rocket Lab Corporation | `RKLB` | 100 | 0 | **100** | **CORE** |
| 2 | Moderna, Inc. | `MRNA` | 97 | 0 | **97** | **CORE** |
| 3 | USA Rare Earth, Inc. | `USAR` | 86 | 0 | **86** | **CORE** |
| 4 | Cerebras Systems Inc. | `CBRS` | 82 | 0 | **82** | **WATCH** |
| 5 | AST SpaceMobile, Inc. | `ASTS` | 80 | 0 | **80** | **WATCH** |
| 6 | IonQ, Inc. | `IONQ` | 79 | 0 | **79** | **WATCH** |
| 7 | Okta, Inc. | `OKTA` | 80 | 13 | **60** | **WATCH** |

## P/E Compression + Growth — LONG

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | LONG score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Marvell Technology, Inc. | `MRVL` | 106.4 | 19.7 | -81.5% | 99.5% | 80.1% | accelerating | **100** | **CORE** |
| 2 | Advanced Micro Devices, Inc. | `AMD` | 103.8 | 27.6 | -73.4% | 118.2% | 83.6% | accelerating | **100** | **CORE** |
| 3 | AXT Inc | `AXT` | 77.6 | 14.9 | -80.8% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 4 | Broadcom Inc. | `AVGO` | 40.8 | 12.4 | -69.5% | 55.3% | 56.5% | decelerating | **100** | **CORE** |
| 5 | Credo Technology Group Holding  | `CRDO` | 31.8 | 10.2 | -67.8% | 56.7% | 57.6% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 57.5 | 17.6 | -69.4% | 52.4% | 39.5% | decelerating | **100** | **CORE** |
| 7 | Oracle Corporation | `ORCL` | 20.4 | 11.0 | -46.0% | 32.3% | 44.8% | accelerating | **95** | **CORE** |
| 8 | Arm Holdings plc | `ARM` | 216.4 | 60.9 | -71.9% | 36.6% | 37.2% | accelerating | **95** | **CORE** |
| 9 | Bloom Energy Corporation | `BE` | 130.1 | 40.1 | -69.2% | 64.8% | 59.8% | decelerating | **92** | **CORE** |
| 10 | NVIDIA Corporation | `NVDA` | 14.4 | 8.1 | -44.0% | 72.3% | 71.5% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.5 | 39.8 | 1051.2% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Circle Internet Group, Inc. | `CRCL` | 26.5 | 35.6 | 34.6% | -1.6% | 21.8% | accelerating | **60** | **WATCH** |
| 3 | Alphabet Inc. | `GOOGL` | 14.4 | 17.9 | 24.3% | -23.8% | 27.8% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 43.5 | 33.5 | -27.6% | 796.7 | 36.5% | -0.6% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **97** | **CORE** | 42.0 | 35.0 | -80.8% | -62.5 | 11.5% | -0.6% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 117.9 | 77.6 | -984.3% | -8.2 | 739.8% | -13.4% |
| 4 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **82** | **WATCH** | 44.6 | 33.2 | -99.3% | 74.3 | 213.4% | — |
| 5 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 11.9 | 10.9 | 10.0% | 48.2 | 11.1% | 2.8% |
| 6 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 73.4 | 60.7 | -393.3% | -17.3 | 241.4% | -18.0% |
| 7 | IonQ, Inc. | `IONQ-USDT-SWAP` | **79** | **WATCH** | 39.4 | 31.8 | -306.3% | -22.5 | 71.5% | -0.8% |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 4.1 | 4.1 | 20.8% | 13.7 | 15.4% | 5.1% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.4 | 2.2 | 58.0% | 15.0 | 38.1% | 57.2% |
| 3 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **85** | **WATCH** | 14.5 | 13.4 | 18.0% | 19.7 | 80.1% | 1.0% |
| 4 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.7 | 3.4 | 72.7% | 2.7 | 22.2% | 10.4% |
| 5 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 9.3 | 9.3 | 47.1% | 18.0 | 20.8% | 0.1% |
| 6 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 5.4 | 5.5 | 16.8% | 24.5 | 21.2% | 0.9% |
| 7 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **77** | **WATCH** | 12.5 | 11.0 | 45.7% | 21.6 | 29.1% | — |
| 8 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 17.7 | 16.3 | 17.8% | 27.6 | 83.6% | 0.9% |
| 9 | Applovin Corporation | `APP-USDT-SWAP` | **75** | **CORE** | 19.0 | 19.6 | 77.8% | 20.8 | 26.1% | 2.6% |
| 10 | Applied Materials, Inc. | `AMAT-USDT-SWAP` | **75** | **WATCH** | 7.3 | 6.9 | 32.9% | 12.9 | 21.0% | 0.9% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 8.16 | 22.50 | **175.6%** | 4 | USD |
| 2 | Applied Optoelectronics, Inc. | `AAOI` | 35.88 | 97.00 | **170.3%** | 6 | USD |
| 3 | Sandisk Corporation | `SNDK` | 95.27 | 233.28 | **144.9%** | 24 | USD |
| 4 | SamsungElec | `SAMSUNG` | 179000.00 | 423777.78 | **136.7%** | 36 | KRW |
| 5 | SK hynix | `SKHYNIX` | 1224000.00 | 2728306.20 | **122.9%** | 39 | KRW |
| 6 | Nebius Group N.V. | `NBIS` | 102.85 | 224.95 | **118.7%** | 22 | USD |
| 7 | AXT Inc | `AXT` | 38.03 | 82.77 | **117.7%** | 7 | USD |
| 8 | AST SpaceMobile, Inc. | `ASTS` | 26.18 | 55.68 | **112.7%** | 12 | USD |
| 9 | CoreWeave, Inc. | `CRWV` | 51.64 | 106.10 | **105.5%** | 41 | USD |
| 10 | Circle Internet Group, Inc. | `CRCL` | 43.91 | 88.34 | **101.2%** | 26 | USD |
| 11 | Credo Technology Group Holding  | `CRDO` | 101.14 | 197.01 | **94.8%** | 21 | USD |
| 12 | Coinbase Global, Inc. | `COIN` | 92.10 | 175.28 | **90.3%** | 35 | USD |
| 13 | Super Micro Computer, Inc. | `SMCI` | 24.68 | 43.60 | **76.7%** | 15 | USD |
| 14 | NVIDIA Corporation | `NVDA` | 133.95 | 232.07 | **73.3%** | 58 | USD |
| 15 | Oracle Corporation | `ORCL` | 119.46 | 204.36 | **71.1%** | 40 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 261.94 | 166.05 | **-36.6%** | 19 | USD |
| 2 | Fluence Energy, Inc. | `FLNC` | 6.69 | 6.46 | **-3.4%** | 20 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 4.1 | 4.1 | 20.8% | 13.7 | 26.2% | 15.4% | 5.1% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 43.5 | 33.5 | -27.6% | 796.7 | 77.8% | 36.5% | -0.6% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 42.0 | 35.0 | -80.8% | -62.5 | 39.8% | 11.5% | -0.6% | **0** | **97 CORE** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.4 | 2.2 | 58.0% | 15.0 | 33.8% | 38.1% | 57.2% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 117.9 | 77.6 | -984.3% | -8.2 | 33.8% | 739.8% | -13.4% | **0** | **86 CORE** |
| Marvell Technology, Inc. | `MRVL` | 14.5 | 13.4 | 18.0% | 19.7 | 99.5% | 80.1% | 1.0% | **85 WATCH** | **13** |
| Sandisk Corporation | `SNDK` | 3.7 | 3.4 | 72.7% | 2.7 | 24.4% | 22.2% | 10.4% | **82 CORE** | **10** |
| Cerebras Systems Inc. | `CBRS` | 44.6 | 33.2 | -99.3% | 74.3 | 589.0% | 213.4% | — | **0** | **82 WATCH** |
| Okta, Inc. | `OKTA` | 11.9 | 10.9 | 10.0% | 48.2 | 11.8% | 11.1% | 2.8% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 73.4 | 60.7 | -393.3% | -17.3 | 24.2% | 241.4% | -18.0% | **0** | **80 WATCH** |
| IonQ, Inc. | `IONQ` | 39.4 | 31.8 | -306.3% | -22.5 | -40.1% | 71.5% | -0.8% | **0** | **79 WATCH** |
| Robinhood Markets, Inc. | `HOOD` | 12.5 | 11.0 | 45.7% | 21.6 | 39.7% | 29.1% | — | **77 WATCH** | **0** |
| Microsoft Corporation | `MSFT` | 9.3 | 9.3 | 47.1% | 18.0 | 20.8% | 20.8% | 0.1% | **77 WATCH** | **3** |
| Advanced Micro Devices, Inc. | `AMD` | 17.7 | 16.3 | 17.8% | 27.6 | 118.2% | 83.6% | 0.9% | **77 WATCH** | **13** |
| Corning Incorporated | `GLW` | 5.4 | 5.5 | 16.8% | 24.5 | 34.7% | 21.2% | 0.9% | **77 WATCH** | **13** |
| NVIDIA Corporation | `NVDA` | 8.9 | 8.1 | 66.1% | 8.1 | 72.3% | 71.5% | 2.4% | **75 WATCH** | **18** |
| Applovin Corporation | `APP` | 19.0 | 19.6 | 77.8% | 20.8 | 27.8% | 26.1% | 2.6% | **75 CORE** | **10** |
| AXT Inc | `AXT` | 14.6 | 11.2 | 19.6% | 14.9 | 116.3% | 111.5% | 0.7% | **75 WATCH** | **28** |
| Broadcom Inc. | `AVGO` | 17.1 | 16.4 | 51.7% | 12.4 | 55.3% | 56.5% | 1.8% | **75 WATCH** | **28** |
| Credo Technology Group Holding  | `CRDO` | 10.3 | 8.9 | 30.6% | 10.2 | 56.7% | 57.6% | 1.8% | **75 WATCH** | **18** |
| Applied Materials, Inc. | `AMAT` | 7.3 | 6.9 | 32.9% | 12.9 | 28.3% | 21.0% | 0.9% | **75 WATCH** | **18** |
| Western Digital Corporation | `WDC` | 9.6 | 9.0 | 40.9% | 9.4 | 60.8% | 39.0% | 2.0% | **75 WATCH** | **18** |
| XIAOMI-W | `XIAOMI` | 1.4 | 1.3 | 3.3% | 16.9 | 38.7% | 15.7% | -5.8% | **70 WATCH** | **10** |
| Oracle Corporation | `ORCL` | 4.8 | 6.6 | 35.3% | 11.0 | 32.3% | 44.8% | -14.4% | **70 WATCH** | **10** |
| Micron Technology, Inc. | `MU` | 7.0 | 6.5 | 74.6% | 4.1 | 16.4% | 14.4% | 3.1% | **70 CORE** | **30** |
| Tesla, Inc. | `TSLA` | 14.5 | 13.6 | 3.4% | 175.0 | 25.3% | 14.3% | 0.3% | **30** | **63** |
| Coherent Corp. | `COHR` | 6.9 | 6.8 | 14.1% | 17.6 | 52.4% | 39.5% | -3.1% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 9.9 | 10.0 | 33.0% | 30.9 | 12.4% | 8.1% | 2.2% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 7.8 | 8.4 | 32.2% | 26.2 | 5.5% | -3.2% | 1.1% | **0** | **58** |
| Meta Platforms, Inc. | `META` | 7.5 | 7.3 | 37.8% | 19.9 | 16.3% | 22.0% | 0.9% | **57 WATCH** | **38** |
| Bloom Energy Corporation | `BE` | 16.6 | 14.9 | 14.3% | 40.1 | 64.8% | 59.8% | -0.0% | **40** | **55** |
| IREN LIMITED | `IREN` | 8.4 | 17.1 | -72.9% | 50.8 | 113.0% | 211.3% | — | **0** | **55** |
| Netflix, Inc. | `NFLX` | 4.9 | 5.1 | 31.3% | 15.8 | 4.8% | 10.6% | 10.4% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.6 | 0.5 | -14.8% | -292.1 | 96.4% | 24.9% | -36.8% | **0** | **50** |
| Palantir Technologies Inc. | `PLTR` | 63.0 | 59.1 | 45.6% | 74.9 | 50.3% | 54.5% | 0.6% | **45** | **48** |
| Adobe Inc. | `ADBE` | 2.9 | 2.9 | 35.4% | 6.5 | 9.9% | 5.0% | — | **45** | **30** |
| Dell Technologies Inc. | `DELL` | 1.2 | 1.3 | 11.3% | 10.0 | 7.6% | 22.1% | 2.4% | **45** | **38** |
| SamsungElec | `SAMSUNG` | 2.0 | 1.6 | 46.1% | 2.4 | 59.1% | 38.6% | 10.1% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.6 | 6.5% | 11.3% | -50.4% | **35** | **45** |
| Arm Holdings plc | `ARM` | 36.9 | 32.9 | 17.0% | 60.9 | 36.6% | 37.2% | 0.6% | **43** | **33** |
| Lumentum Holdings Inc. | `LITE` | 16.3 | 15.1 | 23.4% | 16.8 | 60.2% | 58.6% | 0.2% | **10** | **43** |
| Coinbase Global, Inc. | `COIN` | 4.5 | 3.9 | 0.1% | 37.0 | 945.9% | 23.5% | 15.1% | **40** | **5** |
| Nebius Group N.V. | `NBIS` | 13.8 | 16.5 | -18.7% | -35.4 | -3930.8% | 286.0% | -67.7% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 2.9 | 8.9 | -0.5% | -32.2 | 30.1% | 107.7% | -67.6% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 2.9 | 6.1 | -6.3% | 14.2 | 174.5% | 5.9% | -4.3% | **0** | **40** |
| SK hynix | `SKHYNIX` | 3.2 | 2.7 | 74.5% | 2.3 | 47.9% | 57.9% | — | **30** | **5** |
| SK hynix | `SKHY` | 3.2 | 2.7 | 74.5% | 2.3 | 47.9% | 57.9% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.2 | 6.7 | 33.3% | 17.9 | -23.8% | 27.8% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.5 | 3.6 | 13.1% | 23.7 | -16.5% | 15.8% | -1.2% | **0** | **30** |
| Intel Corporation | `INTC` | 5.1 | 5.0 | 10.3% | 31.9 | 20.8% | 12.0% | 0.3% | **5** | **28** |
| BitMine Immersion Technologies, | `BMNR` | 59.8 | 51.3 | -216.3% | 12.7 | 137.9% | 197.6% | -1.4% | **25** | **10** |
| Strategy Inc | `MSTR` | 51.3 | 73.9 | -1100.1% | 3.4 | 457.6% | 3.1% | -12.8% | **25** | **25** |
| Applied Optoelectronics, Inc. | `AAOI` | 4.4 | 3.7 | -6.8% | 10.3 | 398.5% | 137.8% | -40.2% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 104.2 | 85.4 | 6252.0% | 39.8 | -79.8% | 22.8% | — | **0** | **25** |
| Circle Internet Group, Inc. | `CRCL` | 3.7 | 2.9 | 11.3% | 35.6 | -1.6% | 21.8% | 2.3% | **5** | **23** |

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
