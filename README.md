# api-path-params

People writing a path from the real parameters.

Every path parameter is in the spec.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/api-path-params
```

Manual:

```bash
cp -r skills/api-path-params ~/.claude/skills/api-path-params
```

## Command

```bash
python skills/api-path-params/scripts/check.py check skills/api-path-params/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
