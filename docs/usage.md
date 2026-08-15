# Uso

A skill **escreve ou atualiza** `docs/context/` e `AGENTS.md`. Não escreve `ROADMAP.md`.

## Quando pedir

No projeto **alvo**:

- “Gera a spec / docs/context no formato SDD”
- “Documenta o estado do projeto para o ROADMAP”
- “Cria o briefing 06 e o AGENTS.md”
- “Prepara o repo para o roadmap-sdd”

Não usar quando o pedido for: gerar o ROADMAP, executar a próxima tarefa, ou só “me entrevista” sem gravar arquivos (`grill-me`).

## O que deve sair

No alvo, conforme o [catálogo](../skills/spec-sdd/references/formato.md):

```text
AGENTS.md
docs/context/00-project-brief.md
docs/context/06-roadmap-briefing.md
# + 01–05 só se aplicarem
```

`00` e `06` **sempre**. Arquivo que o catálogo não pede: não criar “para ter sete”.

## Entrevista

Sem fatos: perguntar (o que é, solo vs time, caderno vs produto, o que já foi testado). **Parar** em forks. Não escolher stack, cor, nem “se o site começa”.

`grill-me` é opcional **antes**, na mesma conversa, se a ideia ainda não senta. Esta skill é quem grava o contrato.

## O que não deve acontecer nesta conversa

- Criar ou reescrever `ROADMAP.md`
- Scaffold, notas de conteúdo, pastas vazias de categoria
- Inventar URL/comando/licença/hex
- Marcar revisão humana como verdadeira
- Copiar o AgentHub (conteúdo) para o alvo

## Depois

No **mesmo** repo, outra conversa: `roadmap-sdd` lê `00`–`06` e escreve `ROADMAP.md`. Sem spec no disco, o `roadmap-sdd` deve parar e mandar rodar esta skill.
