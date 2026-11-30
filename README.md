# Commit Coach

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Code Plugin](https://img.shields.io/badge/Claude%20Code-plugin-orange.svg)](https://docs.claude.com/en/docs/claude-code)

A [Claude Code](https://docs.claude.com/en/docs/claude-code) plugin that improves your Git workflow. It writes commit messages, READMEs, changelogs and pull request descriptions from your **actual code and history**, not from guesses.

![Commit Coach demo](assets/demo.gif)

*Illustrative animation of the `/commit-coach:commit` flow.*

## Features

| Skill | What it does |
|---|---|
| `/commit-coach:commit` | Reads your staged diff and proposes a [Conventional Commits](https://www.conventionalcommits.org/) message. If the change mixes unrelated work, it suggests splitting it into several commits. |
| `/commit-coach:readme` | Inspects your project (structure, dependencies, scripts) and generates a clear README with installation, usage and project layout. |
| `/commit-coach:changelog` | Builds a [Keep a Changelog](https://keepachangelog.com/) style `CHANGELOG.md` from your commit history, grouped by type. |
| `/commit-coach:pr` | Drafts a pull request title and description: what changed, why, and how to test it. |

## Installation

Install it from this repository as a plugin marketplace:

```text
/plugin marketplace add RaulGalera/commit-coach
/plugin install commit-coach@commit-coach
```

Or try it locally without installing:

```bash
git clone https://github.com/RaulGalera/commit-coach.git
claude --plugin-dir ./commit-coach
```

## Usage

Stage your changes, then run:

```text
/commit-coach:commit
```

Claude analyzes the diff, shows the proposed message, and asks for confirmation before running `git commit`.

The other skills work the same way:

```text
/commit-coach:readme      # generate or improve README.md
/commit-coach:changelog   # update CHANGELOG.md since the last tag
/commit-coach:pr          # draft a pull request description
```

## Design principles

- **Grounded in the diff.** Messages describe what really changed. Nothing is invented.
- **You stay in control.** Claude always asks before committing, overwriting a file or opening a PR.
- **No noise.** No signatures or co-author trailers are added unless you ask for them.

## Project structure

```text
commit-coach/
├── .claude-plugin/
│   ├── plugin.json          # plugin manifest
│   └── marketplace.json     # lets you install straight from this repo
├── skills/
│   ├── commit/SKILL.md
│   ├── readme/SKILL.md
│   ├── changelog/SKILL.md
│   └── pr/SKILL.md
├── assets/demo.gif
├── LICENSE
└── README.md
```

## Contributing

Issues and pull requests are welcome. Each skill is a single Markdown file in `skills/`, so improving a prompt or adding a new skill is a small change.

## License

[MIT](LICENSE) © 2026 Raul
