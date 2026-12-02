@AGENTS.md

## Handbook sentinel
This repo needs its handbook plugin (the one in the repo root's `.claude/settings.json` → `enabledPlugins`).
- **No line starting "Installed copy of the" in your context:** the handbook is not loaded in this folder. Say so in
  your first reply and make no changes (files, publishing, tasks, messages) until it is fixed; reading is fine.
  Fix: the `handbook-check` skill from the user's main assistant, or `claude plugin install <plugin> --scope project`
  in this folder, then a restart.
- **A "Handbook check" line says OUTDATED:** say so in one line, then continue; rules added since may be missing.

## Claude Code only
- `.claude/` is its **own git repo** (`titosolano/titosolano-claude-config`), ignored by this one. Project skills:
  `project`, `animate`.
- `.claude/settings.json` (in that repo) enables the `titosolano-handbook` plugin and blocks the claude.ai Webflow,
  Composio and Semrush connectors (they hold clients' accounts; this site doesn't use them). Write ClickUp tasks with
  `titosolano-handbook:task-writing`.
- `.claude/settings.local.json` (git-ignored): `additionalDirectories`. Machine paths: `CLAUDE.local.md`.
- No local MCP servers, no scheduled tasks.
