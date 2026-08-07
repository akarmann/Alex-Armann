\# University of Hawaiʻi at Mānoa · Shidler College of Business



\## FIN-321 International Finance \& Securities



\### FX Transaction Hedging Project — Technical Specification



\# U.S. Solar Equipment Importer — FX Transaction Hedge Model · Technical Specification



Technical specification for the U.S. Solar Equipment Importer FX transaction hedge model. This document defines the named-range contract, workbook architecture, calculation flow, sensitivity analysis, outputs, and validation checks required to build the model without referring to another document.



| Field         | Value                                                                                                                               |

| ------------- | ----------------------------------------------------------------------------------------------------------------------------------- |

| Created by    | Alex Armann                                                                                                                         |

| Updated by    | Alex Armann                                                                                                                         |

| Date Created  | 2026-08-01                                                                                                                          |

| Date Updated  | 2026-08-01                                                                                                                          |

| Version       | 1.0                                                                                                                                 |

| LLM Used      | ChatGPT (GPT-5.6 Thinking), used to draft and organize the specification;	-Editor: Alex Armann				      |

| Role          | Treasury Analyst / FP\&A Analyst                                                                                                    |

| Audience      | CFO / Director of Treasury                                                                                                          |

| Scenario      | U.S. Solar Equipment Importer                                                                                                       |

| Scenario Slug | solar-importer                                                                                                                      |



\## 1. Problem Statement



The U.S. Solar Equipment Importer expects a foreign-currency receivable associated with the EURUSD exchange rate. For modeling purposes, the assigned receivable is treated as \*\*EUR 4,500,000\*\*, because the standardized `FC\_AMT` input represents foreign-currency units and the assigned exchange-rate pair is EURUSD. The scenario information provides an indicative EURUSD forward rate of \*\*1.0875 USD per EUR\*\*.



The model assumes a one-year settlement horizon, represented initially by `T\_DAYS = 365`. Using an August 1, 2026 valuation date, the indicative settlement date is August 1, 2027. The exact date should be confirmed against the assigned scenario before the Stage 3 build.



The business risk is that the euro value of the receivable is fixed while its USD value is not. A decline in EURUSD before settlement would reduce the USD proceeds realized by the company, potentially affecting cash-flow forecasts, margins, and budgeting.



The model will quantify and compare four outcomes: \*\*no hedge, forward hedge, money-market hedge, and put-option hedge\*\*. The objective is to determine how effectively each hedge protects USD proceeds while identifying the trade-offs among certainty, flexibility, financing requirements, and option premium cost.



> \*\*Scenario normalization note:\*\* The supplied scenario row lists a receivable of 4,500,000 and an EURUSD forward quote. This specification interprets `FC\_AMT` as EUR 4,500,000 to remain consistent with the course's foreign-currency named-range contract. This should be verified against `scenarios.md` before Stage 3.



\---



\## 2. Inputs — Named-Range Contract



All market assumptions must appear on the `Inputs` tab and be assigned the following standardized Excel named ranges exactly. Analyst-selected values below are \*\*indicative placeholders — replaced with live market data at Stage 4\*\*.



| Named Range | Description                   | Placeholder Value | Unit        | Stage-4 Source                                                                              |

| ----------- | ----------------------------- | ----------------: | ----------- | ------------------------------------------------------------------------------------------- |

| `FC\_AMT`    | Foreign-currency receivable   |         4,500,000 | EUR         | Assigned scenario; confirm against `scenarios.md`                                           |

| `S0\_in`     | EURUSD spot rate at inception |            1.1000 | USD per EUR | Timestamped live EURUSD spot quote                                                          |

| `F0\_in`     | Forward rate to settlement    |            1.0875 | USD per EUR | Assigned indicative forward initially; replace with timestamped live matching-tenor forward |

| `R\_USD`     | USD interest rate             |             4.00% | Annual %    | Timestamped USD money-market or benchmark rate matching settlement horizon                  |

| `R\_FC`      | EUR interest rate             |             5.18% | Annual %    | Timestamped EUR money-market or benchmark rate matching settlement horizon                  |

| `K\_PUT`     | Put option strike             |            1.1000 | USD per EUR | Strike selected at/near live spot from EURUSD option market                                 |

| `K\_CALL`    | Call option strike            |            1.1000 | USD per EUR | Strike selected at/near live spot; retained for standardized input contract                 |

| `PREM\_PUT`  | Put premium per EUR           |            0.0200 | USD         | Timestamped EURUSD option quote                                                             |

| `PREM\_CALL` | Call premium per EUR          |            0.0200 | USD         | Timestamped EURUSD option quote; retained for standardized input contract                   |

| `T\_DAYS`    | Days to settlement            |               365 | Days        | Calculated from confirmed valuation and settlement dates                                    |



`S0\_in`, `R\_USD`, `R\_FC`, option strikes, and option premiums are analyst-selected placeholders only and are not represented as current market observations.



The placeholder rates are intended to produce an internally understandable model for the Stage 3 build. Stage 4 will replace all market-sensitive assumptions with sourced and timestamped values.



\---



\## 3. Tab Architecture



The finished Excel workbook will contain the following tabs:



| Tab                   | Purpose                                                                                                              |

| --------------------- | -------------------------------------------------------------------------------------------------------------------- |

| `Cover`               | Model title, company, analyst, date, version, model purpose, and navigation                                          |

| `Legend-Key`          | Explanation of input, formula, output, check, and warning formatting                                                 |

| `Inputs`              | Single source of truth for all ten standardized named-range inputs, units, sources, and placeholder/live-data status |

| `Forward Hedge`       | Forward-hedge calculation and locked USD proceeds                                                                    |

| `Money Market Hedge`  | Three-step borrow-convert-invest calculation and covered-interest-parity check                                       |

| `Option Hedge`        | Put premium, future-value premium adjustment, option payoff, and net proceeds                                        |

| `Sensitivity`         | Settlement spot grid, proceeds by strategy, hedge-profit comparisons, winner labels, and comparison chart            |

| `Notes \& Assumptions` | Modeling assumptions, exclusions, source URLs/references, access dates, timestamps, and audit notes                  |



Calculation logic must remain visible. The money-market hedge, in particular, must show the borrowing, conversion, and investment calculations separately rather than combining them into one nested formula.



\---



\## 4. Assumptions \& Constraints



\*\*Quote convention.\*\* All EURUSD rates are expressed as \*\*USD per EUR\*\*. An increase in EURUSD represents euro appreciation; a decrease represents euro depreciation. Because the company has a EUR receivable, euro depreciation reduces USD proceeds.



\*\*Day-count convention.\*\* The base model uses \*\*ACT/360\*\* for both interest-rate calculations:



`T\_DAYS / 360`



This convention must be applied consistently throughout the money-market and premium calculations.



\*\*Settlement horizon.\*\* The placeholder horizon is 365 days. The exact number of days will be recalculated in Stage 4 using the confirmed valuation and settlement dates.



\*\*Transaction costs.\*\* Bid-ask spreads, commissions, brokerage charges, collateral costs, and other transaction costs are excluded from the base case.



\*\*Parity expectation.\*\* Under covered interest-rate parity, a correctly constructed money-market hedge should produce approximately the same proceeds as a forward hedge when the spot, forward, and interest-rate inputs are mutually consistent.



\*\*Option premium.\*\* The put premium is paid upfront in USD. For an apples-to-apples comparison at settlement, the upfront premium will be carried forward at `R\_USD` to represent its settlement-date opportunity cost.



\*\*Credit and counterparty risk.\*\* Counterparty default and credit adjustments are excluded.



\*\*Tax and accounting.\*\* Tax treatment, hedge accounting, and financial-statement classification are outside the scope of this model. Results represent pre-tax cash outcomes.



\*\*Scenario probabilities.\*\* The sensitivity analysis is deterministic. No probabilities, volatility distribution, or expected-value weighting will be assigned to individual settlement exchange rates.



\---



\## 5. Calculation Flow



All calculations must use named-range notation. Cell addresses such as `C7` or `D14` must not appear in the specification.



\### 5.1 No-Hedge Benchmark



For each settlement exchange rate `S\_T`:



`USD\_NO\_HEDGE = FC\_AMT × S\_T`



This represents the USD proceeds if the company leaves the entire receivable unhedged.



\### 5.2 Forward Hedge



Calculate locked USD proceeds as:



`USD\_FWD = FC\_AMT × F0\_in`



`USD\_FWD` is constant across all settlement spot scenarios because the exchange rate is locked when the hedge is initiated.



\### 5.3 Money-Market Hedge



The money-market calculation must be shown in three separate steps.



\*\*Step 1 — Borrow foreign currency today\*\*



`FC\_BORROW = FC\_AMT / (1 + R\_FC × T\_DAYS / 360)`



The foreign-currency loan is sized so that the future EUR receivable exactly repays the loan at settlement.



\*\*Step 2 — Convert borrowed EUR to USD at spot\*\*



`USD\_NOW = FC\_BORROW × S0\_in`



\*\*Step 3 — Invest USD until settlement\*\*



`USD\_MM = USD\_NOW × (1 + R\_USD × T\_DAYS / 360)`



At settlement, the EUR receivable repays the EUR borrowing, leaving the accumulated USD investment as the hedge proceeds.



\### 5.4 Covered-Interest-Parity Check



Calculate the forward rate implied by the spot rate and interest rates:



`F\_IMPLIED = S0\_in × (1 + R\_USD × T\_DAYS / 360) / (1 + R\_FC × T\_DAYS / 360)`



Compare:



`F\_IMPLIED ≈ F0\_in`



Also compare:



`USD\_MM ≈ USD\_FWD`



Small differences caused by rounding are acceptable. A material difference requires review of either the model formulas or the market inputs.



\### 5.5 Put-Option Hedge



First calculate the settlement-date value of the premium paid upfront:



`FV\_PREM\_PUT = −PREM\_PUT × FC\_AMT × (1 + R\_USD × T\_DAYS / 360)`



For every settlement spot rate `S\_T`:



`USD\_PUT = MAX(S\_T, K\_PUT) × FC\_AMT + FV\_PREM\_PUT`



Equivalent payoff form:



`USD\_PUT = S\_T × FC\_AMT + MAX(0, K\_PUT − S\_T) × FC\_AMT + FV\_PREM\_PUT`



When `S\_T < K\_PUT`, the option creates a floor under the exchange rate. When `S\_T > K\_PUT`, the put expires without exercise and the firm receives the stronger market rate, less the economic cost of the premium.



`K\_CALL` and `PREM\_CALL` remain in the standardized input contract for compatibility with payable scenarios but are not active hedge variables for this EUR receivable.



\---



\## 6. Sensitivity Plan



The `Sensitivity` tab will vary settlement EURUSD spot rates from:



`0.95 × S0\_in`



through:



`1.05 × S0\_in`



in \*\*1% increments relative to `S0\_in`\*\*.



The grid therefore contains:



\* 95% of `S0\_in`

\* 96%

\* 97%

\* 98%

\* 99%

\* 100%

\* 101%

\* 102%

\* 103%

\* 104%

\* 105%



For each `S\_T`, the table will calculate:



| Output               | Logic                                                  |

| -------------------- | ------------------------------------------------------ |

| `USD\_NO\_HEDGE`       | `S\_T × FC\_AMT`                                         |

| `USD\_FWD`            | Constant `FC\_AMT × F0\_in`                              |

| `USD\_MM`             | Constant money-market proceeds                         |

| `USD\_PUT`            | `MAX(S\_T, K\_PUT) × FC\_AMT + FV\_PREM\_PUT`               |

| Forward hedge profit | `USD\_FWD − USD\_NO\_HEDGE`                               |

| MM hedge profit      | `USD\_MM − USD\_NO\_HEDGE`                                |

| Put hedge profit     | `USD\_PUT − USD\_NO\_HEDGE`                               |

| Overall winner       | Strategy with highest USD proceeds, including no hedge |

| Best active hedge    | Highest proceeds among forward, money market, and put  |



The tab will contain \*\*one line chart\*\* with `S\_T` on the horizontal axis and USD proceeds on the vertical axis. The chart will show all four strategies.



The CFO should be able to see immediately:



1\. the certainty provided by the forward and money-market hedges;

2\. the downside floor and upside participation provided by the put;

3\. the full exchange-rate exposure of remaining unhedged; and

4\. the settlement exchange-rate ranges in which each strategy produces the strongest USD proceeds.



\---



\## 7. Validation Rules / Check Figures



The Stage 3 workbook audit must confirm all of the following:



\*\*Check 1 — Forward calculation\*\*



`USD\_FWD = FC\_AMT × F0\_in`



The result must not change when `S\_T` changes.



\*\*Check 2 — Money-market repayment\*\*



The future value of `FC\_BORROW` must equal `FC\_AMT` at settlement:



`FC\_BORROW × (1 + R\_FC × T\_DAYS / 360) = FC\_AMT`



\*\*Check 3 — Covered-interest parity\*\*



`F\_IMPLIED` should approximately equal `F0\_in` when placeholder or live market inputs are parity-consistent.



\*\*Check 4 — Forward versus money market\*\*



`USD\_MM` should approximately equal `USD\_FWD` when covered-interest parity holds. A tolerance of approximately \*\*$1 after rounding\*\* may be used as the formula-validation threshold. A larger gap should be flagged for review rather than automatically treated as a model error when live market quotes are not perfectly parity-aligned.



\*\*Check 5 — Put floor\*\*



For settlement spot values below `K\_PUT`, gross option proceeds before premium must remain at:



`FC\_AMT × K\_PUT`



\*\*Check 6 — Option continuity\*\*



At `S\_T = K\_PUT`, the exercised and unexercised payoff formulations must produce the same result. No discontinuity should appear in the sensitivity table or chart.



\*\*Check 7 — Sensitivity completeness\*\*



The sensitivity grid must contain all 11 required scenarios from `0.95 × S0\_in` through `1.05 × S0\_in`.



\*\*Check 8 — Formula integrity\*\*



Every calculated output must be generated by a formula. No output or sensitivity result may be manually hard-coded.



\*\*Check 9 — Error-cell review\*\*



The final workbook must contain no `#REF!`, `#VALUE!`, `#DIV/0!`, `#NAME?`, `#N/A`, or other unresolved Excel errors.



\*\*Check 10 — Named-range integrity\*\*



All ten standardized input names must exist exactly as specified and point to the correct input cells.



These checks will become the Stage 3 audit checklist.



\---



\## 8. Outputs



The workbook must expose the following outputs clearly and consistently:



| Output            | Description                                                      |

| ----------------- | ---------------------------------------------------------------- |

| `USD\_NO\_HEDGE`    | USD proceeds from leaving the receivable unhedged                |

| `USD\_FWD`         | Locked USD proceeds from the forward                             |

| `USD\_MM`          | Locked USD proceeds from the money-market hedge                  |

| `FV\_PREM\_PUT`     | Settlement-date economic value of the upfront put premium        |

| `USD\_PUT`         | Net USD proceeds from the put strategy at each `S\_T`             |

| `USD\_FLOOR\_PUT`   | Minimum put-strategy proceeds across the sensitivity grid        |

| `USD\_BASE\_k`      | Each strategy's proceeds at the base case `S\_T = S0\_in`          |

| `HEDGE\_PROFIT\_k`  | Strategy proceeds minus `USD\_NO\_HEDGE` at each sensitivity point |

| `S\_T\_grid`        | Settlement exchange-rate sensitivity grid                        |

| Strategy Summary  | Base-case results for no hedge, forward, money market, and put   |

| Sensitivity Table | Complete 11-row strategy comparison                              |

| Winner Labels     | Overall winner and best active hedge at each settlement spot     |



Gray/output cells in the workbook must contain formulas or linked results rather than manually entered values.



The completed model should allow a reader who has never seen the Stage 1 memo to understand the exposure, modify the market inputs, trace every hedge calculation, test the results, and reproduce the sensitivity analysis without additional instructions.



