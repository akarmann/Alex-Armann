# Stage 4 review — solar importer market data & population · Treasury sign-off

Alex — you are the only person this stage who made the data *re-pullable* rather than merely cited. Not "Yahoo Finance," but:

> `https://query1.finance.yahoo.com/v8/finance/chart/EURUSD=X?period1=1785456000&period2=1786233600&interval=1d&events=history`

That is a URL with the exact window baked into it. A reader a year from now does not have to guess which session you took, reconstruct your date range, or trust that the page still defaults to the same view — they paste the endpoint and get *your* numbers back. Most provenance tables are an assertion that the data came from somewhere; yours is an instruction for reproducing it.

| Criterion | Score |
|---|---|
| Data quality & provenance | 50 / 50 |
| Model resolves cleanly | 32.9 / 33 |
| Lab cross-check | 17 / 17 |
| **Total** | **100 / 100** |

*(The provenance detector scored this 45/50 because it counts distinct source vendors and you used one. That is a limitation of the detector, not of the memo — you cite a single vendor with exact endpoints, per-input observation timestamps, and documented derivations for all ten inputs, which is stronger than three vendors named in passing. Corrected to full marks by hand.)*

**What else you did well**

- **You showed the proxy derivation as arithmetic, not as a claim.** `XEON.DE` is an accumulating euro overnight-rate index, not a rate — so you took two dated NAV observations and annualised them: `(149.8600006104 / 149.5690002441)^(365/30) − 1 = 2.3930221422%`. Both observations are dated, the exponent is stated, and the result is checkable. Anyone can disagree with the *choice* of proxy, but nobody can be confused about what you did with it.
- **The five-day EURUSD window.** 1.1507 / 1.1532 / 1.1557 / 1.1525 / 1.1562. This is what lets a reader judge whether your single close is representative or a spike — you closed on the high of the week, and because you published the window, that is visible rather than hidden.
- **The lab reconciliation is the best one in the cohort.** You found a USD 3,077.61 gap on the option legs, traced it to premium timing (the lab deducts the USD 81,818.18 premium today; your workbook deducts its USD 84,895.80 settlement-date value), and showed that subtracting the financing cost from the lab figure lands exactly on yours. I recomputed it: 81,818.18 × 1.03761528 = 84,895.80, difference 3,077.61 — to the cent.
- **And then you refused to change the workbook.** "No option formula was changed," because your committed Stage 2 spec requires `FV_PREM_PUT`. That is the correct call and the hard one: the course's own tool disagreed with you and you held your position on documented grounds rather than deferring to the tool. Diagnosing a difference as a *convention* rather than an *error* is the whole skill here.
- **Every figure in the memo ties.** I recomputed the CIP forward independently: 1.1712757519 against your 1.1712757520, forward proceeds USD 4,791,582.62, money-market proceeds identical to the cent, put net USD 4,645,025.70. Nothing is off.

**The one thing to fix — your put and call cannot both cost 2.00 cents**

You carried `PREM_PUT = PREM_CALL = 0.0200` forward from Stage 3, and you set `K_PUT = K_CALL = S0_in = 1.1562030315`. Both decisions are individually defensible. Together they assert an arbitrage.

Put-call parity fixes the *spread* between a put and a call struck at the same level:

```
C − P = (F0_in − K) / DF_USD
      = (1.1712757519 − 1.1562030315) / 1.03761528
      = 0.014526 USD/EUR
```

Your own model says the forward sits 1.51 cents above spot. A call struck at spot is therefore 1.51 cents in-the-money *forward*, and must cost about **1.45 cents more than the put** — roughly USD 59,400 on this receivable. Setting both to 0.0200 says the market charges the same for the two, which cannot hold while your forward holds.

This does not damage the recommendation — the call overlay is not a receivable hedge and you say so. But the two premiums are now the only numbers in the workbook that contradict another number in the same workbook, which is exactly the kind of thing a reviewer pulls on. The fix is structural rather than a re-quote: derive `PREM_CALL` from `PREM_PUT` through parity in the Inputs tab, so it can never drift from your forward again. One of your classmates did this and it is the single best modelling decision anyone made this stage.

**To push it further**

- **`R_USD` is a 13-week rate on a 365-day leg.** You documented `^IRX` honestly as a proxy and explained why — Yahoo had no clean one-year ticker. Fair. But FRED publishes `DGS1`, the 1-Year Treasury constant-maturity yield, free and without registration, and it is the matching tenor. It was about 4.01% that week against your 3.71%. Pushed through your own CIP formula that moves the forward from 1.171276 to 1.174709 — about **USD 14,000** on this receivable. Tenor mismatch is a bigger error than vendor choice, and the fix costs you one source swap.
- **`models/builds/2026-08-12-Armann-market-data.md` is a stray.** It is a 55-word fragment of the five-day close table, sitting in the workbook folder rather than `data/`. Your real memo is `data/2026-08-08-Armann-market-data.md`. Delete the fragment — two files with the same apparent purpose is how a reader ends up reading the wrong one.

**One process note**

Your Stage 2 and Stage 3 reviews came to you as GitHub *Issues*, because I had no push access to this repo at the time. You've since added me as a collaborator, so this one arrives the way it is meant to — as a Pull Request, with the review attached to the files and commentable in context. Thank you for sorting that out; it is the channel the rest of the cohort has been using and it makes the back-and-forth much better.

**Next — Stage 5**

You already have the hardest ingredient: a documented, defensible disagreement with the course tool over premium timing. Hand your spec and this memo — nothing else — to a fresh LLM and see whether it independently arrives at settlement-date premium treatment or falls into the lab's convention. Whichever way it goes tells you something real about whether your spec carries the rule or your head does. Then hand-verify at least three outcomes with the arithmetic written out, and write the recommendation in a CFO's voice.

— Treasury

---

### How to work this review — professional workflow

Treat this PR the way an analyst treats feedback from Treasury — a review is a proposal to engage with, not a checklist to rubber-stamp:

1. **Read it yourself first.** Understand each point and form your own view before changing anything. Disagreeing *with a documented reason* is a legitimate, senior response.
2. **Stress-test it with an LLM (pushback pass).** Paste this review and your spec into your AI assistant and ask it to (a) explain anything you're unsure of more deeply, and (b) argue the *other side* — where might the reviewer be wrong, and what would you give up by making each change. You're building judgment, not just executing edits.
3. **Decide, then draft the changes with the LLM.** For the points you accept, have the AI help implement them — you specify exactly what and why. Your spec is the prompt; precise in, correct out.
4. **Verify — non-negotiable.** Re-run your own checks (`scripts/recalc.py`, the parity tie-out, sensitivity continuity, no error cells) and confirm the numbers before you commit. An AI will hand you a confident wrong edit; verification is what makes the result *yours*.
5. **Close the loop on the PR.** Reply in the thread with what you changed, what you pushed back on and why, then commit and push. Writing down the reasoning is exactly how this works on a real team.

*This is the same human-in-the-loop discipline the whole project is built on: the LLM drafts, you edit and verify, and you own the result.*
