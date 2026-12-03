# error-budget-note

People stating the remaining error budget.

Every number in the draft is already in the notes.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/error-budget-note
```

Manual:

```bash
cp -r skills/error-budget-note ~/.claude/skills/error-budget-note
```

## Command

```bash
python skills/error-budget-note/scripts/check.py check skills/error-budget-note/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
