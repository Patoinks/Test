# OKX Long / Short Fundamental Scanner

Hourly scanner restricted to public companies exposed by the **OKX EEA TradFi / Stock Perpetual API universe**.

**Last scan:** 2026-12-24 06:19 UTC  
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
| 1 | Marvell Technology, Inc. | MRVL | -0.0% | -6.9% | -3.4% | 90 | +3 | **93** | **CORE** | yes |
| 2 | Taiwan Semiconductor Manufactur | TSM | -0.0% | -2.0% | -1.0% | 88 | +1 | **89** | **CORE** | yes |
| 3 | QUALCOMM Incorporated | QCOM | -0.0% | -2.3% | -1.1% | 85 | +1 | **86** | **CORE** | yes |
| 4 | Advanced Micro Devices, Inc. | AMD | 0.0% | -3.9% | -1.9% | 84 | +2 | **86** | **CORE** | yes |
| 5 | Sandisk Corporation | SNDK | 1.1% | -9.6% | -4.2% | 82 | +3 | **85** | **CORE** | yes |
| 6 | Credo Technology Group Holding  | CRDO | 3.9% | -9.5% | -2.8% | 82 | +2 | **84** | **CORE** | yes |
| 7 | AXT Inc | AXT | 0.0% | -5.1% | -2.5% | 82 | +2 | **84** | **CORE** | yes |
| 8 | Applied Materials, Inc. | AMAT | 0.0% | -7.5% | -3.7% | 80 | +3 | **83** | **CORE** | yes |
| 9 | Western Digital Corporation | WDC | 0.0% | -4.6% | -2.3% | 80 | +2 | **82** | **CORE** | yes |
| 10 | Broadcom Inc. | AVGO | 0.0% | 2.7% | 1.4% | 82 | -1 | **81** | **CORE** | yes |

## Final model + Price Timing — SHORT

| Rank | Company | OKX | 24h | 7d | 50/50 move | Base SHORT | Timing adj. | Final | Signal | Prev. SHORT? |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Moderna, Inc. | MRNA | 1.1% | 4.2% | 2.6% | 100 | +2 | **100** | **CORE** | yes |
| 2 | Rocket Lab Corporation | RKLB | 2.1% | 1.1% | 1.6% | 100 | +1 | **100** | **CORE** | yes |
| 3 | USA Rare Earth, Inc. | USAR | 4.3% | 17.6% | 10.9% | 86 | +9 | **95** | **CORE** | yes |
| 4 | AST SpaceMobile, Inc. | ASTS | -5.2% | 10.0% | 2.4% | 80 | +2 | **82** | **CORE** | yes |
| 5 | Cerebras Systems Inc. | CBRS | 1.9% | -7.9% | -3.0% | 82 | -2 | **80** | **CORE** | yes |
| 6 | IonQ, Inc. | IONQ | -4.6% | -5.6% | -5.1% | 79 | -4 | **75** | **CORE** | yes |
| 7 | Okta, Inc. | OKTA | 2.3% | 8.6% | 5.4% | 61 | +4 | **65** | **WATCH** | yes |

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
| 2 | Moderna, Inc. | `MRNA` | 100 | 0 | **100** | **CORE** |
| 3 | USA Rare Earth, Inc. | `USAR` | 86 | 0 | **86** | **CORE** |
| 4 | Cerebras Systems Inc. | `CBRS` | 82 | 0 | **82** | **WATCH** |
| 5 | AST SpaceMobile, Inc. | `ASTS` | 80 | 0 | **80** | **WATCH** |
| 6 | IonQ, Inc. | `IONQ` | 79 | 0 | **79** | **WATCH** |
| 7 | Okta, Inc. | `OKTA` | 80 | 18 | **61** | **WATCH** |

## P/E Compression + Growth — LONG

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | LONG score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Marvell Technology, Inc. | `MRVL` | 103.5 | 19.0 | -81.7% | 99.5% | 80.1% | accelerating | **100** | **CORE** |
| 2 | Advanced Micro Devices, Inc. | `AMD` | 104.2 | 27.6 | -73.5% | 118.1% | 83.7% | accelerating | **100** | **CORE** |
| 3 | AXT Inc | `AXT` | 79.6 | 14.4 | -81.9% | 116.3% | 111.5% | decelerating | **100** | **CORE** |
| 4 | Credo Technology Group Holding  | `CRDO` | 31.7 | 9.8 | -69.0% | 56.5% | 57.8% | decelerating | **100** | **CORE** |
| 5 | Broadcom Inc. | `AVGO` | 42.9 | 13.0 | -69.8% | 56.0% | 56.5% | decelerating | **100** | **CORE** |
| 6 | Coherent Corp. | `COHR` | 57.0 | 16.6 | -70.9% | 52.4% | 39.5% | decelerating | **100** | **CORE** |
| 7 | Oracle Corporation | `ORCL` | 20.1 | 10.8 | -46.0% | 32.5% | 45.0% | accelerating | **95** | **CORE** |
| 8 | Arm Holdings plc | `ARM` | 215.6 | 60.6 | -71.9% | 36.7% | 37.3% | accelerating | **95** | **CORE** |
| 9 | Bloom Energy Corporation | `BE` | 134.3 | 40.4 | -69.9% | 64.8% | 60.4% | decelerating | **92** | **CORE** |
| 10 | Applied Materials, Inc. | `AMAT` | 25.4 | 12.2 | -52.0% | 27.9% | 20.7% | decelerating | **90** | **CORE** |

## P/E Expansion + Weakening — SHORT

| Rank | Company | OKX | Trail P/E | Fwd P/E | P/E change | EPS +1y | Rev +1y | Rev trend | SHORT score | Signal |
|---:|---|---|---:|---:|---:|---:|---:|---|---:|---|
| 1 | Hyperliquid Strategies Inc | `PURR` | 3.4 | 40.8 | 1090.2% | -79.8% | 22.8% | decelerating | **80** | **CORE** |
| 2 | Alphabet Inc. | `GOOGL` | 15.1 | 18.7 | 23.7% | -23.6% | 27.9% | accelerating | **50** | **WATCH** |

## Top SHORT candidates

| Rank | Company | OKX market | SHORT score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Rocket Lab Corporation | `RKLB-USDT-SWAP` | **100** | **CORE** | 43.8 | 36.0 | -27.6% | 801.8 | 36.4% | -0.6% |
| 2 | Moderna, Inc. | `MRNA-USDT-SWAP` | **100** | **CORE** | 40.4 | 40.0 | -80.8% | -62.2 | 12.2% | -0.6% |
| 3 | USA Rare Earth, Inc. | `USAR-USDT-SWAP` | **86** | **CORE** | 135.1 | 109.2 | -984.3% | -27.7 | 738.8% | -11.7% |
| 4 | Cerebras Systems Inc. | `CBRS-USDT-SWAP` | **82** | **WATCH** | 41.9 | 34.1 | -99.3% | 69.5 | 213.4% | — |
| 5 | Okta, Inc. | `OKTA-USDT-SWAP` | **80** | **CORE** | 12.8 | 12.1 | 10.0% | 52.7 | 11.1% | 2.6% |
| 6 | AST SpaceMobile, Inc. | `ASTS-USDT-SWAP` | **80** | **WATCH** | 80.1 | 72.4 | -393.3% | -18.8 | 242.1% | -16.5% |
| 7 | IonQ, Inc. | `IONQ-USDT-SWAP` | **79** | **WATCH** | 38.0 | 33.2 | -306.3% | -21.7 | 71.5% | -0.8% |
| 8 | Hyperliquid Strategies Inc | `PURR-USDT-SWAP` | **25** | **WATCH** | 106.8 | 95.1 | 6252.0% | 40.8 | 22.8% | — |

## Top LONG candidates

| Rank | Company | OKX market | LONG score | Signal | P/S | EV/S | Op margin | Fwd P/E | Rev +1y | FCF yield |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | QUALCOMM Incorporated | `QCOM-USDT-SWAP` | **100** | **CORE** | 4.1 | 4.3 | 20.8% | 13.5 | 15.4% | 5.2% |
| 2 | Taiwan Semiconductor Manufactur | `TSM-USDT-SWAP` | **90** | **CORE** | 0.4 | 2.3 | 58.0% | 14.9 | 38.1% | 57.5% |
| 3 | Marvell Technology, Inc. | `MRVL-USDT-SWAP` | **85** | **WATCH** | 14.1 | 13.9 | 18.0% | 19.0 | 80.1% | 1.1% |
| 4 | Sandisk Corporation | `SNDK-USDT-SWAP` | **82** | **CORE** | 3.4 | 3.3 | 72.7% | 2.5 | 22.6% | 11.3% |
| 5 | Microsoft Corporation | `MSFT-USDT-SWAP` | **77** | **WATCH** | 9.9 | 10.1 | 47.1% | 19.0 | 20.8% | 0.1% |
| 6 | Corning Incorporated | `GLW-USDT-SWAP` | **77** | **WATCH** | 5.3 | 5.7 | 16.8% | 24.0 | 21.2% | 0.9% |
| 7 | Robinhood Markets, Inc. | `HOOD-USDT-SWAP` | **77** | **WATCH** | 13.4 | 13.0 | 45.7% | 23.4 | 28.5% | — |
| 8 | Advanced Micro Devices, Inc. | `AMD-USDT-SWAP` | **77** | **WATCH** | 17.8 | 17.5 | 17.8% | 27.6 | 83.7% | 0.9% |
| 9 | Applied Materials, Inc. | `AMAT-USDT-SWAP` | **75** | **WATCH** | 6.9 | 6.8 | 32.9% | 12.2 | 20.7% | 1.0% |
| 10 | Broadcom Inc. | `AVGO-USDT-SWAP` | **75** | **WATCH** | 17.9 | 18.2 | 51.7% | 13.0 | 56.5% | 1.7% |

## Analyst consensus (12-month price target) — most upside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Applied Optoelectronics, Inc. | `AAOI` | 32.34 | 97.00 | **199.9%** | 6 | USD |
| 2 | Hyperliquid Strategies Inc | `PURR` | 8.37 | 22.50 | **168.8%** | 4 | USD |
| 3 | Sandisk Corporation | `SNDK` | 87.31 | 220.45 | **152.5%** | 24 | USD |
| 4 | SK hynix | `SKHYNIX` | 1183000.00 | 2719844.80 | **129.9%** | 39 | KRW |
| 5 | Nebius Group N.V. | `NBIS` | 95.31 | 218.27 | **129.0%** | 22 | USD |
| 6 | SamsungElec | `SAMSUNG` | 184600.00 | 422388.88 | **128.8%** | 36 | KRW |
| 7 | AXT Inc | `AXT` | 36.60 | 82.77 | **126.2%** | 7 | USD |
| 8 | Credo Technology Group Holding  | `CRDO` | 96.99 | 197.01 | **103.1%** | 21 | USD |
| 9 | CoreWeave, Inc. | `CRWV` | 55.74 | 105.68 | **89.6%** | 41 | USD |
| 10 | AST SpaceMobile, Inc. | `ASTS` | 28.56 | 53.32 | **86.7%** | 13 | USD |
| 11 | Circle Internet Group, Inc. | `CRCL` | 46.82 | 86.80 | **85.4%** | 26 | USD |
| 12 | Applied Materials, Inc. | `AMAT` | 302.12 | 539.69 | **78.6%** | 35 | USD |
| 13 | Coinbase Global, Inc. | `COIN` | 98.23 | 172.36 | **75.5%** | 35 | USD |
| 14 | Oracle Corporation | `ORCL` | 117.82 | 204.25 | **73.4%** | 41 | USD |
| 15 | IonQ, Inc. | `IONQ` | 31.21 | 53.46 | **71.3%** | 15 | USD |

## Analyst consensus (12-month price target) — most downside

| Rank | Company | OKX | Price | Analyst mean target | Gap | Analysts | Currency |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Moderna, Inc. | `MRNA` | 252.12 | 169.89 | **-32.6%** | 19 | USD |
| 2 | Okta, Inc. | `OKTA` | 231.07 | 227.57 | **-1.5%** | 42 | USD |
| 3 | Applovin Corporation | `APP` | 496.49 | 491.28 | **-1.1%** | 34 | USD |

Price/target uses the underlying Yahoo Finance share quote, not the OKX derivative. Minimum 3 analysts; unreliable price scales and missing coverage excluded. Targets are analyst opinions, not guaranteed forecasts.

## All OKX companies — our ratio + LONG/SHORT scores

| Company | OKX | P/S | EV/S | Op margin | Fwd P/E | EPS +1y | Rev +1y | FCF yield | LONG | SHORT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QUALCOMM Incorporated | `QCOM` | 4.1 | 4.3 | 20.8% | 13.5 | 26.3% | 15.4% | 5.2% | **100 CORE** | **0** |
| Rocket Lab Corporation | `RKLB` | 43.8 | 36.0 | -27.6% | 801.8 | 77.3% | 36.4% | -0.6% | **0** | **100 CORE** |
| Moderna, Inc. | `MRNA` | 40.4 | 40.0 | -80.8% | -62.2 | 39.9% | 12.2% | -0.6% | **0** | **100 CORE** |
| Taiwan Semiconductor Manufactur | `TSM` | 0.4 | 2.3 | 58.0% | 14.9 | 33.8% | 38.1% | 57.5% | **90 CORE** | **10** |
| USA Rare Earth, Inc. | `USAR` | 135.1 | 109.2 | -984.3% | -27.7 | 35.9% | 738.8% | -11.7% | **0** | **86 CORE** |
| Marvell Technology, Inc. | `MRVL` | 14.1 | 13.9 | 18.0% | 19.0 | 99.5% | 80.1% | 1.1% | **85 WATCH** | **13** |
| Sandisk Corporation | `SNDK` | 3.4 | 3.3 | 72.7% | 2.5 | 24.9% | 22.6% | 11.3% | **82 CORE** | **10** |
| Cerebras Systems Inc. | `CBRS` | 41.9 | 34.1 | -99.3% | 69.5 | 589.0% | 213.4% | — | **0** | **82 WATCH** |
| Okta, Inc. | `OKTA` | 12.8 | 12.1 | 10.0% | 52.7 | 11.8% | 11.1% | 2.6% | **8** | **80 CORE** |
| AST SpaceMobile, Inc. | `ASTS` | 80.1 | 72.4 | -393.3% | -18.8 | 21.6% | 242.1% | -16.5% | **0** | **80 WATCH** |
| IonQ, Inc. | `IONQ` | 38.0 | 33.2 | -306.3% | -21.7 | -40.1% | 71.5% | -0.8% | **0** | **79 WATCH** |
| Advanced Micro Devices, Inc. | `AMD` | 17.8 | 17.5 | 17.8% | 27.6 | 118.1% | 83.7% | 0.9% | **77 WATCH** | **13** |
| Corning Incorporated | `GLW` | 5.3 | 5.7 | 16.8% | 24.0 | 34.7% | 21.2% | 0.9% | **77 WATCH** | **13** |
| Robinhood Markets, Inc. | `HOOD` | 13.4 | 13.0 | 45.7% | 23.4 | 39.6% | 28.5% | — | **77 WATCH** | **0** |
| Microsoft Corporation | `MSFT` | 9.9 | 10.1 | 47.1% | 19.0 | 20.9% | 20.8% | 0.1% | **77 WATCH** | **3** |
| AXT Inc | `AXT` | 14.1 | 11.7 | 19.6% | 14.4 | 116.3% | 111.5% | 0.8% | **75 WATCH** | **28** |
| Credo Technology Group Holding  | `CRDO` | 9.8 | 9.4 | 30.6% | 9.8 | 56.5% | 57.8% | 1.9% | **75 WATCH** | **18** |
| Applied Materials, Inc. | `AMAT` | 6.9 | 6.8 | 32.9% | 12.2 | 27.9% | 20.7% | 1.0% | **75 WATCH** | **18** |
| Western Digital Corporation | `WDC` | 9.4 | 9.3 | 40.9% | 9.1 | 60.8% | 39.0% | 2.0% | **75 WATCH** | **18** |
| Broadcom Inc. | `AVGO` | 17.9 | 18.2 | 51.7% | 13.0 | 56.0% | 56.5% | 1.7% | **75 WATCH** | **28** |
| NVIDIA Corporation | `NVDA` | 9.3 | 9.2 | 66.1% | 8.5 | 72.3% | 71.7% | 2.3% | **75 WATCH** | **18** |
| Oracle Corporation | `ORCL` | 4.8 | 6.8 | 35.3% | 10.8 | 32.5% | 45.0% | -14.6% | **70 WATCH** | **10** |
| XIAOMI-W | `XIAOMI` | 1.5 | 1.3 | 3.3% | 17.8 | 38.7% | 15.7% | -5.6% | **70 WATCH** | **10** |
| Applovin Corporation | `APP` | 21.6 | 21.7 | 77.8% | 23.0 | 27.8% | 26.5% | 2.3% | **67 WATCH** | **18** |
| Micron Technology, Inc. | `MU` | 4.8 | 4.4 | 79.7% | 3.7 | 14.2% | 13.4% | 5.4% | **65 WATCH** | **30** |
| Tesla, Inc. | `TSLA` | 15.0 | 14.8 | 3.4% | 182.0 | 25.1% | 14.5% | 0.3% | **30** | **63** |
| Coherent Corp. | `COHR` | 6.5 | 6.9 | 14.1% | 16.6 | 52.4% | 39.5% | -3.3% | **60 WATCH** | **35** |
| Apple Inc. | `AAPL` | 10.4 | 10.5 | 33.0% | 32.4 | 12.4% | 8.1% | 2.1% | **5** | **58** |
| Coca-Cola Company (The) | `KO` | 7.9 | 8.4 | 32.2% | 26.5 | 5.3% | -3.4% | 1.1% | **0** | **58** |
| Bloom Energy Corporation | `BE` | 16.8 | 16.9 | 14.3% | 40.4 | 64.8% | 60.4% | -0.0% | **40** | **55** |
| IREN LIMITED | `IREN` | 7.7 | 17.4 | -72.9% | 46.9 | 113.0% | 211.3% | — | **0** | **55** |
| Netflix, Inc. | `NFLX` | 5.3 | 5.5 | 31.3% | 17.2 | 4.8% | 10.6% | 9.6% | **35** | **50** |
| Fluence Energy, Inc. | `FLNC` | 0.5 | 0.5 | -14.8% | -276.0 | 96.4% | 23.2% | -38.9% | **0** | **50** |
| Meta Platforms, Inc. | `META` | 7.7 | 7.9 | 37.8% | 20.5 | 16.2% | 22.0% | 0.9% | **49** | **38** |
| Palantir Technologies Inc. | `PLTR` | 68.7 | 67.3 | 45.6% | 81.0 | 50.4% | 55.1% | 0.5% | **33** | **48** |
| Dell Technologies Inc. | `DELL` | 1.3 | 1.4 | 11.3% | 10.3 | 8.0% | 21.8% | 2.3% | **45** | **38** |
| Adobe Inc. | `ADBE` | 3.0 | 3.0 | 35.4% | 6.7 | 9.9% | 5.0% | — | **45** | **30** |
| SamsungElec | `SAMSUNG` | 2.0 | 1.7 | 46.1% | 2.5 | 58.8% | 38.4% | 9.8% | **45** | **10** |
| Super Micro Computer, Inc. | `SMCI` | 0.3 | 0.5 | 8.3% | 3.9 | 7.0% | 11.7% | -45.4% | **35** | **45** |
| Arm Holdings plc | `ARM` | 36.7 | 36.2 | 17.0% | 60.6 | 36.7% | 37.3% | 0.6% | **43** | **33** |
| Lumentum Holdings Inc. | `LITE` | 15.6 | 15.5 | 23.4% | 16.1 | 60.2% | 58.9% | 0.2% | **10** | **43** |
| Coinbase Global, Inc. | `COIN` | 4.8 | 4.4 | 0.1% | 39.4 | 872.3% | 22.0% | 14.2% | **40** | **5** |
| Nebius Group N.V. | `NBIS` | 12.7 | 16.7 | -18.7% | -32.7 | -6713.0% | 288.1% | -73.0% | **0** | **40** |
| CoreWeave, Inc. | `CRWV` | 3.2 | 9.4 | -0.5% | -34.3 | 29.7% | 107.3% | -62.6% | **0** | **40** |
| SOFTBANK GROUP CORP | `SOFTBANK` | 3.1 | 6.6 | -6.3% | 15.3 | 174.5% | 5.9% | -4.0% | **0** | **40** |
| SK hynix | `SKHYNIX` | 3.1 | 2.8 | 74.5% | 2.2 | 47.7% | 57.8% | — | **30** | **5** |
| SK hynix | `SKHY` | 3.1 | 2.8 | 74.5% | 2.2 | 47.7% | 57.8% | — | **30** | **5** |
| Alphabet Inc. | `GOOGL` | 7.6 | 7.3 | 33.3% | 18.7 | -23.6% | 27.9% | -0.0% | **5** | **30** |
| Amazon.com, Inc. | `AMZN` | 3.7 | 3.9 | 13.1% | 25.0 | -16.4% | 15.9% | -1.2% | **0** | **30** |
| Intel Corporation | `INTC` | 5.1 | 5.4 | 10.3% | 32.3 | 20.8% | 12.0% | 0.3% | **5** | **28** |
| Strategy Inc | `MSTR` | 54.0 | 80.5 | -1100.1% | 3.6 | 209.9% | 3.1% | -12.1% | **25** | **25** |
| BitMine Immersion Technologies, | `BMNR` | 66.5 | 64.3 | -216.3% | 14.1 | 137.9% | 197.6% | -1.2% | **25** | **10** |
| Applied Optoelectronics, Inc. | `AAOI` | 3.9 | 3.6 | -6.8% | 9.2 | 398.5% | 137.8% | -44.6% | **10** | **25** |
| Hyperliquid Strategies Inc | `PURR` | 106.8 | 95.1 | 6252.0% | 40.8 | -79.8% | 22.8% | — | **0** | **25 WATCH** |
| Circle Internet Group, Inc. | `CRCL` | 4.0 | 3.4 | 11.3% | 33.0 | -2.8% | 21.2% | 2.2% | **5** | **23** |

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
