# White Tiger — Mutual Fund Universe Audit

Generated 2026-12-03T03:19:04.711Z by `scripts/sync-mf-universe.mjs` (reproduce: `npm run sync:mf`). Latest NAV date in AMFI file: **2026-12-02**.

## Sources
| File | Date | SHA-256 (16) | URL |
|---|---|---|---|
| NAVAll.txt | 2026-12-03 | `9816d0bd93775f52` | https://www.amfiindia.com/spages/NAVAll.txt |
| SchemeData.csv | 2026-12-03 | `f9bba172da0e2edd` | https://portal.amfiindia.com/DownloadSchemeData_Po.aspx?mf=0 |

## Counting method
- **Scheme code** (AMFI code) = one plan + option variant, e.g. *Direct – Growth*. This is the unit for NAVs and returns.
- **Portfolio** = codes sharing AMC + base scheme name (all plans/options of one fund).
- **Status**: `active` = valid NAV dated within 7 days of the latest NAV date; `nav-invalid` = AMFI lists a zero/negative NAV; `nav-stale` = has a NAV but older (typically matured fixed-maturity plans or suspended schemes); `awaiting-first-nav` = in the master, no NAV yet, launched within 60 days (NFO); `no-nav` = in the master but no NAV published (wound up, merged or matured).

## Universe
| Measure | Count |
|---|---|
| Codes in NAV file | 14490 |
| Codes in scheme master | 16575 |
| Codes in both | 14490 |
| NAV file only | 0 |
| Master only (no NAV) | 2085 |
| **All codes (union)** | **16575** |
| **Active codes** | **8737** |
| Portfolios (all) | 3794 |
| **Active portfolios** | **2199** |
| AMCs (all / with active codes) | 58 / 55 |

| Status | Codes |
|---|---|
| active | 8737 |
| nav-stale | 5512 |
| no-nav | 1990 |
| nav-invalid | 241 |
| awaiting-first-nav | 95 |

### Active codes by plan
| Plan | Codes |
|---|---|
| Regular | 4131 |
| Direct | 4108 |
| Unspecified | 498 |

### Active codes by option
| Option | Codes |
|---|---|
| IDCW | 4515 |
| Growth | 3648 |
| Unspecified | 508 |
| Bonus | 66 |

### Active codes by asset class
| Asset class | Codes |
|---|---|
| Debt | 2728 |
| Equity | 2458 |
| Index Fund | 1330 |
| Hybrid | 921 |
| Fund of Funds | 772 |
| ETF | 374 |
| Solution Oriented | 154 |

### Active codes by category (AMFI labels normalised; raw label kept per scheme)
| Category | Codes |
|---|---|
| Equity — Sectoral/Thematic | 1026 |
| Index Fund — Index Funds | 979 |
| Debt — Liquid Fund | 408 |
| Fund of Funds — FoF Domestic | 319 |
| Debt — Overnight Fund | 284 |
| Fund of Funds — Fund of Funds Scheme (Domestic) | 279 |
| Index Fund — Equity Funds | 269 |
| Debt — Ultra Short to Short Term Fund | 235 |
| Equity — ELSS | 233 |
| Debt — Money Market Fund | 201 |
| ETF — Other ETFs | 200 |
| Equity — Flexi Cap Fund | 188 |
| Debt — Ultra Short Term Fund | 184 |
| Hybrid — Arbitrage Fund | 182 |
| Debt — Corporate Bond Fund | 167 |
| Hybrid — Aggressive Hybrid Fund | 163 |
| Debt — Short Term Fund | 159 |
| Equity — Large Cap Fund | 158 |
| Hybrid — Balanced Advantage / Dynamic Asset Allocation | 157 |
| Debt — Dynamic Term Fund | 156 |
| Equity — Large & Mid Cap Fund | 152 |
| Hybrid — Multi Asset Allocation | 150 |
| Equity — Small Cap Fund | 146 |
| Debt — Banking and PSU Fund | 143 |
| Debt — Gilt Fund | 139 |
| Equity — Mid Cap Fund | 135 |
| Hybrid — Equity Savings | 135 |
| Equity — Multi Cap Fund | 128 |
| Hybrid — Conservative Hybrid Fund | 114 |
| Equity — Focused Fund | 114 |
| Solution Oriented — Retirement Fund | 106 |
| Equity — Value Fund | 104 |
| Fund of Funds — FoF Overseas | 104 |
| Debt — Floating Interest Rates Fund | 100 |
| ETF — Equity ETF | 95 |
| Debt — Medium to Long Term Fund | 91 |
| Debt — Credit Risk Fund | 86 |
| Debt — Income (legacy category) | 86 |
| Debt — Medium Term Fund | 80 |
| Index Fund — Debt Funds | 71 |
| Fund of Funds — Fund of Funds investing overseas | 70 |
| Debt — Long Term Fund | 64 |
| Equity — Dividend Yield Fund | 50 |
| Debt — Ultra Short Duration Fund | 40 |
| Debt — 10-year Constant Maturity Gilt Fund | 36 |
| Solution Oriented — Children's Fund | 35 |
| ETF — Other ETF | 27 |
| Debt — Fixed Term Plan | 26 |
| ETF — Gold ETF | 25 |
| Equity — Contra Fund | 24 |
| Hybrid — Balanced Hybrid Fund | 20 |
| Debt — Short Duration Fund | 18 |
| ETF — Debt ETF | 13 |
| Debt — Sectoral/Thematic | 12 |
| ETF — Silver ETF | 11 |
| Index Fund — Hybrid Fund | 11 |
| Debt — Other Debt Scheme | 5 |
| Debt — Medium Duration Fund | 4 |
| Debt — Dynamic Bond | 4 |
| Solution Oriented — Life Cycle Fund with Maturity of 30 Years | 4 |
| Solution Oriented — Life Cycle Fund with Maturity of 10 Years | 3 |
| Solution Oriented — Life Cycle Fund with Maturity of 15 Years | 3 |
| Solution Oriented — Life Cycle Fund with Maturity of 5 Years | 3 |
| ETF — ETFs investing overseas | 2 |
| ETF — Hybrid ETF | 1 |

### Active codes by AMC
| AMC | Codes |
|---|---|
| ICICI Prudential Asset Management Company Limited | 525 |
| Nippon Life India Asset Management Limited | 511 |
| SBI Funds Management Limited | 454 |
| Kotak Mahindra Asset Management Company Limited. | 438 |
| Aditya Birla Sun Life AMC Limited | 408 |
| Bandhan AMC Limited | 407 |
| UTI Asset Mgmt. Co. Ltd. | 399 |
| Axis Asset Management Co. Ltd. | 387 |
| Tata Asset Management Private Limited | 363 |
| DSP Asset Managers Private Limited | 353 |
| HDFC Asset Management Company Limited | 350 |
| Edelweiss Asset Management Limited | 299 |
| Mirae Asset Investment Managers (India) Pvt. Ltd | 283 |
| Invesco Asset Management (India) Private Limited | 251 |
| HSBC Asset Management (India) Private Ltd. | 232 |
| Motilal Oswal Asset Management Company Limited | 229 |
| Baroda BNP Paribas Asset Management India Private Limited | 223 |
| LIC Mutual Fund Asset Management Limited | 220 |
| Groww Asset Management Limited | 216 |
| Franklin Templeton Asset Management (India) Private Limited | 187 |
| Sundaram Asset Management Company Ltd | 172 |
| quant Money Managers Limited | 145 |
| Union Asset Management Company Private Limited | 140 |
| Bank of India Investment Managers Private Limited | 138 |
| Canara Robeco Asset Management Company Limited | 130 |
| JM Financial Asset Management Limited | 123 |
| Mahindra Manulife Investment Management Pvt Ltd | 120 |
| PGIM India Asset Management Private Limite | 118 |
| ITI Asset Management Limited | 108 |
| Bajaj Finserv Asset Management Limited | 108 |
| WhiteOak Capital Asset Management Limited | 82 |
| Navi AMC Limited | 74 |
| Wealth Company Asset Management Holdings Private Limited | 49 |
| 360 ONE Asset Management Limited | 45 |
| Trust Asset Management Private Limited | 45 |
| Quantum Asset Management Company Private Limited | 44 |
| Shriram Asset Management Co. Ltd. | 39 |
| Jio BlackRock Asset Management Private Limited | 35 |
| Taurus Asset Management Company Limited | 34 |
| Helios Capital Asset Management (India) Pvt. Ltd. | 34 |
| Samco Asset Management Private Limited | 31 |
| PPFAS Asset Management Pvt. Ltd. | 28 |
| NJ Asset Management Private Limited | 25 |
| Zerodha CASE Asset Management Private Limited | 25 |
| Abakkus Investment Managers Private Limited | 19 |
| Angel One Asset Management Company Limited | 16 |
| Old Bridge Asset Management Private Limited | 12 |
| Capitalmind Asset Management Private Limited | 12 |
| Choice AMC Private Limited | 12 |
| AlphaGrep Investment Management Private Limited | 12 |
| Carnelian Investment Managers Private Limited | 9 |
| ASK ASSET MANAGEMENT PRIVATE LIMITED | 7 |
| Unifi Asset Management Private Limited | 6 |
| Monarch Networth Asset Management Private Limited | 3 |
| Lakshya Asset Management Private Limited | 2 |

## Before the audit
- Live AMFI integration: **0 schemes** (parser broken by the file-format change).
- Hand-typed list: **49** funds, **0** with AMFI codes; 23 names match a current AMFI scheme name exactly.
- Names with no exact match in today's master (renamed or mistyped): "SBI Bluechip Fund", "Axis Bluechip Fund", "ICICI Pru Bluechip Fund", "Canara Robeco Bluechip Fund", "Kotak Emerging Equity Fund", "HDFC Mid-Cap Opportunities", "SBI Magnum Midcap Fund", "Kotak Flexicap Fund", "Mirae Asset Tax Saver Fund", "Axis Long Term Equity Fund", "Quant Tax Plan", "SBI Long Term Equity Fund", "DSP Tax Saver Fund", "HDFC Index Nifty 50 Fund", "Motilal Oswal Nifty Midcap 150", "Motilal Oswal Nifty Smallcap 250", "Motilal Oswal Nasdaq 100 FOF", "ICICI Pru Balanced Advantage", "SBI Equity Hybrid Fund", "Kotak Equity Hybrid Fund", "HDFC Short Term Debt Fund", "SBI Magnum Medium Duration", "ICICI Pru All Seasons Bond", "ICICI Pru Technology Fund", "ICICI Pru India Opportunities", "ICICI Pru Banking & Fin"

## Data-quality checks
```json
{
 "nonNumericNav": 0,
 "nonPositiveNav": 241,
 "badDate": 0,
 "duplicateCodes": 0,
 "isinConflicts": 8,
 "categoryMismatch": 0,
 "masterDuplicateRows": 0
}
```
Category mismatches compare the master's category with the NAV file's section heading for the same code.

## Lifecycle since previous sync
```json
{"added":137,"removed":14,"renamed":100,"statusChanged":119}
```
