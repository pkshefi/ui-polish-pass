# UI Polish Pass

[![skills.sh](https://skills.sh/b/pkshefi/ui-polish-pass)](https://skills.sh/pkshefi/ui-polish-pass)
[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg)](./LICENSE)

Two-phase visual audit across any codebase, then apply approved style-only fixes. Never touches logic.

> Made by **Mohammed Shafeeq (Mosh)** · [mosh.fyi](https://mosh.fyi) · [@pkshefi](https://github.com/pkshefi)

## Install

One command installs globally across every supported agent:

```bash
npx skills add pkshefi/ui-polish-pass --skill ui-polish-pass -g
```

Omit `-g` to install only in the current project. Add `-a <agent>` to target one
agent, for example `-a claude-code`, `-a opencode`, `-a codex`, or `-a cursor`.

### Manual install

Copy the relevant `skills/<name>/` folder into your agent's skills directory.
Global paths: `~/.claude/skills/` for Claude Code, `~/.agents/skills/` for most
other agents. OpenCode also reads `~/.opencode/skills/`.

## Usage

Ask your agent to polish the UI:

> "Run a UI polish pass on this app"
> "Audit typography and spacing across the components"

## Included skills

| Skill | Purpose |
| --- | --- |
| `ui-polish-pass` | See `skills/ui-polish-pass/SKILL.md` |

## License

MIT. No credentials, API keys, or network services are required.
