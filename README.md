# spec-sdd

Skill de agente no [padrão Agent Skills](https://agentskills.io/specification): gera ou atualiza `docs/context/00`–`06` e `AGENTS.md` no contrato que o [roadmap-sdd](https://github.com/Lucas-Balduino/roadmap-sdd) lê. **Não** gera o ROADMAP e **não** implementa código.

Feita para modelos menores e para uso pessoal (caderno / projetos solo). Não é Spec-Kit, nem `grill-me` (entrevista sem arquivos), nem `grill-with-docs` (`CONTEXT.md` + ADRs).

## O que ela faz

No **projeto alvo**:

1. Lê o que já existe (README, código, docs). Não inventa brief.
2. Entrevista o que faltar. **Para** em forks do autor.
3. Escreve só os arquivos do catálogo (sempre `00`, `06`, `AGENTS.md`; `01`–`05` se aplicarem).
4. Distingue **agora** vs **horizonte**. Horizonte ≠ backlog.

Nesta conversa: nenhum `ROADMAP.md`, nenhum scaffold, nenhum dado inventado.

## Pipeline

```text
grill-me (opcional)  →  spec-sdd  →  roadmap-sdd  →  prompt mestre
ideia mole              00–06 + AGENTS   ROADMAP.md       uma tarefa
```

## Instalar

A pasta instalável é `skills/spec-sdd/`. Passos: [docs/install.md](docs/install.md).

```bash
npx skills add Lucas-Balduino/spec-sdd
```

Global, só Cursor:

```bash
npx skills add -g -a cursor Lucas-Balduino/spec-sdd
```

Skill pessoal (Windows): copie `skills/spec-sdd/` para `%USERPROFILE%\.cursor\skills\spec-sdd\`.

## Usar

Num projeto **sem** spec:

> Gera docs/context e AGENTS.md no formato que o roadmap-sdd espera. Entrevista forks. Não escreve o ROADMAP.

Detalhe: [docs/usage.md](docs/usage.md).

## Layout

```text
README.md
AGENTS.md
LICENSE
docs/
skills/spec-sdd/
  SKILL.md
  references/formato.md
  references/restricoes.md
  references/exemplo.md
  assets/00-project-brief.md … 06-roadmap-briefing.md
  assets/AGENTS.md
```

## Arquivos da skill

| Arquivo | Papel |
|---|---|
| `SKILL.md` | Quando usar, fluxo, fora de escopo |
| `references/restricoes.md` | Default ao gravar spec |
| `references/formato.md` | Catálogo e seções |
| `references/exemplo.md` | Densidade (domínio fictício) |
| `assets/` | Esqueletos preenchíveis |

Quem for alterar: [docs/contributing.md](docs/contributing.md) e [AGENTS.md](AGENTS.md).

## Licença

[MIT](LICENSE).
