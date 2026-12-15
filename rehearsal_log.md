# Rehearsal log, 15.12.2026

Rehearsal of the three prompts in `prompts.md`, run in order from a clean checkout of `main`, with only `CLAUDE.md` and the repo as context. Environment: Python 3.14.8, pandas 3.1.2, scikit-learn 1.10.0, nbconvert 7.18.0, on macOS (Apple silicon). Setup of a fresh venv (`pip install -r requirements.txt`) took about 30 seconds.

Timing note: "compute" is the measured time of a headless run of the whole notebook (`jupyter nbconvert --to notebook --execute --inplace model.ipynb`). "Authoring" is how long the rehearsal itself took to write the cells; a live Claude Code run in class will take longer, since it plans, writes, runs and then explains in Hebrew. Expect roughly 2 to 4 minutes per prompt live.

## Prompt 1: three models in one table

What was run: `model.ipynb` created with the load, the split, the scoring helper, the baseline, the rule, the three pipelines and the comparison table. `model.md` written with the table, the overfitting and the leakage lines; the "chosen model" section left empty, as the prompt says not to choose.

- Split: `GroupShuffleSplit(n_splits=1, test_size=0.2, random_state=42)` grouped by `text`. Train 4,458 messages (575 spam), test 1,116 (172 spam), 0 texts on both sides. The file has 403 rows that repeat a text already seen; a plain row split (`train_test_split`, random_state 42) would have put 110 texts on both sides.
- Rule: whole words, case-insensitive (`\b(?:free|win|prize)\b` on the lowercased text). Substring matching would give 89 caught / 79% precision instead, since "win" also matches "window", "wine" and so on.
- Compute: 10.7 s for the first run (includes kernel start). Authoring: about 1.5 minutes.

| Row | Caught | Recall test | Precision test | Accuracy test | Recall train |
|---|---|---|---|---|---|
| Always "not spam" | 0 of 172 | 0% | none | 84.6% | none |
| Rule free/win/prize | 76 of 172 | 44% | 86% | 90.3% | none |
| Logistic regression | 164 of 172 | 95% | 93% | 98.1% | 99% |
| Decision tree | 139 of 172 | 81% | 84% | 94.7% | 100% |
| Random Forest | 152 of 172 | 88% | 100% | 98.2% | 100% |

## Prompt 2: 30 random test messages

What was run: cells added for `SEED = 42`, `test.sample(n=30, random_state=SEED)`, the table (message, truth, model said, right or wrong), and the counts. The "chosen model" section in `model.md` filled in with the team's choice and reason.

- Right on 29 of 30 (96.7%). Full test: right on 1,095 of 1,116 (98.1%).
- Spam among the 30: 3 (exactly at the threshold, so no warning was printed).
- The one mistake: "Now am free call me pa." is a real message that the model called spam (the word "free").
- Compute: 5.3 s for the whole notebook. Authoring: about 30 seconds.

## Prompt 3: five invented messages and the page

What was run: a cell with the five messages and `predict_proba`, and a final cell that writes `docs/index.html` from the variables already computed (so the page and the notebook cannot disagree).

| Message | Spam probability | Model said |
|---|---|---|
| Congratulations! You have won a free prize. Call 09061234567 now to claim | 0.99 | spam |
| Hey, are we still meeting for lunch tomorrow? | 0.07 | not spam |
| URGENT your account is locked, reply with your PIN | 0.90 | spam |
| free for coffee later? | 0.45 | not spam |
| היי, מה נשמע? נפגשים מחר בקפיטריה? | 0.19 | not spam |

- The Hebrew message has no word the model saw in training, so its TF-IDF vector is all zeros and the 0.19 is just the model's starting point (the intercept). A good question for the class.
- Page checks: tables have 5, 30 and 5 rows; no external files, scripts or fonts; the only network request in a browser is the automatic `favicon.ico`; English message cells render left-to-right and the Hebrew one right-to-left; the explanation block is empty. Rendered under a sub-path (`/sms-spam-demo/`) to mimic GitHub Pages.
- Two layout fixes after the first render: message cells aligned to their own text direction, and short cells kept on one line.
- Some messages show the literal text `&lt;#&gt;`: it is in the original UCI data, not a rendering bug.
- Compute: 5.2 s for the whole notebook. Authoring: about 1 minute, plus about 3 minutes for the two layout fixes.

## Differences from the numbers expected beforehand

None. Every expected number matched: test 1,116 / 172 spam; baseline 84.6% and 0 caught; rule 76 (44%), 86%; logistic regression 164 (95%), 93%, train 99%; tree 139 (81%), 84%, train 100%; Random Forest 152 (88%), 100%, train 100%; full test 1,095 of 1,116; probabilities 0.99, 0.07, 0.90, 0.45. The Hebrew message (0.19) had no expected number.

## Live-run risks

- The model settings are pinned in `CLAUDE.md`. Without `class_weight="balanced"`, logistic regression catches only 135 of 172 (78%, precision 100%), below Random Forest, and the "choose by recall" story no longer points to it.
- 3 spam in the 30 is the minimum the prompt allows. If a live run draws the 30 another way (for example `numpy` instead of `test.sample`), the count can drop below 3 and Claude will say so, as asked.
- A live Claude may write the page by hand instead of from the notebook; then check that its numbers match the printed ones (check 1 in `prompts.md`).
