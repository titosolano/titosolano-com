@AGENTS.md

## Claude Code only
- `.claude/` is its **own git repo** (`titosolano/titosolano-claude-config`), ignored by this one. Project skills:
  `project`, `animate`.
- `.claude/settings.json` (in that repo) enables the `titosolano-handbook` plugin and blocks the claude.ai Webflow,
  Composio and Semrush connectors (they hold clients' accounts; this site doesn't use them). Write ClickUp tasks with
  `titosolano-handbook:task-writing`.
- `.claude/settings.local.json` (git-ignored): `additionalDirectories`. Machine paths: `CLAUDE.local.md`.
- No local MCP servers, no scheduled tasks.
