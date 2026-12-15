# Rehearsal log, 15.12.2026

Update (same day): prompt 1 was replaced so the comparison table matches the class slides. It now shows the two mistakes as counts, «פספוס» (spam let through) and «התראת שווא» (a real message called spam), followed by accuracy, recall, precision and the train recall, with the English terms fixed in `CLAUDE.md`. `ready` was brought up to date by merging `main`, then the notebook, `model.md` and `docs/index.html` were regenerated from the new prompt 1. Prompts 2 and 3 and their results are unchanged. The table below is the current one.

Second update (same day): by the teacher's decision, students no longer invent messages. Prompt 3 now only builds the page; the invented-messages cells and page section were removed, the page sections renumbered, and the notebook and page regenerated. All other numbers are unchanged.

Rehearsal of the three prompts in `prompts.md`, run in order from a clean checkout of `main`, with only `CLAUDE.md` and the repo as context. Environment: Python 3.14.8, pandas 3.1.2, scikit-learn 1.10.0, nbconvert 7.18.0, on macOS (Apple silicon). Setup of a fresh venv (`pip install -r requirements.txt`) took about 30 seconds.

Timing note: "compute" is the measured time of a headless run of the whole notebook (`jupyter nbconvert --to notebook --execute --inplace model.ipynb`). "Authoring" is how long the rehearsal itself took to write the cells; a live Claude Code run in class will take longer, since it plans, writes, runs and then explains in Hebrew. Expect roughly 2 to 4 minutes per prompt live.

## Prompt 1: three models in one table

What was run: `model.ipynb` created with the load, the split, the scoring helper (misses and false alarms as counts, then accuracy, recall and precision), the baseline, the rule, the three pipelines and the comparison table. `model.md` written with the table, the overfitting and the leakage lines; the "chosen model" section left empty, as the prompt says not to choose.

- Split: `GroupShuffleSplit(n_splits=1, test_size=0.2, random_state=42)` grouped by `text`. Train 4,458 messages (575 spam), test 1,116 (172 spam), 0 texts on both sides. The file has 403 rows that repeat a text already seen; a plain row split (`train_test_split`, random_state 42) would have put 110 texts on both sides.
- Rule: whole words, case-insensitive (`\b(?:free|win|prize)\b` on the lowercased text). Substring matching would give 89 caught / 79% precision instead, since "win" also matches "window", "wine" and so on.
- Compute: 10.7 s for the first run (includes kernel start); 6.7 s for the re-run with the new prompt 1. Authoring: about 1.5 minutes, and about 3 minutes for the new columns and terms.

Test: 1,116 messages, 172 spam and 944 real.

| Row | Misses (of 172 spam) | False alarms (of 944 real) | Accuracy | Recall | Precision | Recall on train |
|---|---|---|---|---|---|---|
| Always "not spam" | 172 | 0 | 84.6% | 0% | none | none |
| Rule free/win/prize | 96 | 12 | 90.3% | 44% | 86% | none |
| Logistic regression | 8 | 13 | 98.1% | 95% | 93% | 99% |
| Decision tree | 33 | 26 | 94.7% | 81% | 84% | 100% |
| Random Forest | 20 | 0 | 98.2% | 88% | 100% | 100% |

## Prompt 2: 30 random test messages

What was run: cells added for `SEED = 42`, `test.sample(n=30, random_state=SEED)`, the table (message, truth, model said, right or wrong), and the counts. The "chosen model" section in `model.md` filled in with the team's choice and reason.

- Right on 29 of 30 (96.7%). Full test: right on 1,095 of 1,116 (98.1%).
- Spam among the 30: 3 (exactly at the threshold, so no warning was printed).
- The one mistake: "Now am free call me pa." is a real message that the model called spam (the word "free").
- Compute: 5.3 s for the whole notebook. Authoring: about 30 seconds.

## Prompt 3: the results page

What was run: a final cell that writes `docs/index.html` from the variables already computed (so the page and the notebook cannot disagree). The page has four sections: the comparison table, the chosen model and why, the 30 messages with the full-test number beside them, and the empty block for the team's explanation.

- Page checks: two tables, with 5 and 30 rows; no external files, scripts or fonts; the only network request in a browser is the automatic `favicon.ico`; English message cells render left-to-right; the explanation block is empty. Rendered under a sub-path (`/sms-spam-demo/`) to mimic GitHub Pages.
- Bidi quirk found with the new terms: a Latin word followed by a colon and a number ("על ה-test: 1,116") renders reversed in the RTL page ("ה-1,116 :test"). The two sentences were reworded so a Hebrew word sits between the Latin term and the number. Watch for this if live Claude writes such a sentence.
- Two layout fixes after the first render: message cells aligned to their own text direction, and short cells kept on one line.
- Some messages show the literal text `&lt;#&gt;`: it is in the original UCI data, not a rendering bug.
- Compute: 5.4 s for the whole notebook. Authoring: about 1 minute, plus about 3 minutes for the two layout fixes.

Teacher's optional live check, NOT part of the prompts (students no longer invent messages; this was dropped from prompt 3 and the page): an earlier rehearsal ran the chosen model on five invented messages, with spam probabilities prize 0.99, lunch 0.07, PIN 0.90, coffee 0.45, Hebrew 0.19 (the Hebrew message has no word seen in training, so 0.19 is just the model's intercept).

## Differences from the numbers expected beforehand

None. The counts for the new prompt 1 matched the independent run: misses / false alarms 172/0, 96/12, 8/13, 33/26, 20/0. Every earlier expected number matched too: test 1,116 / 172 spam; baseline 84.6% and 0 caught; rule 76 (44%), 86%; logistic regression 164 (95%), 93%, train 99%; tree 139 (81%), 84%, train 100%; Random Forest 152 (88%), 100%, train 100%; full test 1,095 of 1,116.

## Live-run risks

- The model settings are pinned in `CLAUDE.md`. Without `class_weight="balanced"`, logistic regression misses 37 of 172 (catches 135, 78%, no false alarms), more than Random Forest's 20, and "fewest misses" no longer points to it.
- The table's column names and the English terms are fixed in `CLAUDE.md`; a live run may still word captions its own way, so check that the two error columns are counts out of 172 and out of 944.
- 3 spam in the 30 is the minimum the prompt allows. If a live run draws the 30 another way (for example `numpy` instead of `test.sample`), the count can drop below 3 and Claude will say so, as asked.
- A live Claude may write the page by hand instead of from the notebook; then check that its numbers match the printed ones (check 1 in `prompts.md`).
