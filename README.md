# seat-option-pick

Travelers picking a seat the app actually offered.

The seat is one of the offered options.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/seat-option-pick
```

Manual:

```bash
cp -r skills/seat-option-pick ~/.claude/skills/seat-option-pick
```

## Command

```bash
python skills/seat-option-pick/scripts/check.py check skills/seat-option-pick/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
