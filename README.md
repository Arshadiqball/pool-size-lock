# pool-size-lock

People setting a connection pool from the capacity note.

The pool size is the number in the capacity note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pool-size-lock
```

Manual:

```bash
cp -r skills/pool-size-lock ~/.claude/skills/pool-size-lock
```

## Command

```bash
python skills/pool-size-lock/scripts/check.py check skills/pool-size-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
