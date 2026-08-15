# AGENTS.md

Este repositório **é a skill** `spec-sdd`, não um projeto que consome a skill.

Gera spec (`docs/context/` + `AGENTS.md`) para **outros** repositórios. Não gera `ROADMAP.md`. Não gere `docs/context/` neste repo a menos que o autor peça explicitamente.

## O que ler

| Arquivo | Quando |
|---|---|
| [README.md](README.md) | Visão humana, instalação resumida |
| [docs/install.md](docs/install.md) | Passos de instalação |
| [docs/usage.md](docs/usage.md) | Como a skill é usada no projeto alvo |
| [docs/contributing.md](docs/contributing.md) | Como alterar a skill |
| [skills/spec-sdd/SKILL.md](skills/spec-sdd/SKILL.md) | Instruções do agente **consumidor** |
| [skills/spec-sdd/references/](skills/spec-sdd/references/) | Formato, restrições, exemplo |
| [skills/spec-sdd/assets/](skills/spec-sdd/assets/) | Esqueletos copiados pelo consumidor |

Não invente briefing de produto para *este* repo. A spec da skill está nos arquivos acima.

## Layout (não desfazer)

Pacote no padrão [Agent Skills](https://agentskills.io/specification):

```text
README.md                 humano
AGENTS.md                 modelos neste repo
LICENSE
docs/                     documentação humana
skills/spec-sdd/          skill instalável
  SKILL.md
  references/
  assets/
```

- `SKILL.md` fica em `skills/spec-sdd/`, **não** na raiz.
- Links no `SKILL.md`: um nível (`references/arquivo.md`, `assets/arquivo.md`).
- Docs humanas: `docs/`. Não mover formato/restrições/exemplo para `docs/`.

## Editar a skill

1. Quando usar / fluxo / fora de escopo → `skills/spec-sdd/SKILL.md`.
2. Catálogo e seções dos 00–06 → `references/formato.md` e os esqueletos em `assets/` na mesma mudança (ou no commit seguinte).
3. Restrições default → `references/restricoes.md`.
4. Densidade → `references/exemplo.md` (domínio **fictício**).
5. Instalação / uso humano → `docs/` e o README.

Manter `SKILL.md` curto. Description: o que faz **e** quando usar; não esvaziar gatilhos (`spec`, `docs/context`, `briefing`, `AGENTS.md`).

Não relaxar restrições. Não virar `roadmap-sdd`, Spec-Kit, nem grill-me.

## Fora de escopo neste repo

- Gerar ROADMAP de outro projeto
- Scaffold de site ou notas de conteúdo
- Escolher fork de produto “para ter default”
- Copiar o AgentHub para um alvo

## Commits

Uma preocupação por commit. Não amend, não force push, não `--no-verify`, salvo o autor pedir. Mensagem em português, 1–2 frases no porquê.
