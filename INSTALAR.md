# Como instalar o Parallel Agent Orchestrator (PAO)

Antes, veja [o que vem de terceiros e o que roda sozinho](README.pt-BR.md).

## Claude Code

```
/plugin marketplace add felipeleaos/pao-parallel-agent-orchestrator
```

```
/plugin install pao@pao-parallel-agent-orchestrator
```

Pelo terminal: `claude plugin marketplace add felipeleaos/pao-parallel-agent-orchestrator` e `claude plugin install pao@pao-parallel-agent-orchestrator`.
Atualizar: `claude plugin marketplace update pao-parallel-agent-orchestrator` e `claude plugin update pao@pao-parallel-agent-orchestrator`.

## Claude no site, app e Cowork

**Customize > Plugins > Add marketplace**, cole `https://github.com/felipeleaos/pao-parallel-agent-orchestrator` e instale.
Uma skill só: baixe o .zip na página de [releases](https://github.com/felipeleaos/pao-parallel-agent-orchestrator/releases) e envie em
**Plugins > Add > Upload plugin** ou **Customize > Skills > Upload a skill**. Precisa de execução de código ligada.
Skills que usam programas do seu computador pedem Claude Code ou Cowork.

## OpenAI Codex

```
codex plugin marketplace add felipeleaos/pao-parallel-agent-orchestrator
codex plugin add pao@pao-parallel-agent-orchestrator
```

## Gemini CLI, Cursor, GitHub Copilot e outros

```
npx skills add felipeleaos/pao-parallel-agent-orchestrator -a gemini-cli -a cursor -a github-copilot
```

Sem Node: copie a pasta de cada skill para `~/.agents/skills/` (Gemini CLI e Codex), `~/.claude/skills/` (Claude)
ou `~/.copilot/skills/` (Copilot).

Skills: orquestrar-backlog, systematic-debugging, test-driven-development, verification-before-completion.

## O que foi testado

Claude Code e Codex CLI, a partir de pasta local. Site e app do Claude, Gemini CLI, Cursor e Copilot seguem a
documentação e não foram executados.
