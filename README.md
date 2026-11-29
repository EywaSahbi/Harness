# Harness

> **AI agents:** If you were asked to set up this harness, read [INSTALL.md](INSTALL.md) and follow it step by step.

My preconfigured harness for any AI coding agent (Claude Code, Codex, Cursor, Gemini CLI, Copilot, OpenCode …): the skills, plugins and MCP servers I want on every machine, plus a daily update job. The repo holds no copies, only the setup instructions. The agent pulls everything straight from the upstream repos, so it is always current.

## New machine

Paste this sentence into your agent:

```
Set up my harness: read https://raw.githubusercontent.com/EywaSahbi/Harness/main/INSTALL.md and follow the instructions.
```

Then restart the agent. If you use several agents on the machine, paste the sentence into each one once.

## What gets installed

| Component | What it's for |
|---|---|
| Superpowers | Plan first, then build: brainstorming, plans, tests, review, systematic debugging |
| frontend-design | UIs with their own style instead of the generic AI look |
| Karpathy guidelines | Less overengineering, targeted changes, verified results |
| Context7 | Current library docs instead of outdated knowledge |
| Deep Research | `/research`: thorough web research with several agents |
| claude-md-management | Keeps CLAUDE.md files clean (Claude Code only) |

**Optional** (only on request, for example "also install ui-ux-pro-max from my Harness repo"): ui-ux-pro-max, context-engineering, marketing-skills, trading, watermarks-remover.

## Updates

During setup the agent creates a daily job that updates every component from its upstream repo. Plugins from the official Claude catalog update themselves anyway. The log is at `~/.agents/update-skills.log`.

## Changing the setup

Add the component to the table in [INSTALL.md](INSTALL.md) and write a short note on how to install it. Add the matching row to the table above. Then commit and push.

## Security

The agent runs whatever INSTALL.md says. Only point it at this repo, and don't let anyone else write to it.
