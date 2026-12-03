# header-review

People reviewing the security headers a response will send.

Every header is on the approved list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/header-review
```

Manual:

```bash
cp -r skills/header-review ~/.claude/skills/header-review
```

## Command

```bash
python skills/header-review/scripts/check.py check skills/header-review/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
