# Parallel Agent Orchestrator (PAO): agentes em paralelo

**Planeja e acompanha agentes em paralelo sobre uma lista de melhorias.**

[![verificar](https://github.com/felipeleaos/pao-parallel-agent-orchestrator/actions/workflows/verificar.yml/badge.svg)](https://github.com/felipeleaos/pao-parallel-agent-orchestrator/actions/workflows/verificar.yml) [![release](https://img.shields.io/github/v/release/felipeleaos/pao-parallel-agent-orchestrator)](https://github.com/felipeleaos/pao-parallel-agent-orchestrator/releases) [![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

> **Versão 0.0.1, sempre em construção.** Segue mudando e melhorando; sugestões são bem-vindas.

[English](README.md)

**Para quem:** Quem desenvolve e tem uma lista de melhorias para várias frentes.

## Instalar

**Dentro do Claude Code**, copie uma linha de cada vez:

```
/plugin marketplace add felipeleaos/pao-parallel-agent-orchestrator
```

```
/plugin install pao@pao-parallel-agent-orchestrator
```

Outros sistemas: [INSTALAR.md](INSTALAR.md).

## Só peça para a sua IA

```
Instale o plugin pao de https://github.com/felipeleaos/pao-parallel-agent-orchestrator e me diga se precisa de mais alguma coisa.
```

Depois é só pedir o que você quer. Se faltar algum programa, a IA diz o que vai instalar e espera o seu ok.

## O que faz

- Monta o plano: cobertura, donos de arquivo, ondas e ordem de merge
- Só dispara depois do seu aceite
- Traz 3 skills do superpowers: depuração, testes e verificação

## Como pedir

- "/orquestrar-backlog"

## Precisa de

Claude Code com sessões na nuvem.

## Limites

Versão nova, ainda sem uso real. Cada agente gasta o seu limite.

## Skills de outros autores, sem alteração

- [obra/superpowers](https://github.com/obra/superpowers), de Jesse Vincent (MIT): systematic-debugging, verification-before-completion, test-driven-development

## Skills: use todas ou só uma

O plugin traz todas. Para instalar **só uma** (no Claude Code, Codex, Cursor e outros):

```
npx skills add felipeleaos/pao-parallel-agent-orchestrator --skill orquestrar-backlog
```

No app do Claude, baixe o .zip da skill em [releases](https://github.com/felipeleaos/pao-parallel-agent-orchestrator/releases). Uma skill avulsa vem sem os hooks do plugin.

| Skill | O que faz | Funciona sozinha |
|---|---|---|
| `orquestrar-backlog` | Planeja agentes em paralelo | sim |
| `systematic-debugging` | Depuração com método (superpowers) | sim |
| `test-driven-development` | Teste antes do código (superpowers) | sim |
| `verification-before-completion` | Verificar antes de dizer que terminou (superpowers) | sim |

## O que vem de terceiros e o que roda sozinho

| Ferramenta | Autor | Licença | Como entra | Plugin |
|---|---|---|---|---|
| [superpowers](https://github.com/obra/superpowers) (3 skills) | Jesse Vincent | MIT | Embutidas, sem alteração | pao |
| [superpowers](https://github.com/obra/superpowers) (completo) | Jesse Vincent | MIT | Plugin separado, direto do autor. Carrega instruções sozinho ao abrir a sessão | superpowers |

**Roda sem você pedir** (no Claude Code, ao instalar o plugin):

- `superpowers` (de terceiros, só se você instalar): roda um script ao abrir a sessão.

`npx skills add` copia só as skills, sem hooks nem servidores.

Nomes citados para dizer o que é usado. Não há afiliação nem apoio dos autores.

## Estrutura

```
skills/    as skills, uma pasta cada
tools/     verificações do repositório
```

Se ajudou, uma estrela ajuda outras pessoas a encontrar.
