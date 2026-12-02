# nginx-snippet-quote

People copying a proxy rule from the config.

The snippet is copied from the config.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/nginx-snippet-quote
```

Manual:

```bash
cp -r skills/nginx-snippet-quote ~/.claude/skills/nginx-snippet-quote
```

## Command

```bash
python skills/nginx-snippet-quote/scripts/check.py check skills/nginx-snippet-quote/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
