---
name: spec-sdd
description: Gera ou atualiza docs/context/00–06 e AGENTS.md no formato que o roadmap-sdd espera (brief, agora vs horizonte, briefing 06). Use when the user asks for spec, documentação de contexto, docs/context, briefing, AGENTS.md de projeto, estado do projeto, or preparar para o ROADMAP — not when they ask to generate ROADMAP.md, execute a roadmap task, implement a feature, or use grill-me as a substitute for writing 00–06.
license: MIT
metadata:
  author: Lucas
  version: "1.0"
---

# spec-sdd

Gera **spec de projeto** (`docs/context/` + `AGENTS.md`), não o ROADMAP e não o código. O `roadmap-sdd` lê o que esta skill grava.

Não usar para: gerar `ROADMAP.md`; executar tarefa de um ROADMAP; Spec-Kit / spec de uma feature; grill-me (entrevista sem arquivos) como substituto desta skill; copiar o AgentHub para o alvo.

## Fluxo

1. **Ler o que já existe, não inventar brief.** README, `AGENTS.md`, `docs/context/`, código e notas reais. Se o autor trouxe fatos na conversa, usar; o que não estiver confirmado fica `pendente` ou vira fork.
2. **Tipo de projeto** — caderno/notas vs produto/software vs híbrido. Se não estiver óbvio: entrevistar. **Parar** em forks — não escolher default. Catálogo de arquivos: [formato.md](references/formato.md).
3. **Restrições** — seguir [restricoes.md](references/restricoes.md). Não relaxar.
4. **Escrever ou atualizar** `docs/context/00`–`06` (só os que o catálogo pedir) e `AGENTS.md` na raiz, a partir dos esqueletos em [assets/](assets/00-project-brief.md). Preencher com a spec do **alvo**; não deixar placeholder; não copiar domínio de exemplo. Densidade: [exemplo.md](references/exemplo.md).
5. **Não gerar** `ROADMAP.md` nesta conversa. Não scaffoldar site, não criar pastas vazias de conteúdo, não marcar revisão humana como verdadeira.
6. Se a spec já existir: atualizar alinhado ao que o autor pediu; não substituir por template genérico da internet.

## Decisões do autor

Forks (solo vs time, caderno vs produto, stack, se o site/app começa, cor, o que já foi testado vs só visto): aviso **PARAR — decisão do autor**, **Pergunta**, **Opções**, **Decisão registrada:** `(pendente)`. Não gravar uma escolha no `00`–`06` enquanto estiver pendente — deixar o fork visível no briefing (`06`) e no `AGENTS.md` se o agente futuro precisar parar.

## Fora de escopo desta skill

- Escrever ou atualizar `ROADMAP.md` (isso é o `roadmap-sdd`)
- Implementar código, scaffold, notas de conteúdo
- Inventar URL/comando/licença/hex
- Marcar `revisado_por_curador: true` (ou equivalente humano)
- Completar arquivo “para ter os sete” se o catálogo disser que não se aplica
- Copiar o AgentHub inteiro — só o **formato** e as **restrições**

## Recursos

Ler sob demanda; não carregar tudo de uma vez.

- [restricoes.md](references/restricoes.md) — restrições ao escrever a spec
- [formato.md](references/formato.md) — catálogo 00–06, seções, AGENTS.md
- [exemplo.md](references/exemplo.md) — um `00` no formato (domínio fictício)
- [00-project-brief.md](assets/00-project-brief.md) — esqueletos `00`–`06` e `AGENTS.md` (mesmo diretório `assets/`)
