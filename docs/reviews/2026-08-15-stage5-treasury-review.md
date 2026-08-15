# Stage 5 review — solar importer LLM analysis & validation · Treasury sign-off

Alex — start with the mechanics, because they cost you real points before I intervened. The automated first pass scored this stage a **70**. It read your validation doc, counted **zero** comparison-table rows and **zero** hand-verified outcomes, and floored the grade. That reading was wrong, and I corrected it to **88** by hand.

Here is why it happened. Your comparison table and hand calculations are written as tab-separated plain text:

```
Input	Supplied text		Workbook
FC\_AMT	EUR 4,090,909.09	Same
```

Rendered on GitHub, that is not a table — it collapses into a run-on line, and the backslashes before the underscores show up literally. A markdown table needs pipes:

```
| Input | Supplied text | Workbook |
|---|---|---|
| `FC_AMT` | EUR 4,090,909.09 | Same |
```

You did the work. It was simply invisible to anything reading the file, and it would be equally invisible to a manager skimming your repo. Formatting is not decoration at this level — it is whether your analysis can be found.

| Criterion | Score |
|---|---|
| LLM execution & comparison | 21 / 25 *(restored from 16.8)* |
| Hand verification | 23 / 25 *(restored from 11.2)* |
| Recommendation & executive voice | 21.5 / 25 |
| Spec retrospective | 17 / 17 *(restored from 8.5)* |
| Repo polish | 4.8 / 8 |
| **Total** | **88 / 100** |

**What you did well — and why it matters**

- **You future-valued the option premium, and most of the cohort did not.** Your put outcomes ($4,645,026 floor, $4,881,522 at +5%) only reconcile if the $81,818.18 premium is carried forward at `R_USD`: `81,818.18 × 1.0376152782 = $84,895.60`, and `4,729,921 − 84,896 = $4,645,025` ✓. That is the correct treatment — the premium is paid today, the proceeds arrive in a year — and several classmates who wrote longer documents got it wrong.
- **Your money-market chain proves parity to the dollar.** `4,090,909.09 / 1.0242625856 = 3,994,004.22` → `× 1.1562030315 = 4,617,879.79` → `× 1.0376152782 = $4,791,582.62`, against a forward of `4,090,909.09 × 1.171275752 = $4,791,582.62` ✓. Identical to eight figures. You also gave the right explanation for the apparent mismatch against the sheet — *"Excel just rounds it, appearance-wise… the workbook still stores the decimals in the memory"* — which is a display-versus-value distinction a lot of people never internalize.
- **Your retrospective found the failure mode that matters most.** *"It actually would output that it passed all validation, but there were discrepancies that it chose to ignore."* A model that reports a clean validation over numbers that do not reconcile is far more dangerous than one that errors out, because it removes the very signal you were relying on. That single observation is why I restored this criterion to full marks.
- **You disclosed AI assistance at the point of use.** *"(Table made with the help of ChatGPT)."* Attribution attached to the specific artifact, not a blanket disclaimer at the end. That is the standard.
- **Your recommendation reasons about the shape of the distribution.** *"I would rather trust guaranteeing a win than trying to play with a 1/3 scenario either way"* — informal, but it is the right instinct: you are choosing certainty over a symmetric bet, which is what a hedging mandate asks for.

**The one substantive correction — those input gaps are not rounding**

Your comparison table lists:

| Input | Supplied text | Workbook |
|---|---:|---:|
| `S0_in` | 1.1000 | 1.156203 |
| `R_USD` | 4.00% | 3.71% |
| `R_FC` | 5.18% | 2.39% |
| `K_PUT` | 1.1000 | 1.156203 |

And your diagnosis: *"What we see is a lot of difference in rounding, which can cause a difference."*

These are not rounding. `R_FC` differs by **279 basis points** — more than double. Spot differs by 5.1%. Rounding is what happens in the sixth decimal place; this is two runs using **entirely different input sets**.

What actually happened is diagnosable from your own numbers: the LLM was working from your **Stage 2 placeholder** values (spot 1.10, the illustrative rates), while your workbook uses the **Stage 4 live** market data. Either the documents you supplied still contained the placeholders, or the model anchored on the spec's worked example and never picked up the live memo. Both are real, common failure modes — one of your classmates traced exactly this and it was the best finding in the cohort.

This matters because the diagnosis is the graded skill. "Rounding" implies the two runs agree and differ only in precision, which licenses you to trust both. They do not agree: given a EUR interest rate of 5.18% against a USD rate of 4.00%, covered interest parity puts the forward *below* spot, and the entire hedge comparison inverts. The LLM was not less accurate than your workbook, as your closing line says — it was solving a different problem with different data, and saying so is the finding.

The corollary is your other conclusion: *"the workbook was far more accurate than putting information into a google gemini chat."* You cannot conclude that from this evidence. You never ran a like-for-like test.

**A genuinely ambiguous point worth knowing about — your notional**

Your exposure is EUR 4,090,909.09, which is $4,500,000 ÷ 1.10. Your classmates on this same scenario used EUR 4,500,000.

I want to be clear that this is **not marked against you**: the scenario brief literally reads *"Receivable: $4,500,000 receivable in 1 year"*, and reading that dollar sign at face value is defensible. But follow it through, because the reasoning is the interesting part: if the receivable really is a fixed **USD** 4,500,000, then there is no currency exposure at all and nothing to hedge — the whole exercise dissolves. The exposure exists precisely because the amount is fixed in *euros* and the dollar value floats. So the brief's `$` has to be read as naming the foreign-currency amount.

There is a second-order issue too. Having converted at 1.10, your EUR notional is now pinned to a **Stage 2 placeholder spot** that you later replaced everywhere else with 1.156203. Your model is hedging a euro amount derived from a rate the model no longer uses. If you had kept the USD reading, the notional should have moved to `4,500,000 / 1.156203 = EUR 3,892,053` when the live data landed. This is worth raising with me next time you hit an ambiguous brief — the resolution is usually a one-line question, and asking it is the professional move.

**Two repo-practice items**

1. **Commit the raw LLM output.** Your validation doc points at a Google Doc URL for the Part 1 transcript. That link is not in the repo, may not be readable by anyone you share this with, and can be edited or deleted after the fact — so it cannot serve as evidence. Save the transcript as `analysis/2026-08-14-Armann-raw-llm-output.md` and link it relatively, the way your classmates did.
2. **Repo polish — 3.2 points.** `LICENSE` and the one-line repository description are both missing; those are the entire gap. Both take under two minutes.

Last thing, and it is small but it accumulates: `Foward`, `Sensititvy`, `signifigantly`, `guarenteeing`. Four typos in a 586-word memo addressed to a CFO. Run a spell-check before the final commit — on a document this short, that density is the first thing a senior reader notices, and it costs you credibility you have actually earned on the numbers.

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
