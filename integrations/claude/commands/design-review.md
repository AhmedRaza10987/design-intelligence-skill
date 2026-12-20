---
description: Run design-review using the installed Universal Design Intelligence Skill. Resolve the installed package before reading files.
---

The Universal Design Intelligence Skill is installed separately by the skills CLI. First read `.claude/skills/design-intelligence/SKILL.md`, then read `.claude/skills/design-intelligence/commands/design-review.md`. These are project-local default paths for Claude Code. If either file is missing, locate the actual installed `design-intelligence` skill under the configured .claude/skills directory and confirm its path before proceeding. Do not assume `./design-intelligence` exists at the project root. If the core or command file cannot be found, ask the user to install/provide it; do not guess. Follow the core skill's workflow and approval rules.
