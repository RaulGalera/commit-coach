---
name: readme
description: Generates or improves a project's README.md by analyzing its real structure. Use when the user asks for a README or wants to document their repository.
---

# Commit Coach: README

1. Explore the project: folder tree, `package.json`, `requirements.txt`, `pom.xml`, `Dockerfile`, scripts, etc.
2. Work out what the project does, which technologies it uses and how to run it. Read the main code if needed.
3. Generate a `README.md` with these sections (skip any that do not apply):
   - Title and one-sentence description
   - Features
   - Tech stack
   - Requirements
   - Installation
   - Usage (with real command examples)
   - Project structure
   - License

## Rules
- Only use commands that actually exist in the project. Do not invent scripts.
- If information is missing (screenshots, demo URL), leave a `<!-- TODO: ... -->` marker instead of making it up.
- If a README already exists, show what you would change and ask for confirmation before overwriting it.
