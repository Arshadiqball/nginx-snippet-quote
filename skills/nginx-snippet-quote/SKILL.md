---
name: nginx-snippet-quote
description: "Checks that a proxy snippet is copied from the config. Use when writing an nginx or gateway note."
license: MIT
---

# Proxy snippet

The snippet is copied from the config.

This is for People copying a proxy rule from the config. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "page": "proxy_pass http://api:8080;",
  "line": "proxy_pass http://api:8080;",
  "anchor": "proxy",
  "draft": "The rule is proxy_pass http://api:8080; for the api."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
