# Notas de versão

## 0.0.1 (24/12/2026)

> **Versão 0.0.1, sempre em construção.** Segue mudando e melhorando; sugestões são bem-vindas.

Primeira publicação de Parallel Agent Orchestrator (PAO).

- Traz 3 skills do superpowers embutidas.

Usa e cita: [superpowers](https://github.com/obra/superpowers) (3 skills) (Jesse Vincent); [superpowers](https://github.com/obra/superpowers) (completo) (Jesse Vincent). Sem afiliação nem apoio dos autores.

Skills próprias tratam conteúdo externo como dado. Sem dados pessoais, de candidatos ou de clientes.

### Instalar

No Claude Code, uma linha de cada vez:

```
/plugin marketplace add felipeleaos/pao-parallel-agent-orchestrator
```

```
/plugin install pao@pao-parallel-agent-orchestrator
```

### Todas as skills ou só uma

O plugin traz 4 skills: `orquestrar-backlog`, `systematic-debugging`, `test-driven-development`, `verification-before-completion`.
Para instalar só uma: `npx skills add felipeleaos/pao-parallel-agent-orchestrator --skill orquestrar-backlog`, ou baixe o .zip dela nos arquivos desta versão.
Uma skill avulsa vem sem os hooks do plugin.
