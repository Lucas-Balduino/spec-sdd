# Contribuir

Leia [AGENTS.md](../AGENTS.md) antes de editar.

## Onde mudar o quê

| Mudança | Arquivo |
|---|---|
| Gatilhos, fluxo, fora de escopo | `skills/spec-sdd/SKILL.md` |
| Catálogo e seções | `skills/spec-sdd/references/formato.md` + `assets/` |
| Restrições default | `skills/spec-sdd/references/restricoes.md` |
| Densidade | `skills/spec-sdd/references/exemplo.md` |
| Esqueletos | `skills/spec-sdd/assets/` |
| Instalação / uso humano | `docs/` + `README.md` |
| Modelos neste repo | `AGENTS.md` |

Se `formato.md` mudar seções obrigatórias, atualize o esqueleto correspondente.

## Regras

- `SKILL.md` curto; detalhe em `references/` ou `assets/`.
- Links a partir do `SKILL.md`: um nível.
- `name` = `spec-sdd`, igual à pasta da skill.
- Exemplo: domínio **fictício**.
- Não relaxar restrições. Não virar gerador de ROADMAP.

## Testar

1. Instale `skills/spec-sdd/` como skill pessoal ([install.md](install.md)).
2. Num projeto **sem** `docs/context/`, peça a spec. Confira: `00`, `06`, `AGENTS.md`; forks `(pendente)`; **nenhum** ROADMAP nesta conversa.
3. Peça “gera o ROADMAP” no mesmo projeto e confirme que **esta** skill não assume o lugar do `roadmap-sdd`.

## Commits

Uma preocupação por commit. Mensagem em português, 1–2 frases no porquê.
