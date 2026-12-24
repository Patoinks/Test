# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-24 14:54 UTC  
**Availability scope:** user-confirmed OKX EEA Stock Futures / X-Perp  
**OKX stock/ETF markets in configured universe:** 72  
**Public companies analysed:** 55  
**SHORT CORE:** 4  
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
| 1 | Marvell Technology, Inc. | MRVL | -0.8% | -7.6% | -4.2% | 90 | +3 | **93** | **CORE** | yes |
| 2 | Taiwan Semiconductor Manufactur | TSM | 0.7% | -1.3% | -0.3% | 88 | +0 | **88** | **CORE** | yes |
| 3 | Credo Technology Group Holding  | CRDO | -1.4% | -10.7% | -6.1% | 82 | +5 | **87** | **CORE** | yes |
| 4 | QUALCOMM Incorporated | QCOM | 0.5% | -1.8% | -0.6% | 85 | +1 | **86** | **CORE** | yes |
| 5 | Advanced Micro Devices, Inc. | AMD | 0.6% | -3.2% | -1.3% | 84 | +1 | **85** | **CORE** | yes |
| 6 | AXT Inc | AXT | 0.7% | -4.5% | -1.9% | 82 | +2 | **84** | **CORE** | yes |
| 7 | Sandisk Corporation | SNDK | 3.8% | -6.1% | -1.2% | 82 | +1 | **83** | **CORE** | yes |
| 8 | Corning Incorporated | GLW | -0.8% | -3.4% | -2.1% | 80 | +2 | **82** | **CORE** | yes |
| 9 | Broadcom Inc. | AVGO | -0.1% | 2.6% | 1.2% | 82 | -1 | **81** | **CORE** | yes |
| 10 | Applied Materials, Inc. | AMAT | -0.1% | -7.6% | -3.9% | 76 | +3 | **79** | **CORE** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Rocket Lab Corporation | RKLB | -0.8% | 0.3% | -0.3% | 100 | +0 | **100** | **CORE** | yes |
| 2 | Moderna, Inc. | MRNA | -1.9% | 2.2% | 0.1% | 97 | +0 | **97** | **CORE** | yes |
| 3 | USA Rare Earth, Inc. | USAR | -4.0% | 12.8% | 4.4% | 86 | +4 | **90** | **CORE** | yes |
| 4 | AST SpaceMobile, Inc. | ASTS | -0.8% | 9.2% | 4.2% | 80 | +3 | **83** | **CORE** | yes |
| 5 | Cerebras Systems Inc. | CBRS | 1.6% | -6.4% | -2.4% | 82 | -2 | **80** | **CORE** | yes |
| 6 | IonQ, Inc. | IONQ | -0.4% | -5.9% | -3.1% | 79 | -3 | **76** | **CORE** | yes |
| 7 | Okta, Inc. | OKTA | 1.1% | 9.8% | 5.4% | 61 | +4 | **65** | **WATCH** | yes |

## Combined model — LONG

Weighted score: **70% fundamental + 30% P/E trend**.

| Rank | Company | OKX | Fundamental LONG | P/E trend LONG | Combined | Signal |
|---:|---|---|---:|---:|---:|---|
| 1 | Marvell Technology, Inc. | `MRVL` | 85 | 100 | **90** | **CORE** |
| 2 | Taiwan Semiconductor Manufactur | `TSM` | 90 | 85 | **88** | **CORE** |
| 3 | QUALCOMM Incorporated | `QCOM` | 100 | 50 | **85** | **CORE** |
| 4 | Advanced Micro Devices, Inc. | `AMD` | 77 | 100 | **84** | **CORE** |
| 5 | Sandisk Corporation | `SNDK` | 82 | 82 | **82** | **CORE** |
| 6 | Credo Technology Group Holding  | `CRDO` | 75 | 100 | **82** | **CORE** |
| 7 | AXT Inc | `AXT` | 75 | 100 | **82** | **CORE** |
| 8 | Broadcom Inc. | `AVGO` | 75 | 100 | **82** | **CORE** |
| 9 | Corning Incorporated | `GLW` | 77 | 86 | **80** | **CORE** |
| 10 | Robinhood Markets, Inc. | `HOOD` | 77 | 86 | **80** | **CORE** |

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
| 7 | Okta, Inc. | `OKTA` | 80 | 18 | **61** | **WATCH** |

## P/E Compression + Growth — LONG

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | LONG score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Marvell Technology, Inc. | `MRVL` | 102.0 | 18.9 | -81.5% | 99.5% | 80.1% | accelerating | **100** | **CORE** |
| 2 | Credo Technology Group Holding  | `CRDO` | 30.1 | 9.7 | -67.8% | 56.5% | 57.8% | decelerating | **100** | **CORE** |
| 3 | Advanced Micro Devices, Inc. | `AMD` | 104.9 | 27.9 | -73.4% | 118.1% | 83.7% | accelerating | **100** | **CORE** |
| 4 | AXT Inc | `AXT` | 75.2 | 14.5 | -80.8% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 5 | Broadcom Inc. | `AVGO` | 42.9 | 13.0 | -69.8% | 56.0% | 56.5% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 53.8 | 16.5 | -69.4% | 52.4% | 39.5% | decelerating | **100** | **CORE** |
| 7 | Oracle Corporation | `ORCL` | 20.6 | 11.1 | -46.1% | 32.5% | 45.0% | accelerating | **95** | **CORE** |
| 8 | Arm Holdings plc | `ARM` | 214.3 | 60.3 | -71.9% | 36.7% | 37.3% | accelerating | **95** | **CORE** |
| 9 | Bloom Energy Corporation | `BE` | 133.7 | 40.2 | -69.9% | 64.8% | 60.4% | decelerating | **92** | **CORE** |
| 10 | NVIDIA Corporation | `NVDA` | 15.3 | 8.6 | -44.0% | 72.3% | 71.7% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.7 | 41.9 | 1036.6% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Circle Internet Group, Inc. | `CRCL` | 28.8 | 38.7 | 34.6% | -2.8% | 21.2% | accelerating | **60** | **WATCH** |
| 3 | Alphabet Inc. | `GOOGL` | 15.1 | 18.9 | 25.5% | -23.6% | 27.9% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 43.4 | 36.0 | -27.6% | 795.2 | 36.4% | -0.6% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **97** | **CORE** | 39.6 | 40.0 | -80.8% | -59.0 | 12.2% | -0.6% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 129.7 | 109.2 | -984.3% | -9.0 | 738.8% | -12.2% |
| 4 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **82** | **WATCH** | 42.6 | 34.1 | -99.3% | 70.6 | 213.4% | — |
| 5 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 12.9 | 12.1 | 10.0% | 52.4 | 11.1% | 2.5% |
| 6 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 79.5 | 72.4 | -393.3% | -18.7 | 242.1% | -16.7% |
| 7 | IonQ, Inc. | `IONQ-USDT-SWAP` | **79** | **WATCH** | 37.8 | 33.2 | -306.3% | -21.6 | 71.5% | -0.8% |
| 8 | Hyperliquid Strategies Inc | `PURR-USDT-SWAP` | **25** | **WATCH** | 109.6 | 95.1 | 6252.0% | 41.9 | 22.8% | — |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 4.1 | 4.3 | 20.8% | 13.6 | 15.4% | 5.2% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.4 | 2.3 | 58.0% | 15.0 | 38.1% | 57.1% |
| 3 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **85** | **WATCH** | 13.9 | 13.9 | 18.0% | 18.9 | 80.1% | 1.1% |
| 4 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.6 | 3.3 | 72.7% | 2.6 | 22.6% | 10.9% |
| 5 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 9.9 | 10.1 | 47.1% | 19.1 | 20.8% | 0.1% |
| 6 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 5.3 | 5.7 | 16.8% | 23.8 | 21.2% | 0.9% |
| 7 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **77** | **WATCH** | 13.5 | 13.0 | 45.7% | 24.0 | 28.5% | — |
| 8 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 17.9 | 17.5 | 17.8% | 27.9 | 83.7% | 0.9% |
| 9 | Applied Materials, Inc. | `AMAT-USDT-SWAP` | **75** | **WATCH** | 6.9 | 6.8 | 32.9% | 12.2 | 20.7% | 1.0% |
| 10 | Broadcom Inc. | `AVGO-USDT-SWAP` | **75** | **WATCH** | 17.9 | 18.2 | 51.7% | 13.0 | 56.5% | 1.7% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 8.59 | 22.50 | **162.0%** | 4 | USD |
| 2 | Sandisk Corporation | `SNDK` | 90.64 | 220.45 | **143.2%** | 24 | USD |
| 3 | SK hynix | `SKHYNIX` | 1178000.00 | 2719844.80 | **130.9%** | 39 | KRW |
| 4 | SamsungElec | `SAMSUNG` | 183700.00 | 422388.88 | **129.9%** | 36 | KRW |
| 5 | Nebius Group N.V. | `NBIS` | 96.61 | 218.27 | **125.9%** | 22 | USD |
| 6 | AXT Inc | `AXT` | 36.84 | 82.77 | **124.7%** | 7 | USD |
| 7 | Credo Technology Group Holding  | `CRDO` | 95.64 | 197.01 | **106.0%** | 21 | USD |
| 8 | AST SpaceMobile, Inc. | `ASTS` | 28.34 | 53.32 | **88.1%** | 13 | USD |
| 9 | CoreWeave, Inc. | `CRWV` | 56.83 | 105.68 | **86.0%** | 41 | USD |
| 10 | Circle Internet Group, Inc. | `CRCL` | 47.76 | 86.80 | **81.8%** | 26 | USD |
| 11 | Applied Materials, Inc. | `AMAT` | 301.68 | 539.69 | **78.9%** | 35 | USD |
| 12 | IonQ, Inc. | `IONQ` | 31.10 | 53.46 | **71.9%** | 15 | USD |
| 13 | Coinbase Global, Inc. | `COIN` | 100.68 | 172.36 | **71.2%** | 35 | USD |
| 14 | Oracle Corporation | `ORCL` | 120.66 | 204.25 | **69.3%** | 41 | USD |
| 15 | Taiwan Semiconductor Manufactur | `TSM` | 352.31 | 592.09 | **68.1%** | 20 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 247.28 | 169.89 | **-31.3%** | 19 | USD |
| 2 | Applovin Corporation | `APP` | 504.64 | 491.28 | **-2.6%** | 34 | USD |
| 3 | Okta, Inc. | `OKTA` | 233.54 | 227.57 | **-2.6%** | 42 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 4.1 | 4.3 | 20.8% | 13.6 | 26.3% | 15.4% | 5.2% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 43.4 | 36.0 | -27.6% | 795.2 | 77.3% | 36.4% | -0.6% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 39.6 | 40.0 | -80.8% | -59.0 | 39.9% | 12.2% | -0.6% | **0** | **97 CORE** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.4 | 2.3 | 58.0% | 15.0 | 33.8% | 38.1% | 57.1% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 129.7 | 109.2 | -984.3% | -9.0 | 35.9% | 738.8% | -12.2% | **0** | **86 CORE** |
| Marvell Technology, Inc. | `MRVL` | 13.9 | 13.9 | 18.0% | 18.9 | 99.5% | 80.1% | 1.1% | **85 WATCH** | **13** |
| Sandisk Corporation | `SNDK` | 3.6 | 3.3 | 72.7% | 2.6 | 24.9% | 22.6% | 10.9% | **82 CORE** | **10** |
| Cerebras Systems Inc. | `CBRS` | 42.6 | 34.1 | -99.3% | 70.6 | 589.0% | 213.4% | — | **0** | **82 WATCH** |
| Okta, Inc. | `OKTA` | 12.9 | 12.1 | 10.0% | 52.4 | 11.8% | 11.1% | 2.5% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 79.5 | 72.4 | -393.3% | -18.7 | 21.6% | 242.1% | -16.7% | **0** | **80 WATCH** |
| IonQ, Inc. | `IONQ` | 37.8 | 33.2 | -306.3% | -21.6 | -40.1% | 71.5% | -0.8% | **0** | **79 WATCH** |
| Advanced Micro Devices, Inc. | `AMD` | 17.9 | 17.5 | 17.8% | 27.9 | 118.1% | 83.7% | 0.9% | **77 WATCH** | **13** |
| Corning Incorporated | `GLW` | 5.3 | 5.7 | 16.8% | 23.8 | 34.7% | 21.2% | 0.9% | **77 WATCH** | **13** |
| Robinhood Markets, Inc. | `HOOD` | 13.5 | 13.0 | 45.7% | 24.0 | 39.6% | 28.5% | — | **77 WATCH** | **0** |
| Microsoft Corporation | `MSFT` | 9.9 | 10.1 | 47.1% | 19.1 | 20.9% | 20.8% | 0.1% | **77 WATCH** | **3** |
| Credo Technology Group Holding  | `CRDO` | 9.7 | 9.4 | 30.6% | 9.7 | 56.5% | 57.8% | 1.9% | **75 WATCH** | **18** |
| AXT Inc | `AXT` | 14.2 | 11.7 | 19.6% | 14.5 | 116.3% | 111.5% | 0.8% | **75 WATCH** | **28** |
| Broadcom Inc. | `AVGO` | 17.9 | 18.2 | 51.7% | 13.0 | 56.0% | 56.5% | 1.7% | **75 WATCH** | **28** |
| Applied Materials, Inc. | `AMAT` | 6.9 | 6.8 | 32.9% | 12.2 | 27.9% | 20.7% | 1.0% | **75 WATCH** | **18** |
| NVIDIA Corporation | `NVDA` | 9.5 | 9.2 | 66.1% | 8.6 | 72.3% | 71.7% | 2.3% | **75 WATCH** | **18** |
| Western Digital Corporation | `WDC` | 9.4 | 9.3 | 40.9% | 9.2 | 60.8% | 39.0% | 2.0% | **75 WATCH** | **18** |
| Oracle Corporation | `ORCL` | 4.9 | 6.8 | 35.3% | 11.1 | 32.5% | 45.0% | -14.2% | **70 WATCH** | **10** |
| XIAOMI-W | `XIAOMI` | 1.5 | 1.3 | 3.3% | 17.7 | 38.7% | 15.7% | -5.6% | **70 WATCH** | **10** |
| Applovin Corporation | `APP` | 22.0 | 21.7 | 77.8% | 23.3 | 27.8% | 26.5% | 2.2% | **67 WATCH** | **18** |
| Micron Technology, Inc. | `MU` | 4.8 | 4.4 | 79.7% | 3.8 | 14.2% | 13.4% | 5.4% | **65 WATCH** | **30** |
| Tesla, Inc. | `TSLA` | 15.1 | 14.8 | 3.4% | 183.1 | 25.1% | 14.5% | 0.3% | **30** | **63** |
| Coherent Corp. | `COHR` | 6.5 | 6.9 | 14.1% | 16.5 | 52.4% | 39.5% | -3.3% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 10.4 | 10.5 | 33.0% | 32.5 | 12.4% | 8.1% | 2.1% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 7.9 | 8.4 | 32.2% | 26.5 | 5.3% | -3.4% | 1.1% | **0** | **58** |
| Bloom Energy Corporation | `BE` | 16.7 | 16.9 | 14.3% | 40.2 | 64.8% | 60.4% | -0.0% | **40** | **55** |
| Netflix, Inc. | `NFLX` | 5.4 | 5.5 | 31.3% | 17.3 | 4.8% | 10.6% | 9.5% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.5 | 0.5 | -14.8% | -275.3 | 96.4% | 23.2% | -39.0% | **0** | **50** |
| Meta Platforms, Inc. | `META` | 7.8 | 7.9 | 37.8% | 20.8 | 16.2% | 22.0% | 0.9% | **49** | **38** |
| Palantir Technologies Inc. | `PLTR` | 69.2 | 67.3 | 45.6% | 82.3 | 50.4% | 55.1% | 0.5% | **33** | **48** |
| Dell Technologies Inc. | `DELL` | 1.3 | 1.4 | 11.3% | 10.6 | 8.0% | 21.8% | 2.2% | **45** | **38** |
| Adobe Inc. | `ADBE` | 3.1 | 3.0 | 35.4% | 6.8 | 9.9% | 5.0% | — | **45** | **30** |
| SamsungElec | `SAMSUNG` | 2.0 | 1.7 | 46.1% | 2.4 | 58.8% | 38.4% | 9.9% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.5 | 8.3% | 4.0 | 7.0% | 11.7% | -44.5% | **35** | **45** |
| Arm Holdings plc | `ARM` | 36.5 | 36.2 | 17.0% | 60.3 | 36.7% | 37.3% | 0.6% | **43** | **33** |
| Lumentum Holdings Inc. | `LITE` | 15.6 | 15.5 | 23.4% | 16.0 | 60.2% | 58.9% | 0.2% | **10** | **43** |
| Nebius Group N.V. | `NBIS` | 12.9 | 16.7 | -18.7% | -33.2 | -6713.0% | 288.1% | -72.1% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 3.2 | 9.4 | -0.5% | -35.0 | 29.7% | 107.3% | -61.4% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 3.1 | 6.6 | -6.3% | 15.3 | 174.5% | 5.9% | -4.0% | **0** | **40** |
| Coinbase Global, Inc. | `COIN` | 4.9 | 4.4 | 0.1% | 40.4 | 872.3% | 22.0% | 13.8% | **35** | **25** |
| IREN LIMITED | `IREN` | 8.0 | 17.4 | -72.9% | 29.0 | 113.0% | 211.3% | — | **0** | **35** |
| SK hynix | `SKHYNIX` | 3.1 | 2.8 | 74.5% | 2.2 | 47.7% | 57.8% | — | **30** | **5** |
| SK hynix | `SKHY` | 3.1 | 2.8 | 74.5% | 2.2 | 47.7% | 57.8% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.6 | 7.3 | 33.3% | 18.9 | -23.6% | 27.9% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.7 | 3.9 | 13.1% | 25.1 | -16.4% | 15.9% | -1.2% | **0** | **30** |
| Intel Corporation | `INTC` | 5.1 | 5.4 | 10.3% | 32.3 | 20.8% | 12.0% | 0.3% | **5** | **28** |
| Strategy Inc | `MSTR` | 56.4 | 80.5 | -1100.1% | 3.7 | 209.9% | 3.1% | -11.6% | **25** | **25** |
| BitMine Immersion Technologies, | `BMNR` | 68.1 | 64.3 | -216.3% | 14.4 | 137.9% | 197.6% | -1.2% | **25** | **10** |
| Applied Optoelectronics, Inc. | `AAOI` | 3.9 | 3.6 | -6.8% | 9.2 | 398.5% | 137.8% | -44.7% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 109.6 | 95.1 | 6252.0% | 41.9 | -79.8% | 22.8% | — | **0** | **25 WATCH** |
| Circle Internet Group, Inc. | `CRCL` | 4.0 | 3.4 | 11.3% | 38.7 | -2.8% | 21.2% | 2.1% | **5** | **23** |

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
