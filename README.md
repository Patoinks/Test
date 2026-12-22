# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-22 02:43 UTC  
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
| 1 | Taiwan Semiconductor Manufactur | TSM | 0.8% | 10.8% | 5.8% | 88 | -5 | **83** | **CORE** | yes |
| 2 | QUALCOMM Incorporated | QCOM | -2.2% | 11.3% | 4.6% | 85 | -4 | **81** | **CORE** | yes |
| 3 | Sandisk Corporation | SNDK | -0.5% | 6.6% | 3.0% | 82 | -2 | **80** | **CORE** | yes |
| 4 | Marvell Technology, Inc. | MRVL | -0.2% | 18.6% | 9.2% | 84 | -7 | **77** | **CORE** | yes |
| 5 | Corning Incorporated | GLW | -0.8% | 10.5% | 4.8% | 80 | -4 | **76** | **CORE** | yes |
| 6 | Advanced Micro Devices, Inc. | AMD | -1.5% | 23.6% | 11.0% | 84 | -9 | **75** | **CORE** | yes |
| 7 | Broadcom Inc. | AVGO | 2.2% | 14.8% | 8.5% | 82 | -7 | **75** | **CORE** | yes |
| 8 | Applied Materials, Inc. | AMAT | -3.2% | 6.9% | 1.8% | 76 | -1 | **75** | **CORE** | yes |
| 9 | Credo Technology Group Holding  | CRDO | -1.5% | 20.5% | 9.5% | 82 | -8 | **74** | **WATCH** | yes |
| 10 | NVIDIA Corporation | NVDA | 0.2% | 14.4% | 7.3% | 80 | -6 | **74** | **WATCH** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Rocket Lab Corporation | RKLB | 2.0% | 7.4% | 4.7% | 100 | +4 | **100** | **CORE** | yes |
| 2 | AST SpaceMobile, Inc. | ASTS | 16.7% | 40.1% | 28.4% | 80 | +20 | **100** | **CORE** | yes |
| 3 | Moderna, Inc. | MRNA | 2.0% | 8.1% | 5.1% | 94 | +4 | **98** | **CORE** | yes |
| 4 | Cerebras Systems Inc. | CBRS | -0.8% | 38.6% | 18.9% | 82 | +15 | **97** | **CORE** | yes |
| 5 | IonQ, Inc. | IONQ | -1.3% | 27.6% | 13.1% | 82 | +10 | **92** | **CORE** | yes |
| 6 | USA Rare Earth, Inc. | USAR | 2.2% | -3.9% | -0.9% | 86 | -1 | **85** | **CORE** | yes |
| 7 | Okta, Inc. | OKTA | 0.2% | 14.2% | 7.2% | 61 | +6 | **67** | **WATCH** | yes |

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
| 1 | Marvell Technology, Inc. | `MRVL` | 109.3 | 20.2 | -81.5% | 99.5% | 80.1% | accelerating | **100** | **CORE** |
| 2 | Advanced Micro Devices, Inc. | `AMD` | 107.9 | 28.7 | -73.4% | 118.2% | 83.6% | accelerating | **100** | **CORE** |
| 3 | Broadcom Inc. | `AVGO` | 42.7 | 13.0 | -69.5% | 56.0% | 56.5% | decelerating | **100** | **CORE** |
| 4 | Credo Technology Group Holding  | `CRDO` | 33.2 | 10.2 | -69.2% | 56.5% | 57.8% | decelerating | **100** | **CORE** |
| 5 | AXT Inc | `AXT` | 78.3 | 16.0 | -79.6% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 57.7 | 18.0 | -68.8% | 52.4% | 39.5% | decelerating | **100** | **CORE** |
| 7 | Oracle Corporation | `ORCL` | 20.6 | 11.1 | -45.9% | 32.5% | 45.0% | accelerating | **95** | **CORE** |
| 8 | Arm Holdings plc | `ARM` | 226.7 | 63.7 | -71.9% | 36.7% | 37.3% | accelerating | **95** | **CORE** |
| 9 | Bloom Energy Corporation | `BE` | 126.9 | 39.1 | -69.2% | 64.8% | 59.8% | decelerating | **92** | **CORE** |
| 10 | NVIDIA Corporation | `NVDA` | 14.8 | 8.5 | -42.6% | 72.3% | 71.5% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.3 | 39.1 | 1070.7% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Circle Internet Group, Inc. | `CRCL` | 27.8 | 37.4 | 34.6% | -1.6% | 21.2% | accelerating | **60** | **WATCH** |
| 3 | Alphabet Inc. | `GOOGL` | 15.0 | 18.8 | 25.5% | -23.6% | 27.9% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 46.6 | 38.7 | -27.6% | 853.9 | 36.5% | -0.5% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **94** | **WATCH** | 39.4 | 39.0 | -80.8% | -58.6 | 12.2% | -0.6% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 120.7 | 94.8 | -984.3% | -8.4 | 738.8% | -13.1% |
| 4 | IonQ, Inc. | `IONQ-USDT-SWAP` | **82** | **WATCH** | 44.1 | 38.9 | -306.3% | -25.1 | 71.5% | -0.7% |
| 5 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **82** | **WATCH** | 45.5 | 37.6 | -99.3% | 75.7 | 213.4% | — |
| 6 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 12.4 | 11.7 | 10.0% | 50.3 | 11.1% | 2.6% |
| 7 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 92.1 | 81.4 | -393.3% | -21.6 | 242.1% | -14.4% |
| 8 | Tesla, Inc. | `TSLA-USDT-SWAP` | **63** | **WATCH** | 14.9 | 14.7 | 3.4% | 181.8 | 14.3% | 0.3% |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 4.1 | 4.3 | 20.8% | 13.6 | 15.4% | 5.2% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.4 | 2.4 | 58.0% | 15.3 | 38.1% | 56.1% |
| 3 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.6 | 3.4 | 72.7% | 2.6 | 22.6% | 10.8% |
| 4 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 9.8 | 10.0 | 47.1% | 18.9 | 20.8% | 0.1% |
| 5 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 5.4 | 5.8 | 16.8% | 24.3 | 21.2% | 0.9% |
| 6 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **77** | **WATCH** | 13.3 | 12.9 | 45.7% | 23.2 | 28.6% | — |
| 7 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 18.4 | 18.1 | 17.8% | 28.7 | 83.6% | 0.9% |
| 8 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **77** | **WATCH** | 14.9 | 14.7 | 18.0% | 20.2 | 80.1% | 1.0% |
| 9 | Applied Materials, Inc. | `AMAT-USDT-SWAP` | **75** | **WATCH** | 7.3 | 7.2 | 32.9% | 12.8 | 20.7% | 1.0% |
| 10 | Broadcom Inc. | `AVGO-USDT-SWAP` | **75** | **WATCH** | 18.0 | 18.2 | 51.7% | 13.0 | 56.5% | 1.7% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Applied Optoelectronics, Inc. | `AAOI` | 34.40 | 97.00 | **182.0%** | 6 | USD |
| 2 | Hyperliquid Strategies Inc | `PURR` | 8.01 | 22.50 | **180.9%** | 4 | USD |
| 3 | Sandisk Corporation | `SNDK` | 91.85 | 220.45 | **140.0%** | 24 | USD |
| 4 | SamsungElec | `SAMSUNG` | 179900.00 | 422388.88 | **134.8%** | 36 | KRW |
| 5 | SK hynix | `SKHYNIX` | 1188000.00 | 2719844.80 | **128.9%** | 39 | KRW |
| 6 | Nebius Group N.V. | `NBIS` | 99.37 | 218.27 | **119.7%** | 22 | USD |
| 7 | AXT Inc | `AXT` | 40.70 | 82.77 | **103.4%** | 7 | USD |
| 8 | Credo Technology Group Holding  | `CRDO` | 100.83 | 197.01 | **95.4%** | 21 | USD |
| 9 | CoreWeave, Inc. | `CRWV` | 54.86 | 105.49 | **92.3%** | 41 | USD |
| 10 | Circle Internet Group, Inc. | `CRCL` | 46.18 | 88.34 | **91.3%** | 26 | USD |
| 11 | Coinbase Global, Inc. | `COIN` | 96.83 | 172.36 | **78.0%** | 35 | USD |
| 12 | Applied Materials, Inc. | `AMAT` | 317.75 | 539.69 | **69.8%** | 35 | USD |
| 13 | Oracle Corporation | `ORCL` | 120.98 | 204.25 | **68.8%** | 41 | USD |
| 14 | Taiwan Semiconductor Manufactur | `TSM` | 358.04 | 592.09 | **65.4%** | 20 | USD |
| 15 | Super Micro Computer, Inc. | `SMCI` | 26.45 | 43.60 | **64.8%** | 15 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 245.66 | 169.89 | **-30.8%** | 19 | USD |
| 2 | Fluence Energy, Inc. | `FLNC` | 6.61 | 6.46 | **-2.2%** | 20 | USD |
| 3 | Applovin Corporation | `APP` | 496.16 | 490.69 | **-1.1%** | 34 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 4.1 | 4.3 | 20.8% | 13.6 | 26.2% | 15.4% | 5.2% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 46.6 | 38.7 | -27.6% | 853.9 | 77.7% | 36.5% | -0.5% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 39.4 | 39.0 | -80.8% | -58.6 | 39.9% | 12.2% | -0.6% | **0** | **94 WATCH** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.4 | 2.4 | 58.0% | 15.3 | 33.8% | 38.1% | 56.1% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 120.7 | 94.8 | -984.3% | -8.4 | 35.9% | 738.8% | -13.1% | **0** | **86 CORE** |
| Sandisk Corporation | `SNDK` | 3.6 | 3.4 | 72.7% | 2.6 | 24.9% | 22.6% | 10.8% | **82 CORE** | **10** |
| Cerebras Systems Inc. | `CBRS` | 45.5 | 37.6 | -99.3% | 75.7 | 589.0% | 213.4% | — | **0** | **82 WATCH** |
| IonQ, Inc. | `IONQ` | 44.1 | 38.9 | -306.3% | -25.1 | -40.1% | 71.5% | -0.7% | **0** | **82 WATCH** |
| Okta, Inc. | `OKTA` | 12.4 | 11.7 | 10.0% | 50.3 | 11.8% | 11.1% | 2.6% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 92.1 | 81.4 | -393.3% | -21.6 | 21.6% | 242.1% | -14.4% | **0** | **80 WATCH** |
| Marvell Technology, Inc. | `MRVL` | 14.9 | 14.7 | 18.0% | 20.2 | 99.5% | 80.1% | 1.0% | **77 WATCH** | **13** |
| Corning Incorporated | `GLW` | 5.4 | 5.8 | 16.8% | 24.3 | 34.7% | 21.2% | 0.9% | **77 WATCH** | **13** |
| Advanced Micro Devices, Inc. | `AMD` | 18.4 | 18.1 | 17.8% | 28.7 | 118.2% | 83.6% | 0.9% | **77 WATCH** | **13** |
| Robinhood Markets, Inc. | `HOOD` | 13.3 | 12.9 | 45.7% | 23.2 | 39.7% | 28.6% | — | **77 WATCH** | **0** |
| Microsoft Corporation | `MSFT` | 9.8 | 10.0 | 47.1% | 18.9 | 20.9% | 20.8% | 0.1% | **77 WATCH** | **3** |
| Broadcom Inc. | `AVGO` | 18.0 | 18.2 | 51.7% | 13.0 | 56.0% | 56.5% | 1.7% | **75 WATCH** | **28** |
| Applied Materials, Inc. | `AMAT` | 7.3 | 7.2 | 32.9% | 12.8 | 27.9% | 20.7% | 1.0% | **75 WATCH** | **18** |
| NVIDIA Corporation | `NVDA` | 9.4 | 9.3 | 66.1% | 8.5 | 72.3% | 71.5% | 2.3% | **75 WATCH** | **18** |
| Credo Technology Group Holding  | `CRDO` | 10.2 | 9.8 | 30.6% | 10.2 | 56.5% | 57.8% | 1.8% | **75 WATCH** | **18** |
| Western Digital Corporation | `WDC` | 9.5 | 9.4 | 40.9% | 9.2 | 60.8% | 39.0% | 2.0% | **75 WATCH** | **18** |
| AXT Inc | `AXT` | 15.6 | 13.3 | 19.6% | 16.0 | 116.3% | 111.5% | 0.7% | **75 WATCH** | **28** |
| Oracle Corporation | `ORCL` | 4.9 | 6.9 | 35.3% | 11.1 | 32.5% | 45.0% | -14.2% | **70 WATCH** | **10** |
| XIAOMI-W | `XIAOMI` | 1.5 | 1.3 | 3.3% | 17.4 | 38.7% | 15.7% | -5.7% | **70 WATCH** | **10** |
| Applovin Corporation | `APP` | 21.6 | 21.6 | 77.8% | 23.6 | 27.8% | 26.2% | 2.3% | **67 WATCH** | **18** |
| Micron Technology, Inc. | `MU` | 4.9 | 4.6 | 79.7% | 3.9 | 14.3% | 13.0% | 5.2% | **65 WATCH** | **30** |
| Tesla, Inc. | `TSLA` | 14.9 | 14.7 | 3.4% | 181.8 | 24.8% | 14.3% | 0.3% | **22** | **63 WATCH** |
| Coherent Corp. | `COHR` | 7.1 | 7.5 | 14.1% | 18.0 | 52.4% | 39.5% | -3.0% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 10.4 | 10.5 | 33.0% | 32.3 | 12.4% | 8.1% | 2.1% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 7.8 | 8.4 | 32.2% | 26.3 | 5.3% | -3.3% | 1.1% | **0** | **58** |
| Netflix, Inc. | `NFLX` | 5.2 | 5.4 | 31.3% | 16.8 | 4.8% | 10.6% | 9.8% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.6 | 0.5 | -14.8% | -288.6 | 96.4% | 23.2% | -37.2% | **0** | **50** |
| Meta Platforms, Inc. | `META` | 7.6 | 7.8 | 37.8% | 20.3 | 16.3% | 22.0% | 0.9% | **49** | **38** |
| Palantir Technologies Inc. | `PLTR` | 68.4 | 67.0 | 45.6% | 81.4 | 50.3% | 55.0% | 0.5% | **33** | **48** |
| Bloom Energy Corporation | `BE` | 16.3 | 16.4 | 14.3% | 39.1 | 64.8% | 59.8% | -0.0% | **45** | **35** |
| Dell Technologies Inc. | `DELL` | 1.2 | 1.4 | 11.3% | 10.2 | 8.0% | 21.8% | 2.3% | **45** | **38** |
| Adobe Inc. | `ADBE` | 3.0 | 3.0 | 35.4% | 6.6 | 9.9% | 5.0% | — | **45** | **30** |
| SamsungElec | `SAMSUNG` | 2.0 | 1.7 | 46.1% | 2.4 | 58.8% | 38.4% | 10.1% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.4 | 8.3% | 3.8 | 6.5% | 11.3% | -47.0% | **35** | **45** |
| Arm Holdings plc | `ARM` | 38.6 | 38.0 | 17.0% | 63.7 | 36.7% | 37.3% | 0.5% | **43** | **33** |
| Lumentum Holdings Inc. | `LITE` | 16.7 | 16.5 | 23.4% | 17.2 | 60.2% | 58.6% | 0.2% | **10** | **43** |
| Coinbase Global, Inc. | `COIN` | 4.7 | 4.4 | 0.1% | 38.9 | 921.9% | 23.5% | 14.4% | **40** | **5** |
| Nebius Group N.V. | `NBIS` | 13.3 | 17.3 | -18.7% | -34.2 | -6713.0% | 284.0% | -70.1% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 3.1 | 9.4 | -0.5% | -33.8 | 30.1% | 107.4% | -63.6% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 3.2 | 6.6 | -6.3% | 15.8 | 174.5% | 5.9% | -3.9% | **0** | **40** |
| IREN LIMITED | `IREN` | 8.2 | 17.9 | -72.9% | 30.0 | 113.0% | 211.3% | — | **0** | **35** |
| SK hynix | `SKHYNIX` | 3.1 | 2.9 | 74.5% | 2.2 | 47.7% | 57.8% | — | **30** | **5** |
| SK hynix | `SKHY` | 3.1 | 2.9 | 74.5% | 2.2 | 47.7% | 57.8% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.6 | 7.4 | 33.3% | 18.8 | -23.6% | 27.9% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.7 | 3.9 | 13.1% | 24.7 | -16.4% | 15.9% | -1.2% | **0** | **30** |
| Intel Corporation | `INTC` | 5.3 | 5.5 | 10.3% | 33.0 | 20.8% | 12.0% | 0.3% | **5** | **28** |
| BitMine Immersion Technologies, | `BMNR` | 63.9 | 61.7 | -216.3% | 13.5 | 137.9% | 197.6% | -1.3% | **25** | **10** |
| Strategy Inc | `MSTR` | 51.0 | 77.6 | -1100.1% | 3.4 | 209.9% | 3.1% | -12.8% | **25** | **25** |
| Applied Optoelectronics, Inc. | `AAOI` | 4.2 | 3.8 | -6.8% | 9.8 | 398.5% | 137.8% | -41.9% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 102.2 | 90.5 | 6252.0% | 39.1 | -79.8% | 22.8% | — | **0** | **25** |
| Circle Internet Group, Inc. | `CRCL` | 3.9 | 3.4 | 11.3% | 37.4 | -1.6% | 21.2% | 2.2% | **5** | **23** |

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
