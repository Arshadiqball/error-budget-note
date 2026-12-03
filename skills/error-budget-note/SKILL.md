---
name: error-budget-note
description: "Every number is already in the budget note. Use when writing an error budget, a reliability note, or a burn line."
license: MIT
---

# Error budget note

Every number in the draft is already in the notes.

This is for People stating the remaining error budget. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the notes. Use only numbers that appear there.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "notes": "The budget allows 4 failed checks this month.",
  "draft": "We can afford 4 failed checks this month."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the note it came from.

Ask: Ship it, or change it?
