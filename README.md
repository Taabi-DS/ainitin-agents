# ainitin-agents

Claude Code plugin with 8 subagents: `ainitin` (PM lead) and `ainitin-rnd`, `ainitin-assistant`,
`ainitin-scrummaster`, `ainitin-uiux`, `ainitin-developer`, `ainitin-qa`, `ainitin-marketing`.

## Install on a new computer

In Claude Code:

```
/plugin marketplace add <github-username>/ainitin-agents
/plugin install ainitin-agents@ainitin-agents
```

Restart Claude Code, then run `/agents`. Plugin agents are named `ainitin-agents:<agent>`.

## Update

Edit files in `plugins/ainitin-agents/agents/`, bump `version` in `plugin.json`, push,
then on each computer run `/plugin marketplace update ainitin-agents`.

## Notes

- Do not install this plugin on a computer that also has these agents in `~/.claude/agents`, or they will show up twice.
- The QA agent's Playwright browser server is in `.mcp.json` and needs Node.js 18+. It starts through
  `scripts/playwright-mcp.js`, which works on Windows, macOS and Linux. On a Linux server with no display it runs
  headless Chromium; install it once with `npx -y @playwright/mcp@0.0.83 install-browser chrome-for-testing`
  (the standalone `npx playwright install` can fetch a different Chromium build than the MCP expects).

## Agents (v1.4.2, 18)

Product team: `ainitin` (PM lead), `ainitin-rnd`, `ainitin-assistant`, `ainitin-scrummaster`, `ainitin-uiux`,
`ainitin-developer`, `ainitin-qa`, `ainitin-marketing`.

Vision AI engineering team: `architect`, `backend-engineer`, `frontend-engineer`, `ml-cv-engineer`, `security-engineer`,
`devops-sre`, `code-reviewer`, `debugger`, `tech-writer`, `brand-designer`. They are written for the `vision-ai-final` repo and its
`CLAUDE.md` (Flask + CV engines on a GPU server). `ainitin` delegates to them.

`skills/` holds the design skills from github.com/emilkowalski/skills (MIT, licence included) used by `ainitin-uiux`
and `brand-designer`.

`skills/` also holds engineering skills wired into the subagents (each agent's "Engineering skills" section lists its own):
- 14 from github.com/addyosmani/agent-skills (MIT, `skills/LICENSE-addyosmani-agent-skills.txt`): spec-, source-, constraint- and doubt-driven development, documentation and ADRs, API and interface design, observability, CI/CD, security and hardening, deprecation and migration, context engineering, shipping and launch, accessibility, performance.
- 8 from github.com/JuliusBrussee/caveman (Apache-2.0, `skills/LICENSE-caveman.txt` and `skills/NOTICE-caveman.txt`): caveman (terse voice, opt-in), verify-and-stop, investigate-first, surgical-patch, safe-refactor, lean-build, caveman-commit, caveman-review. Skills only: Caveman's CLI, proxy, hooks, MCP server and cloud are not included and must not be installed (telemetry and prompt routing to a third party).
Skills already covered elsewhere (TDD, debugging, planning, code review, simplification) were left out to avoid duplicates.

Flow: `ainitin` -> `architect` -> `ainitin-uiux` -> `backend-engineer` / `frontend-engineer` / `ml-cv-engineer`
-> `ainitin-qa` -> `code-reviewer` + `security-engineer` -> `devops-sre` -> `tech-writer`.

Every agent carries a "Token discipline" section (search before reading, trimmed test output, short handoffs); `ainitin` also writes briefs and asks for handoffs in the `caveman` voice. Reports to people stay in plain sentences.
