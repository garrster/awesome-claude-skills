# CLAUDE.md — AI Assistant Guide for awesome-claude-skills

## Repository Purpose

This is a community-curated directory of Claude Skills — tools and extensions for Claude Code and AI agents. It is a **pure documentation repository** with no source code, build system, or dependencies. The entire content lives in `README.md`.

## Repository Structure

```
awesome-claude-skills/
├── README.md       # The entire curated list (single source of truth)
└── CLAUDE.md       # This file
```

There are no package managers, build tools, test suites, linters, CI scripts, or configuration files to maintain.

## Content Structure (README.md)

The README is organized into 14 sections with a Table of Contents:

| Section | Description |
|---|---|
| Document Skills | Word, PDF, PowerPoint, Excel, presentations |
| Development & Code Tools | Git, CI/CD, AWS, testing, UI/UX, crypto |
| Data & Analysis | CSV, SQL databases, Kaggle, Twitter scraping |
| Scientific & Research Tools | Bioinformatics, materials science, deep research, paper search |
| Writing & Research | Article extraction, content writing, genealogy |
| Learning & Knowledge | Knowledge networks, iterative learning |
| Media & Content | YouTube, video, images, TTS, EPUB |
| Health & Life Sciences | Health assistant, DNA analysis |
| Collaboration & Project Management | Linear, Jira, Confluence, Google Workspace |
| Security & Web Testing | OWASP, fuzzing, static analysis, PII redaction |
| Utility & Automation | File organization, invoicing, LinkedIn |
| Collections | Curated bundles of 25–169 skills |
| Articles & Blog Posts | Research papers on the skills ecosystem |
| Contribution / Contact | How to contribute |

## Skill Entry Format

Every skill entry follows this exact format:

```markdown
- [skill-name](https://github.com/owner/repo) - One-line description of what the skill does.
```

Rules:
- Use a Markdown list item (`-`)
- Link text is the skill/repo name (kebab-case or Title Case)
- Link target is the GitHub URL (or homepage for non-GitHub tools)
- Description is a single sentence ending with a period
- Description focuses on **what the user can do** with the skill, not implementation details
- Keep descriptions concise — typically under 20 words for simple skills, up to ~40 words for multi-feature skills

## How to Add a New Skill

1. Identify the correct category based on the skill's primary use case
2. Add the entry in alphabetical order within the category (not strictly enforced, but preferred)
3. Follow the entry format above exactly
4. Do not add duplicate entries — search for the repo URL or skill name first
5. Do not create new categories unless the skill genuinely doesn't fit any existing one

## Key Conventions

- **No trailing spaces** after list items
- **No blank lines** between list items within a section (blank lines are only between sections)
- Section headers use `##` with emoji prefix (e.g., `## 📄 Document Skills`)
- The Table of Contents at the top must be updated if a new section is added
- The security tip (`>[!Tip]`) near the top should not be moved or modified

## Contribution Workflow

This repository uses a standard GitHub fork-and-PR model:

1. Fork the repo
2. Add or modify entries in `README.md`
3. Submit a Pull Request targeting `main`
4. Maintainer (`@BehiSecc`) reviews and merges

There are no automated tests or linters — review is purely human/manual.

## Development Branch

Active development happens on feature branches. The current documentation branch is:
`claude/add-claude-documentation-TThZT`

Push changes to this branch, not to `main` directly.

## What NOT to Do

- Do not create source code files, scripts, or configuration files unless explicitly asked
- Do not restructure the README categories without maintainer approval
- Do not remove existing skill entries without a clear reason
- Do not add promotional language or subjective claims to descriptions
- Do not create new files beyond `README.md` and `CLAUDE.md`
- Do not add a `package.json`, `Makefile`, or any build system — this repo intentionally has none
