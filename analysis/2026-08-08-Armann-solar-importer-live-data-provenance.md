# Stage 4 — Solar Importer FX Hedge Live-Data Provenance

**As-of date:** 2026-08-08  
**Latest market close used:** 2026-08-07  
**Retrieved:** 2026-08-08T01:36:56-10:00 (2026-08-08T11:36:56Z)  
**Workbook:** `models/builds/2026-08-08-Armann-solar-importer-live-data-model.xlsx`

## Market inputs

| Input | Stage 4 value | Source / ticker | Treatment |
|---|---:|---|---|
| `S0_in` | 1.156203 USD/EUR | [Yahoo Finance EURUSD=X history](https://finance.yahoo.com/quote/EURUSD=X/history/) | Latest available daily close, 2026-08-07. |
| `R_USD` | 3.7100% | [Yahoo Finance ^IRX history](https://finance.yahoo.com/quote/%5EIRX/history/) | Proxy. Yahoo did not provide a clean 1-year U.S. government/deposit-rate ticker; the current quoted 13-week U.S. Treasury bill yield was the closest clean Yahoo rate instrument found. |
| `R_FC` | 2.3930% | [Yahoo Finance XEON.DE history](https://finance.yahoo.com/quote/XEON.DE/history/) | Proxy. Yahoo did not provide a clean 1-year EUR government/deposit-rate ticker. XEON.DE tracks a euro overnight-rate swap index and accumulates income. Rate estimated by annualizing its 30-calendar-day adjusted-close return: `(149.8600 / 149.5690)^(365/30) - 1`. |
| `F0_in` | 1.171276 USD/EUR | Workbook CIP formula | No reliable live 1-year forward quote was used. `F0_in = S0_in × (1 + R_USD × T_DAYS/360) / (1 + R_FC × T_DAYS/360)`. |
| `K_PUT`, `K_CALL` | 1.156203 USD/EUR | Scenario convention | Set at live spot (at-the-money / near-market). |
| `PREM_PUT`, `PREM_CALL` | 0.0200 USD/EUR each | Stage 3 scenario | Retained unchanged and classified as assumptions because retail-accessible live EURUSD option quotes are unreliable. |
| `FC_AMT` | EUR 4,090,909.09 | Stage 3 scenario/model | Fixed contractual EUR receivable. The original USD 4.5 million was its then-current value at 1.1000 USD/EUR, not a fixed USD amount. |
| `T_DAYS` | 365 | Stage 3 scenario/model | Settlement horizon retained. |

## Last five EURUSD daily closes

| Date | Yahoo close (USD/EUR) |
|---|---:|
| 2026-08-03 | 1.150735 |
| 2026-08-04 | 1.153243 |
| 2026-08-05 | 1.155735 |
| 2026-08-06 | 1.152472 |
| 2026-08-07 | 1.156203 |

## Forward comparison and audit

The CIP-implied forward is **1.171276 USD/EUR**, compared with the scenario indicative forward of **1.087500**. The live-data result is **0.083776 USD/EUR higher** (approximately **7.70%** above the scenario indication).

The separate Stage 4 workbook preserved the Stage 3 workbook and its ten required named ranges. The forward, three-step money-market hedge, put/call schedules, ±5% formula-driven sensitivity table, and chart all recalculated with the live/proxy inputs. The forward and money-market proceeds both equal approximately **USD 4,791,583**, confirming CIP consistency. All twelve visible validation checks pass, the model status is PASS, and the final workbook scan found no Excel formula errors.

These Yahoo observations are delayed/indicative and the rate inputs include disclosed proxies; they are suitable for a dated educational analysis but are not executable dealer quotes.
