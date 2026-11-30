---
name: changelog
description: Creates or updates CHANGELOG.md from the commit history. Use when the user asks for a changelog or release notes.
---

# Commit Coach: changelog

1. Ask (or infer with `git tag --list`) which tag or commit to start from.
2. Get the commits with `git log <since>..HEAD --pretty=format:"%h %s"`.
3. Group them by type following the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format:

```
## [version] - YYYY-MM-DD
### Added      (feat)
### Fixed      (fix)
### Changed    (refactor, perf)
### Documentation (docs)
```

## Rules
- Rewrite each entry in plain language for the end user; do not copy the message verbatim if it is cryptic.
- Skip `chore`, `ci` and `style` commits unless they affect the user.
- If the commits do not follow Conventional Commits, classify them by their content.
- Write to `CHANGELOG.md`, adding the new version at the top without deleting previous ones.
