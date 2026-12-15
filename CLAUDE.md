# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A teaching demo for the Ariel enrichment course (Hebrew-speaking students from all faculties, most of them not programmers), not a production project. The question: "is this SMS message spam?" on the SMS Spam Collection (`data/sms_spam.csv`, 5,574 messages, 747 of them spam; two columns: `text`, and `spam` with values `yes`/`no`; committed to the repo). The data is text on purpose: until now the class has only seen tables of numbers.

The repo is shown live in class. `prompts.md` lists, in order, the exact prompts used to build it and what students should check after each one. Changes to the repo should stay reproducible from those prompts. Students read the answers: answer them in Hebrew.

`main` is the start state: data, docs, and a placeholder `docs/index.html` so the GitHub Pages URL works before the live build. The `ready` branch holds a rehearsed, finished run of the three prompts as the instructor's backup; do not read from it or copy from it unless asked.

## Environment and commands

```bash
# Setup (one time)
python3 -m venv venv_sms-spam-demo
source venv_sms-spam-demo/bin/activate
pip install -r requirements.txt

# Run
source venv_sms-spam-demo/bin/activate
jupyter notebook

# Re-run a notebook headless (check it executes top to bottom)
jupyter nbconvert --to notebook --execute --inplace model.ipynb
```

There are no tests, linter or build. Notebooks run from the repo root (they read `data/sms_spam.csv` by relative path). Read the CSV with plain `pd.read_csv`; it has a header and no missing values.

## Data decisions that must stay consistent

- The split unit is the message TEXT. 403 rows repeat a text already seen, so all copies of a text sit on one side only: `GroupShuffleSplit(n_splits=1, test_size=0.2, random_state=42)`, grouped by `text`.
- Split before anything else: no counting, vocabulary or rule is built on the whole file.
- 80/20, fixed random state 42.
- The text-to-numbers step (`TfidfVectorizer`) sits inside a scikit-learn pipeline with the model, so it is fitted on train only.
- The three models: `LogisticRegression(max_iter=1000, class_weight="balanced")`, `DecisionTreeClassifier(random_state=42)`, `RandomForestClassifier(n_estimators=200, random_state=42)`, all on the same split.
- Every number is scored on the test set, except the train recall shown next to each model to expose overfitting.
- The 30 messages are drawn from the test set with a fixed seed saved in the code (`random_state=42`), and are never swapped for "better" ones.

## Conventions

- Student-facing prose (markdown files, notebook markdown cells, the page in `docs/`) is in Hebrew; notebook markdown cells are wrapped in `<div dir="rtl">`. Code and comments are in English. English message text shown inside a Hebrew page is set left-to-right.
- Every number written in a markdown file or in the page is copied from what the notebook printed.
- Choosing the model and explaining the gap between the 30 messages and the full test belong to the team: when asked to leave them out, leave them out.
- `docs/index.html` is a single static page served by GitHub Pages from the `docs/` folder: no server, no model running in it, no external files or libraries, relative paths only.
- In student-facing text keep these terms in English, as the class slides do: train, test, baseline, accuracy, recall, precision, overfitting, and the model names logistic regression and Random Forest («עץ החלטה» stays Hebrew). The two mistakes are called «פספוס» (a spam message the model let through) and «התראת שווא» (a real message the model called spam).
- The comparison table's columns, in order: פספוס (מתוך הספאם ב-test), התראת שווא (מתוך ההודעות האמיתיות ב-test), accuracy, recall, precision, recall על ה-train.
- Commit messages are in English.
