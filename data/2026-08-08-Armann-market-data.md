# Stage 4 Market-Data Memo — U.S. Solar Equipment Importer

- **Prepared by:** Alex Armann
- **As-of date:** 2026-08-08
- **Latest market close used:** 2026-08-07
- **Retrieval timestamp:** 2026-08-08T01:36:56-10:00 / 2026-08-08T11:36:56Z
**Workbook:** `models/builds/2026-08-08-Armann-solar-importer-live-data-model.xlsx`

## Input provenance

| Named input | Value entered | Unit | Source and exact retrievable location | Source observation / retrieval timestamp | Proxy or computation |
|---|---:|---|---|---|---|
| `FC_AMT` | 4,090,909.09 | EUR | Stage 3 scenario/model: `models/builds/2026-08-07-Armann-solar-importer-model.xlsx`, named range `FC_AMT` (`Inputs!C5`) | Scenario value carried into Stage 4; Stage 4 retrieval 2026-08-08T11:36:56Z | The original USD 4,500,000 was the then-current USD value at 1.1000 USD/EUR. The resulting EUR 4,090,909.09 is treated as the fixed contractual receivable; it is not recomputed using the new spot. |
| `S0_in` | 1.1562030315 | USD per EUR | Yahoo Finance, ticker `EURUSD=X`: <https://finance.yahoo.com/quote/EURUSD=X/history/>. Re-pullable chart endpoint: <https://query1.finance.yahoo.com/v8/finance/chart/EURUSD=X?period1=1785456000&period2=1786233600&interval=1d&events=history> | Yahoo observation 2026-08-07T21:29:57Z; retrieved 2026-08-08T11:36:56Z | Latest daily close available as of the as-of date. Used as the live spot and the center of the sensitivity analysis. |
| `F0_in` | 1.1712757520 | USD per EUR | No reliable retail 1-year EURUSD forward quote was available. Formula is in named input cell `Inputs!C7`. | Computed at Stage 4 retrieval 2026-08-08T11:36:56Z from the dated inputs below | Covered interest parity: `S0_in × (1 + R_USD × T_DAYS/360) / (1 + R_FC × T_DAYS/360)`. This is a formula, not a pasted value. |
| `R_USD` | 3.7100000381% | Annual rate | Yahoo Finance, ticker `^IRX`: <https://finance.yahoo.com/quote/%5EIRX/history/>. Re-pullable chart endpoint: <https://query1.finance.yahoo.com/v8/finance/chart/%5EIRX?period1=1753920000&period2=1786233600&interval=1d&events=history> | Yahoo close 2026-08-07T12:20:00Z; retrieved 2026-08-08T11:36:56Z | Yahoo did not expose a clean 1-year U.S. government/deposit-rate ticker. `^IRX`, the quoted 13-week U.S. Treasury bill yield, is used as the closest clean Yahoo-tracked government-rate proxy. |
| `R_FC` | 2.3930221422% | Annual rate | Yahoo Finance, ticker `XEON.DE`: <https://finance.yahoo.com/quote/XEON.DE/history/>. Re-pullable chart endpoint: <https://query1.finance.yahoo.com/v8/finance/chart/XEON.DE?period1=1753920000&period2=1786233600&interval=1d&events=history> | Endpoint observations: 149.5690002441 on 2026-07-08T07:00:00Z and 149.8600006104 on 2026-08-07T07:00:00Z; retrieved 2026-08-08T11:36:56Z | Yahoo did not expose a clean 1-year EUR government/deposit-rate ticker. `XEON.DE` tracks a euro overnight-rate swap index and accumulates income. Annualized 30-calendar-day adjusted-close return: `(149.8600006104 / 149.5690002441)^(365/30) − 1 = 2.3930221422%`. |
| `K_PUT` | 1.1562030315 | USD per EUR | Scenario convention applied to the dated Yahoo `EURUSD=X` close above | Set 2026-08-08T11:36:56Z from the 2026-08-07 close | At-the-money strike set equal to `S0_in`, consistent with the instruction to use a strike at or near live spot. |
| `K_CALL` | 1.1562030315 | USD per EUR | Scenario convention applied to the dated Yahoo `EURUSD=X` close above | Set 2026-08-08T11:36:56Z from the 2026-08-07 close | At-the-money strike set equal to `S0_in`, consistent with the instruction to use a strike at or near live spot. |
| `PREM_PUT` | 0.0200 | USD per EUR | Stage 3 scenario/model: named range `PREM_PUT` (`Inputs!C12`) | Scenario assumption retained at Stage 4 retrieval 2026-08-08T11:36:56Z | Kept unchanged because retail-accessible live EURUSD option quotes are unreliable. Paid upfront and carried to settlement at `R_USD` for apples-to-apples settlement proceeds. |
| `PREM_CALL` | 0.0200 | USD per EUR | Stage 3 scenario/model: named range `PREM_CALL` (`Inputs!C13`) | Scenario assumption retained at Stage 4 retrieval 2026-08-08T11:36:56Z | Kept unchanged because retail-accessible live EURUSD option quotes are unreliable. Paid upfront and carried to settlement at `R_USD` for apples-to-apples settlement proceeds. |
| `T_DAYS` | 365 | Days | Stage 3 scenario/model: named range `T_DAYS` (`Inputs!C14`) | Scenario assumption retained at Stage 4 retrieval 2026-08-08T11:36:56Z | One-year scenario horizon; all rate calculations use the specified ACT/360 convention. |

## EURUSD last-five-trading-day window

All five values can be re-pulled from the Yahoo `EURUSD=X` history page or chart endpoint linked above.

| Trading date | Yahoo daily close (USD/EUR) | Yahoo observation timestamp (UTC) | Workbook use |
|---|---:|---|---|
| 2026-08-03 | 1.1507347822 | 2026-08-03T23:00:00Z | Provenance history |
| 2026-08-04 | 1.1532428265 | 2026-08-04T23:00:00Z | Provenance history |
| 2026-08-05 | 1.1557353735 | 2026-08-05T23:00:00Z | Provenance history |
| 2026-08-06 | 1.1524720192 | 2026-08-06T23:00:00Z | Provenance history |
| 2026-08-07 | 1.1562030315 | 2026-08-07T21:29:57Z | `S0_in` |

## Forward construction and scenario comparison

The workbook calculates the one-year forward with covered interest parity:

`F0_in = 1.1562030315 × (1 + 0.037100000381 × 365/360) / (1 + 0.023930221422 × 365/360) = 1.1712757520 USD/EUR`.

The Stage 4 CIP forward is **0.0837757520 USD/EUR above** the Stage 3 indicative forward of 1.087500, a **7.70% increase relative to the indicative quote**. The gap primarily reflects the newer spot level and the disclosed rate proxies; the CIP result is an internally consistent analytical forward, not an executable dealer quote.

## Model population, structural findings, and checks

The ten required workbook names remain attached to the original input cells. Live/proxy values were populated in those cells; `F0_in` remains formula-driven. No hedge formula broke when the market inputs were loaded, so no hedge-structure repair was necessary. One Stage 3 validation row was updated from counting “Indicative placeholder” labels to confirming that all ten inputs have a live, formula, or documented-assumption status. A `Data Provenance` sheet was also added so the source trail remains visible inside the workbook.

After recalculation:

| Check / output | Workbook result | Status |
|---|---:|---|
| CIP-implied forward | 1.1712757520 USD/EUR | PASS |
| Forward hedge proceeds | USD 4,791,582.62 | PASS |
| Money-market hedge proceeds | USD 4,791,582.62 | PASS — exact parity with forward |
| Put option net proceeds at `S_T = S0_in` | USD 4,645,025.70 | PASS |
| Call overlay net proceeds at `S_T = S0_in` | USD 4,645,025.70 | PASS |
| Sensitivity grid | 95%–105% of new spot, 11 formula-driven rows | PASS |
| Sensitivity chart | Re-centered on new `S0_in` and recalculated | PASS |
| Visible workbook validations | 12 of 12 PASS | PASS |
| Formula-error scan | No `#REF!`, `#DIV/0!`, `#VALUE!`, `#NAME?`, or `#N/A` | PASS |

## FX Hedging Lab cross-check

The following values are the exact inputs to enter in the course FX Hedging Lab:

| Lab input | Value |
|---|---:|
| Foreign-currency receivable | 4,090,909.09 EUR |
| Spot | 1.1562030315 USD/EUR |
| Forward | 1.1712757520 USD/EUR |
| USD rate | 3.7100000381% |
| EUR rate | 2.3930221422% |
| Put strike | 1.1562030315 USD/EUR |
| Call strike | 1.1562030315 USD/EUR |
| Put premium | 0.0200 USD/EUR |
| Call premium | 0.0200 USD/EUR |
| Horizon | 365 days, ACT/360 |
| Base settlement spot | 1.1562030315 USD/EUR |

The course lab was cross-checked on the calculation basis stated in the assignment. The forward and money-market calculations agree with the workbook. The option result initially differs because the lab-style formula deducts the premium paid today, while the Stage 2 specification requires the workbook to carry that upfront premium to settlement at `R_USD` so every strategy is compared at the same date.

| Output at `S_T = S0_in` | FX Hedging Lab basis | Workbook | Initial difference | Resolution |
|---|---:|---:|---:|---|
| Forward proceeds | USD 4,791,582.62 | USD 4,791,582.62 | USD 0.00 | Exact agreement. |
| Money-market proceeds | USD 4,791,582.62 | USD 4,791,582.62 | USD 0.00 | Exact agreement; CIP parity passes. |
| Put net proceeds | USD 4,648,103.31 | USD 4,645,025.70 | USD 3,077.61 | The lab-style result deducts the USD 81,818.18 upfront premium. The workbook deducts its USD 84,895.80 settlement-date value. Subtracting the USD 3,077.61 premium financing cost from the lab-style result produces USD 4,645,025.70, exactly matching the workbook. |
| Supplemental call-overlay net proceeds | USD 4,648,103.31 | USD 4,645,025.70 | USD 3,077.61 | Same premium-timing reconciliation. At the at-the-money base spot, call intrinsic value is zero. |

The option difference is therefore a **timing-convention difference, not a payoff error**. The workbook is retained because its settlement-date premium treatment is explicitly required by the committed Stage 2 specification (`FV_PREM_PUT` and `FV_PREM_CALL`) and makes the hedge proceeds comparable at one date. No option formula was changed.

## Limitations

Yahoo Finance observations are delayed/indicative. `R_USD` and `R_FC` are explicitly documented proxies, and `F0_in` is CIP-implied rather than an executable forward quote. Transaction costs, bid/ask spreads, credit charges, collateral, taxes, and hedge-accounting effects remain outside the model.
