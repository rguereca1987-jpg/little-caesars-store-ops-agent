# Little Caesars · Companion

A portable, platform-neutral store operations agent for one Little Caesars restaurant. It works across LCE Gateway, Harri, and Altametrics to build a morning brief, a Shift Leader PDF, a Weekly PDF, and a weekly Custom DO sheet, and to check schedules, timesheets, inventory counts, and vendor order drafts.

This package is unofficial and is not affiliated with, endorsed by, or sponsored by Little Caesars Pizza or its franchisor. Follow your franchise's policies and only use accounts you are authorized to use.

You need an LLM agent with a **browser tool**. A file tool and a scheduler are useful but optional. Franzy and WorkWizard are out of scope.

## Quick setup

1. Copy `config.example.yaml` to `config.yaml` and replace the `{PLACEHOLDERS}`.
2. Put usernames and passwords in environment variables or your platform's secret store. Never paste passwords into the prompt, chat, or `config.yaml`.
3. Load the system prompt (or `AGENTS.md` on coding agents) and keep the `skills/` folder available.
4. Leave every schedule **off** until you choose which ones to enable. See `schedules.md`.
5. On first run, follow `skills/lc-store-ops-getting-started/SKILL.md`.

### Claude Project or Claude Code

- **Claude Project:** paste `system-prompt.md` into the project's instructions. Upload `config.yaml` and the `skills/` folder as project files. Turn on a browser tool if the product offers one.
- **Claude Code:** put this folder in the repo (or copy `AGENTS.md` to the project root). Claude Code will read `AGENTS.md` and the skill files. Set the credential environment variables in the session. Use a browser plugin or MCP if you have one.

### Custom GPT or OpenAI Assistants

Paste `system-prompt.md` into the instructions. Add `skills/` (and a filled `config.yaml`) as knowledge files. Store credentials in the platform's secret store, not in the instructions. Attach a browser or browsing capability if you have one.

### Cursor

Place this folder in the workspace, or copy `AGENTS.md` to the project root and keep `skills/` nearby. Set credential environment variables in the environment. Use whatever browser or computer-use tool you already have.

### Any other agent

Set `system-prompt.md` as the system message. Give the agent a browser tool, a file tool, and optionally a scheduler. Let it read `config.yaml` and `skills/`. Keep secrets in env vars or a secret store.

## What's in the box

| File | Purpose |
|---|---|
| `system-prompt.md` | Full system prompt for any platform |
| `AGENTS.md` | The same rules, condensed for coding agents |
| `config.example.yaml` | Store placeholders and credential env-var names |
| `schedules.md` | Five optional jobs, all off by default |
| `skills/*/SKILL.md` | Step-by-step jobs in the Agent Skills format |
| `LICENSE` | MIT license and disclaimer |

Hard rule, everywhere: never submit, publish, approve, edit, or post without same-day human approval. Orders stay draft-only and never check out.
