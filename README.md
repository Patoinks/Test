# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2027-01-01 02:49 UTC  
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
| 1 | Marvell Technology, Inc. | MRVL | -1.5% | -3.2% | -2.3% | 90 | +2 | **92** | **CORE** | yes |
| 2 | Taiwan Semiconductor Manufactur | TSM | -0.7% | -2.6% | -1.6% | 88 | +1 | **89** | **CORE** | yes |
| 3 | AXT Inc | AXT | -5.1% | -13.0% | -9.0% | 82 | +7 | **89** | **CORE** | yes |
| 4 | QUALCOMM Incorporated | QCOM | -1.3% | -4.0% | -2.7% | 85 | +2 | **87** | **CORE** | yes |
| 5 | Advanced Micro Devices, Inc. | AMD | -1.4% | -3.1% | -2.2% | 84 | +2 | **86** | **CORE** | yes |
| 6 | Credo Technology Group Holding  | CRDO | -0.6% | -6.9% | -3.7% | 82 | +3 | **85** | **CORE** | yes |
| 7 | Sandisk Corporation | SNDK | -2.1% | -4.2% | -3.1% | 82 | +3 | **85** | **CORE** | yes |
| 8 | Broadcom Inc. | AVGO | -1.7% | -2.9% | -2.3% | 82 | +2 | **84** | **CORE** | yes |
| 9 | Robinhood Markets, Inc. | HOOD | -0.5% | -8.7% | -4.6% | 80 | +4 | **84** | **CORE** | yes |
| 10 | NVIDIA Corporation | NVDA | -1.3% | -4.9% | -3.1% | 80 | +3 | **83** | **CORE** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Moderna, Inc. | MRNA | -1.9% | 1.7% | -0.1% | 100 | +0 | **100** | **CORE** | yes |
| 2 | Rocket Lab Corporation | RKLB | -2.8% | -8.0% | -5.4% | 100 | -4 | **96** | **CORE** | yes |
| 3 | USA Rare Earth, Inc. | USAR | -2.7% | 5.8% | 1.6% | 86 | +1 | **87** | **CORE** | yes |
| 4 | IonQ, Inc. | IONQ | -4.2% | 4.7% | 0.3% | 79 | +0 | **79** | **CORE** | yes |
| 5 | AST SpaceMobile, Inc. | ASTS | -1.4% | -10.8% | -6.1% | 80 | -5 | **75** | **CORE** | yes |
| 6 | Okta, Inc. | OKTA | -2.0% | 8.0% | 3.0% | 67 | +2 | **69** | **WATCH** | yes |
| 7 | Cerebras Systems Inc. | CBRS | -2.6% | -15.3% | -9.0% | 75 | -7 | **68** | **WATCH** | yes |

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
| 1 | Moderna, Inc. | `MRNA` | 100 | 0 | **100** | **CORE** |
| 2 | Rocket Lab Corporation | `RKLB` | 100 | 0 | **100** | **WATCH** |
| 3 | USA Rare Earth, Inc. | `USAR` | 86 | 0 | **86** | **CORE** |
| 4 | AST SpaceMobile, Inc. | `ASTS` | 80 | 0 | **80** | **WATCH** |
| 5 | IonQ, Inc. | `IONQ` | 79 | 0 | **79** | **WATCH** |
| 6 | Cerebras Systems Inc. | `CBRS` | 75 | 0 | **75** | **WATCH** |
| 7 | Okta, Inc. | `OKTA` | 88 | 18 | **67** | **WATCH** |

## P/E Compression + Growth — LONG

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | LONG score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Marvell Technology, Inc. | `MRVL` | 97.2 | 18.0 | -81.5% | 99.5% | 80.1% | accelerating | **100** | **CORE** |
| 2 | AXT Inc | `AXT` | 62.6 | 12.0 | -80.8% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 3 | Advanced Micro Devices, Inc. | `AMD` | 99.7 | 26.4 | -73.5% | 118.3% | 83.7% | accelerating | **100** | **CORE** |
| 4 | Credo Technology Group Holding  | `CRDO` | 27.6 | 8.9 | -67.8% | 56.5% | 57.8% | decelerating | **100** | **CORE** |
| 5 | Broadcom Inc. | `AVGO` | 41.6 | 12.6 | -69.8% | 55.9% | 56.4% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 49.6 | 15.2 | -69.4% | 52.4% | 39.5% | decelerating | **100** | **CORE** |
| 7 | Oracle Corporation | `ORCL` | 18.9 | 10.2 | -46.1% | 32.5% | 45.0% | accelerating | **95** | **CORE** |
| 8 | Arm Holdings plc | `ARM` | 197.2 | 55.5 | -71.9% | 36.7% | 37.3% | accelerating | **95** | **CORE** |
| 9 | Bloom Energy Corporation | `BE` | 126.9 | 38.2 | -69.9% | 64.8% | 60.4% | decelerating | **92** | **CORE** |
| 10 | NVIDIA Corporation | `NVDA` | 14.5 | 8.1 | -44.1% | 72.4% | 71.7% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.4 | 38.8 | 1051.2% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Circle Internet Group, Inc. | `CRCL` | 26.4 | 35.6 | 34.6% | -3.7% | 20.3% | accelerating | **60** | **WATCH** |
| 3 | Alphabet Inc. | `GOOGL` | 14.7 | 18.2 | 23.8% | -23.6% | 28.1% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **WATCH** | 39.6 | 32.1 | -27.6% | 725.8 | 36.4% | -0.6% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **100** | **CORE** | 40.9 | 40.5 | -80.8% | -60.9 | 12.2% | -0.6% |
| 3 | Okta, Inc. | `OKTA-USDT-SWAP` | **88** | **CORE** | 13.8 | 13.1 | 10.0% | 55.9 | 11.1% | 2.4% |
| 4 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 149.8 | 123.8 | -984.3% | -10.4 | 653.3% | -10.6% |
| 5 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 69.6 | 64.5 | -393.3% | -16.4 | 239.6% | -19.0% |
| 6 | IonQ, Inc. | `IONQ-USDT-SWAP` | **79** | **WATCH** | 39.5 | 34.6 | -306.3% | -22.6 | 71.5% | -0.8% |
| 7 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **75** | **WATCH** | 35.7 | 27.9 | -99.3% | 59.3 | 213.4% | — |
| 8 | Tesla, Inc. | `TSLA-USDT-SWAP` | **63** | **WATCH** | 14.9 | 14.6 | 3.4% | 180.5 | 14.5% | 0.3% |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 3.9 | 4.1 | 20.8% | 13.0 | 15.4% | 5.4% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.4 | 2.3 | 58.0% | 14.5 | 38.1% | 59.3% |
| 3 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **85** | **WATCH** | 13.3 | 13.1 | 18.0% | 18.0 | 80.1% | 1.1% |
| 4 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.3 | 3.1 | 72.7% | 2.4 | 22.6% | 11.8% |
| 5 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 9.8 | 10.0 | 47.1% | 18.9 | 20.8% | 0.1% |
| 6 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 5.0 | 5.4 | 16.8% | 22.5 | 21.2% | 1.0% |
| 7 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **77** | **WATCH** | 12.4 | 12.0 | 45.7% | 22.1 | 28.4% | — |
| 8 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 17.0 | 16.7 | 17.8% | 26.4 | 83.7% | 1.0% |
| 9 | Micron Technology, Inc. | `MU-USDT-SWAP` | **77** | **CORE** | 4.2 | 3.8 | 79.7% | 3.3 | 14.3% | 6.2% |
| 10 | Applied Materials, Inc. | `AMAT-USDT-SWAP` | **75** | **WATCH** | 6.5 | 6.5 | 32.9% | 11.5 | 20.7% | 1.1% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 7.96 | 22.50 | **182.7%** | 4 | USD |
| 2 | USA Rare Earth, Inc. | `USAR` | 6.45 | 17.90 | **177.5%** | 6 | USD |
| 3 | AXT Inc | `AXT` | 30.65 | 82.77 | **170.1%** | 7 | USD |
| 4 | Sandisk Corporation | `SNDK` | 83.77 | 220.45 | **163.2%** | 24 | USD |
| 5 | Nebius Group N.V. | `NBIS` | 85.94 | 218.27 | **154.0%** | 22 | USD |
| 6 | SK hynix | `SKHYNIX` | 1124000.00 | 2678819.00 | **138.3%** | 39 | KRW |
| 7 | SamsungElec | `SAMSUNG` | 176100.00 | 416833.34 | **136.7%** | 36 | KRW |
| 8 | Credo Technology Group Holding  | `CRDO` | 87.68 | 197.01 | **124.7%** | 21 | USD |
| 9 | AST SpaceMobile, Inc. | `ASTS` | 24.83 | 52.16 | **110.1%** | 14 | USD |
| 10 | CoreWeave, Inc. | `CRWV` | 51.57 | 105.68 | **104.9%** | 41 | USD |
| 11 | Circle Internet Group, Inc. | `CRCL` | 43.89 | 85.84 | **95.6%** | 26 | USD |
| 12 | Applied Materials, Inc. | `AMAT` | 286.24 | 539.69 | **88.5%** | 35 | USD |
| 13 | Oracle Corporation | `ORCL` | 111.04 | 204.25 | **83.9%** | 41 | USD |
| 14 | Micron Technology, Inc. | `MU` | 680.03 | 1249.31 | **83.7%** | 45 | USD |
| 15 | Cerebras Systems Inc. | `CBRS` | 111.16 | 197.29 | **77.5%** | 14 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 255.01 | 169.89 | **-33.4%** | 19 | USD |
| 2 | Okta, Inc. | `OKTA` | 248.97 | 227.57 | **-8.6%** | 42 | USD |
| 3 | Applovin Corporation | `APP` | 493.24 | 491.28 | **-0.4%** | 34 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 3.9 | 4.1 | 20.8% | 13.0 | 26.3% | 15.4% | 5.4% | **100 CORE** | **0** |
| Moderna, Inc. | `MRNA` | 40.9 | 40.5 | -80.8% | -60.9 | 39.9% | 12.2% | -0.6% | **0** | **100 CORE** |
| Rocket Lab Corporation | `RKLB` | 39.6 | 32.1 | -27.6% | 725.8 | 77.3% | 36.4% | -0.6% | **0** | **100 WATCH** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.4 | 2.3 | 58.0% | 14.5 | 33.8% | 38.1% | 59.3% | **90 CORE** | **10** |
| Okta, Inc. | `OKTA` | 13.8 | 13.1 | 10.0% | 55.9 | 11.8% | 11.1% | 2.4% | **0** | **88 CORE** |
| USA Rare Earth, Inc. | `USAR` | 149.8 | 123.8 | -984.3% | -10.4 | 42.8% | 653.3% | -10.6% | **0** | **86 CORE** |
| Marvell Technology, Inc. | `MRVL` | 13.3 | 13.1 | 18.0% | 18.0 | 99.5% | 80.1% | 1.1% | **85 WATCH** | **13** |
| Sandisk Corporation | `SNDK` | 3.3 | 3.1 | 72.7% | 2.4 | 24.9% | 22.6% | 11.8% | **82 CORE** | **10** |
| AST SpaceMobile, Inc. | `ASTS` | 69.6 | 64.5 | -393.3% | -16.4 | 22.8% | 239.6% | -19.0% | **0** | **80 WATCH** |
| IonQ, Inc. | `IONQ` | 39.5 | 34.6 | -306.3% | -22.6 | -40.1% | 71.5% | -0.8% | **0** | **79 WATCH** |
| Advanced Micro Devices, Inc. | `AMD` | 17.0 | 16.7 | 17.8% | 26.4 | 118.3% | 83.7% | 1.0% | **77 WATCH** | **13** |
| Robinhood Markets, Inc. | `HOOD` | 12.4 | 12.0 | 45.7% | 22.1 | 39.6% | 28.4% | — | **77 WATCH** | **0** |
| Corning Incorporated | `GLW` | 5.0 | 5.4 | 16.8% | 22.5 | 34.7% | 21.2% | 1.0% | **77 WATCH** | **13** |
| Micron Technology, Inc. | `MU` | 4.2 | 3.8 | 79.7% | 3.3 | 15.4% | 14.3% | 6.2% | **77 CORE** | **30** |
| Microsoft Corporation | `MSFT` | 9.8 | 10.0 | 47.1% | 18.9 | 20.9% | 20.8% | 0.1% | **77 WATCH** | **3** |
| AXT Inc | `AXT` | 11.8 | 9.5 | 19.6% | 12.0 | 116.3% | 111.5% | 0.9% | **75 WATCH** | **28** |
| Credo Technology Group Holding  | `CRDO` | 8.9 | 8.4 | 30.6% | 8.9 | 56.5% | 57.8% | 2.1% | **75 WATCH** | **18** |
| Broadcom Inc. | `AVGO` | 17.4 | 17.6 | 51.7% | 12.6 | 55.9% | 56.4% | 1.8% | **75 WATCH** | **28** |
| NVIDIA Corporation | `NVDA` | 8.9 | 8.8 | 66.1% | 8.1 | 72.4% | 71.7% | 2.4% | **75 WATCH** | **18** |
| Applied Materials, Inc. | `AMAT` | 6.5 | 6.5 | 32.9% | 11.5 | 27.9% | 20.7% | 1.1% | **75 WATCH** | **18** |
| Western Digital Corporation | `WDC` | 8.9 | 8.9 | 40.9% | 8.7 | 60.8% | 39.0% | 2.1% | **75 WATCH** | **18** |
| Cerebras Systems Inc. | `CBRS` | 35.7 | 27.9 | -99.3% | 59.3 | 589.0% | 213.4% | — | **0** | **75 WATCH** |
| Oracle Corporation | `ORCL` | 4.5 | 6.5 | 35.3% | 10.2 | 32.5% | 45.0% | -15.5% | **70 WATCH** | **10** |
| XIAOMI-W | `XIAOMI` | 1.5 | 1.3 | 3.3% | 17.3 | 38.7% | 15.7% | -5.7% | **70 WATCH** | **10** |
| Applovin Corporation | `APP` | 21.5 | 21.5 | 77.8% | 22.8 | 27.8% | 26.5% | 2.3% | **67 WATCH** | **18** |
| Tesla, Inc. | `TSLA` | 14.9 | 14.6 | 3.4% | 180.5 | 24.7% | 14.5% | 0.3% | **22** | **63 WATCH** |
| Coherent Corp. | `COHR` | 6.0 | 6.3 | 14.1% | 15.2 | 52.4% | 39.5% | -3.6% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 10.2 | 10.3 | 33.0% | 31.9 | 12.4% | 8.1% | 2.2% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 7.9 | 8.4 | 32.2% | 26.4 | 5.3% | -3.4% | 1.1% | **0** | **58** |
| Meta Platforms, Inc. | `META` | 7.4 | 7.6 | 37.8% | 19.8 | 16.2% | 22.0% | 0.9% | **57 WATCH** | **38** |
| Netflix, Inc. | `NFLX` | 5.1 | 5.3 | 31.3% | 16.6 | 4.8% | 10.6% | 10.0% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.5 | 0.4 | -14.8% | -253.7 | 96.4% | 23.2% | -42.3% | **0** | **50** |
| Palantir Technologies Inc. | `PLTR` | 69.6 | 68.2 | 45.6% | 82.0 | 50.4% | 55.1% | 0.5% | **33** | **48** |
| Bloom Energy Corporation | `BE` | 15.9 | 16.0 | 14.3% | 38.2 | 64.8% | 60.4% | -0.0% | **45** | **35** |
| Dell Technologies Inc. | `DELL` | 1.2 | 1.4 | 11.3% | 10.2 | 8.0% | 21.8% | 2.3% | **45** | **38** |
| Adobe Inc. | `ADBE` | 3.0 | 3.0 | 35.4% | 6.6 | 9.9% | 5.1% | — | **45** | **30** |
| SamsungElec | `SAMSUNG` | 1.9 | 1.6 | 46.1% | 2.3 | 58.5% | 38.2% | 10.3% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.7 | 7.0% | 11.7% | -48.4% | **35** | **45** |
| Arm Holdings plc | `ARM` | 33.6 | 33.0 | 17.0% | 55.5 | 36.7% | 37.3% | 0.6% | **43** | **33** |
| Nebius Group N.V. | `NBIS` | 11.5 | 15.5 | -18.7% | -29.6 | -6713.0% | 288.1% | -81.0% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 2.9 | 9.2 | -0.5% | -31.8 | 29.7% | 107.3% | -67.7% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 3.0 | 6.5 | -6.3% | 14.9 | 153.2% | 6.0% | -4.1% | **0** | **40** |
| Coinbase Global, Inc. | `COIN` | 4.6 | 4.2 | 0.1% | 42.2 | 951.9% | 20.6% | 14.7% | **35** | **25** |
| IREN LIMITED | `IREN` | 7.7 | 17.3 | -72.9% | 28.1 | 113.0% | 211.3% | — | **0** | **35** |
| SK hynix | `SKHYNIX` | 2.9 | 2.6 | 74.5% | 2.1 | 47.5% | 57.7% | — | **30** | **5** |
| Lumentum Holdings Inc. | `LITE` | 14.7 | 14.5 | 23.4% | 15.1 | 60.2% | 58.6% | 0.3% | **30** | **23** |
| SK hynix | `SKHY` | 2.9 | 2.6 | 74.5% | 2.1 | 47.5% | 57.7% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.3 | 7.1 | 33.3% | 18.2 | -23.6% | 28.1% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.7 | 3.9 | 13.1% | 24.7 | -16.4% | 15.9% | -1.2% | **0** | **30** |
| Intel Corporation | `INTC` | 4.9 | 5.1 | 10.3% | 30.9 | 20.8% | 12.0% | 0.3% | **5** | **28** |
| Strategy Inc | `MSTR` | 57.0 | 82.8 | -1100.1% | 3.7 | 209.9% | 3.1% | -11.5% | **25** | **25** |
| BitMine Immersion Technologies, | `BMNR` | 63.8 | 61.6 | -216.3% | 13.5 | 137.9% | 197.6% | -1.3% | **25** | **10** |
| Applied Optoelectronics, Inc. | `AAOI` | 3.5 | 3.2 | -6.8% | 8.3 | 398.5% | 137.8% | -49.5% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 101.6 | 89.8 | 6252.0% | 38.8 | -79.8% | 22.8% | — | **0** | **25** |
| Circle Internet Group, Inc. | `CRCL` | 3.7 | 3.2 | 11.3% | 35.6 | -3.7% | 20.3% | 2.3% | **5** | **23** |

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
