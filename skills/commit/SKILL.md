---
name: commit
description: Generates a Conventional Commits message from the current diff. Use when the user wants to make a commit or asks for a commit message.
---

# Commit Coach: commit message

1. Run `git status --short` and `git diff --staged`. If nothing is staged, use `git diff`.
2. Analyze **what** changed and **why**, not just which files were touched.
3. If the diff mixes unrelated changes (for example, a new feature and a style fix), propose splitting it into several commits and say which files belong in each.
4. Write the message in this format:

```
<type>(<optional scope>): <imperative summary, max 72 characters>

<optional body: the reason for the change, not how it was done>
```

Allowed types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`.

## Rules
- Use the imperative mood and no trailing period ("add login", not "added login.").
- Do not invent changes that are not in the diff.
- Show the message to the user and **ask before running `git commit`**.
- Do not add `Co-Authored-By` lines or tool signatures unless the user asks for them.
