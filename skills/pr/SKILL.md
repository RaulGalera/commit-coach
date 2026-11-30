---
name: pr
description: Drafts a pull request title and description from the branch changes. Use when the user is about to open a PR or asks for its description.
---

# Commit Coach: pull request

1. Detect the base branch (usually `main`) and run `git log <base>..HEAD --oneline` and `git diff <base>...HEAD --stat`.
2. Read the important changes to understand the real intent.
3. Generate:

```
Title: <type>: <short summary>

## What changes
- ...

## Why
...

## How to test
1. ...

## Notes
(risks, migrations, pending screenshots)
```

## Rules
- Describe the purpose; do not just repeat the list of files.
- The "How to test" steps must be concrete and runnable.
- Do not open the PR automatically: show the text and wait for confirmation.
- Do not add tool signatures or co-authors unless the user asks for them.
