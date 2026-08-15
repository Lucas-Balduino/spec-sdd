# Instalação

A skill instalável é a pasta `skills/spec-sdd/` (precisa de `SKILL.md` com `name` e `description`). README, AGENTS.md e `docs/` deste git **não** precisam ir para o diretório de skills do agente.

## CLI (`npx skills add`)

```bash
npx skills add Lucas-Balduino/spec-sdd
```

Global, só Cursor:

```bash
npx skills add -g -a cursor Lucas-Balduino/spec-sdd
```

URL completa:

```bash
npx skills add https://github.com/Lucas-Balduino/spec-sdd
```

Listar sem instalar:

```bash
npx skills add Lucas-Balduino/spec-sdd --list
```

Companheira (depois da spec): [roadmap-sdd](https://github.com/Lucas-Balduino/roadmap-sdd).

```bash
npx skills add Lucas-Balduino/roadmap-sdd
```

## Cursor

### Skill pessoal (todos os projetos)

Windows:

```text
%USERPROFILE%\.cursor\skills\spec-sdd\
```

macOS / Linux:

```text
~/.cursor/skills/spec-sdd/
```

Copie o **conteúdo** de `skills/spec-sdd/` para essa pasta (`SKILL.md` na raiz de `spec-sdd/`).

```bash
git clone https://github.com/Lucas-Balduino/spec-sdd.git
# copiar skills/spec-sdd → ~/.cursor/skills/spec-sdd
```

### Skill de projeto

No repositório **em que** você vai gravar a spec:

```text
.cursor/skills/spec-sdd/SKILL.md
```

## GitHub Copilot / VS Code

Projeto: `.github/skills/spec-sdd/`, `.agents/skills/spec-sdd/` ou `.claude/skills/spec-sdd/`  
Pessoal: `~/.agents/skills/spec-sdd/` ou `~/.copilot/skills/spec-sdd/`

## Claude Code

Projeto: `.claude/skills/spec-sdd/`  
Pessoal: `~/.claude/skills/spec-sdd/`

## Conferir

1. A pasta instalada contém `SKILL.md`, `references/` e `assets/`.
2. Frontmatter com `name: spec-sdd` e `description` não vazia.
3. Num projeto **sem** `docs/context/`, pedir a spec e ver 00, 06 e `AGENTS.md` — e **nenhum** `ROADMAP.md` novo nesta conversa.
