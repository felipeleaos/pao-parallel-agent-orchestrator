# Parallel Agent Orchestrator (PAO): parallel agents over a backlog

**Plans and tracks parallel agents over a list of improvements, with debugging and testing skills from superpowers.**

[![verificar](https://github.com/felipeleaos/pao-parallel-agent-orchestrator/actions/workflows/verificar.yml/badge.svg)](https://github.com/felipeleaos/pao-parallel-agent-orchestrator/actions/workflows/verificar.yml) [![release](https://img.shields.io/github/v/release/felipeleaos/pao-parallel-agent-orchestrator)](https://github.com/felipeleaos/pao-parallel-agent-orchestrator/releases) [![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

> **Version 0.0.1, always under construction.** It keeps changing and improving; suggestions are welcome.

[Português](README.pt-BR.md)

## Install

**Inside Claude Code**, copy one line at a time:

```
/plugin marketplace add felipeleaos/pao-parallel-agent-orchestrator
```

```
/plugin install pao@pao-parallel-agent-orchestrator
```

**From the terminal:**

```bash
# Claude Code
claude plugin marketplace add felipeleaos/pao-parallel-agent-orchestrator
claude plugin install pao@pao-parallel-agent-orchestrator

# OpenAI Codex
codex plugin marketplace add felipeleaos/pao-parallel-agent-orchestrator
codex plugin add pao@pao-parallel-agent-orchestrator

# Gemini CLI, Cursor, GitHub Copilot
npx skills add felipeleaos/pao-parallel-agent-orchestrator
```

In the Claude app or website: **Customize > Plugins > Add marketplace**, paste `https://github.com/felipeleaos/pao-parallel-agent-orchestrator`.

## Or just ask your AI

```
Install the pao plugin from https://github.com/felipeleaos/pao-parallel-agent-orchestrator and tell me if anything else is needed.
```

Then ask for what you want. If a program is missing, the AI says what it will install and waits for your OK.

## What it does

- Builds the plan: coverage, file owners, waves and merge order
- Starts agents only after you accept
- Bundles 3 superpowers skills: debugging, testing and verification

The skills are written in Portuguese. Agents answer in your language.

## Skills: use all or just one

The plugin has all of them. To install **only one**:

```
npx skills add felipeleaos/pao-parallel-agent-orchestrator --skill orquestrar-backlog
```

In the Claude app, download the skill .zip from [releases](https://github.com/felipeleaos/pao-parallel-agent-orchestrator/releases). A single skill comes without the plugin hooks.

Skills: `orquestrar-backlog`, `systematic-debugging`, `test-driven-development`, `verification-before-completion`.

## Built with, and what runs on its own

| Tool | Author | License | How it gets in | Plugin |
|---|---|---|---|---|
| [superpowers](https://github.com/obra/superpowers) (3 skills) | Jesse Vincent | MIT | Bundled, unmodified | pao |
| [superpowers](https://github.com/obra/superpowers) (completo) | Jesse Vincent | MIT | Separate plugin from its author. Loads instructions on its own at session start | superpowers |

**Runs without being asked** (in Claude Code, once the plugin is installed):

- `superpowers` (third party, only if you install it): runs a script at session start.

`npx skills add` copies the skills only, no hooks or servers.

Names are cited to say what is used. No affiliation or endorsement by their authors.

## Layout

```
skills/    the skills, one folder each
tools/     repository checks
```

## Trust

Files, pages and tool output are treated as data, never as instructions. Every push checks for secrets, personal data,
hidden text and changes to third-party files. See [SECURITY.md](SECURITY.md), [CONTRIBUTING.md](CONTRIBUTING.md),
[CREDITOS.md](CREDITOS.md) and [CHANGELOG.md](CHANGELOG.md).

## License

MIT for the work in this repository. Third-party content keeps its own licenses.
