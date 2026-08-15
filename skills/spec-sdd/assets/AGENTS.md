# AGENTS.md

Contexto operacional para qualquer agente trabalhando **neste** repositório. Leia este arquivo inteiro antes de alteração estrutural.

## O que é este projeto

[Uma frase. Não resumir o brief.] Visão completa: `docs/context/00-project-brief.md` — leia-o.

## Spec vs execução

A spec está em `docs/context/`. A lista de execução está em `ROADMAP.md` (quando existir).

Se o autor pediu para avançar o projeto, implementar uma fase, ou “continuar o roadmap”:

- **Com** `ROADMAP.md`: não invente um plano. Siga o **Prompt mestre — agente** no topo. Uma tarefa.
- **Sem** `ROADMAP.md`: não invente um plano. A spec está em `docs/context/` (o `06` é o briefing). Gerar a lista é trabalho do `roadmap-sdd`, não improvisar fases.

## Documentos de contexto (só os que existem)

- `docs/context/00-project-brief.md` — [papel]
- `docs/context/06-roadmap-briefing.md` — restrições se for **alterar** o ROADMAP
- [apagar linhas de arquivos que o catálogo não criou]

`ROADMAP.md` — SDD: prompts mestre, progresso, tarefas, aceite, commit (quando existir).

## Onde está o conteúdo / o código

[Paths. Spec do projeto ≠ conteúdo do autor. Não misturar.]

## Regras que um agente não deve quebrar

- Não tratar horizonte como backlog imediato.
- Não inventar dado não confirmado (usar `pendente`).
- Não marcar revisão humana como verdadeira.
- Não scaffoldar site/app a menos que a tarefa do ROADMAP seja essa.
- Não escolher sozinho fork importante.

## Comandos esperados

```bash
[preencher ou deixar explícito que ainda não há]
```
