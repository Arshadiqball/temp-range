# temp-range

People setting a sampling temperature as a whole number.

Temperature is an integer from 0 to 2.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/temp-range
```

Manual:

```bash
cp -r skills/temp-range ~/.claude/skills/temp-range
```

## Command

```bash
python skills/temp-range/scripts/check.py check skills/temp-range/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
