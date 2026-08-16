# Formato da spec (`docs/context/` + `AGENTS.md`)

Contrato que o `roadmap-sdd` lê. Não é o ROADMAP. Não é ficha de conteúdo.

Nomes canônicos (na raiz do **projeto alvo**):

```text
AGENTS.md
docs/context/00-project-brief.md
docs/context/01-information-architecture.md
docs/context/02-content-model.md
docs/context/03-tech-stack.md
docs/context/04-design-system.md
docs/context/05-editorial-guidelines.md
docs/context/06-roadmap-briefing.md
```

Se o autor já tiver equivalentes com outro slug, atualizar no lugar e apontar no `AGENTS.md`. Não duplicar.

## Catálogo (quais arquivos criar)

| Arquivo | Quando |
|---|---|
| `00-project-brief.md` | **Sempre** |
| `06-roadmap-briefing.md` | **Sempre** |
| `AGENTS.md` | **Sempre** (raiz) |
| `03-tech-stack.md` | Sempre que houver (ou haverá) ferramenta, formato de arquivo ou stack |
| `01-information-architecture.md` | Há pastas de conteúdo, app com telas, ou horizonte de site |
| `02-content-model.md` | Caderno, fichas, notas, collections — campos como fonte de verdade |
| `04-design-system.md` | UI no agora **ou** no horizonte documentado |
| `05-editorial-guidelines.md` | O projeto é caderno/notas com voz e regra de revisão humana |

Não criar arquivo só “para ter 00–06”. No `AGENTS.md`, listar só os que existem e dizer o papel de cada um.

## Camadas (não misturar)

| Camada | Onde | O que é |
|---|---|---|
| Spec do **projeto** | `docs/context/` | Brief, IA, schema, stack, visual, voz, briefing do ROADMAP |
| Operação | `AGENTS.md` | O que o agente lê antes de mudar o repo; aponta para a spec |
| Execução | `ROADMAP.md` | Lista SDD — **outra skill** |
| Conteúdo do autor | ex. `content/` | Notas/fichas reais; não copiar para `docs/context/` |

## `00` — Project brief

Obrigatório: o que é; por que existe; para quem é **agora**; como avança; escopo dentro/fora **agora**; critério de sucesso; **Horizonte (não é o foco agora)**.

Uma página densa. Sem datas de entrega. Sem SEO/tráfego como sucesso.

## `01` — Arquitetura de informação

Duas camadas explícitas: **agora** (pastas, relações) e **horizonte** (sitemap/produto, se houver). Não criar pastas vazias no repo “para completar o site”. Cross-links: uma fonte de verdade, sem lista duplicada.

## `02` — Modelo de conteúdo

Fonte de verdade dos campos. Rascunho vs revisado (flag **só o autor** marca verdadeira). Valores não confirmados: `pendente`. Campo novo no arquivo da nota exige atualizar este `02` primeiro.

## `03` — Stack

Tabela **agora** vs **quando** (critério para passar, não data). Não scaffoldar o “quando” para desbloquear o “agora”. Fork de stack = pendente no `06`, não escolha do modelo.

## `04` — Visual

Direção **do produto/site quando existir**. Não bloqueia o artefato agora. Hex/token novo = decisão do autor. Não aplicar no código nesta conversa.

## `05` — Editorial

Voz; como entra uma nota; o que o agente não marca; templates de densidade se houver fichas/guias.

## `06` — Briefing para o ROADMAP

**Não é o roadmap.** Instrução para o modelo que for **gerar ou atualizar** `ROADMAP.md`.

Obrigatório:

- Restrições do **este** projeto (solo, agora vs horizonte, o que é fase, o que é nota lateral). Pesam mais que a ordem óbvia de construir produto.
- Formato esperado do `ROADMAP.md` (prompts mestre, uma tarefa, aceite testável, um commit em Conventional Commits, PARAR em fork) — alinhado ao `roadmap-sdd`, adaptado ao alvo.
- O que o roadmap **não** deve fazer.

Se o `roadmap-sdd` estiver no fluxo do autor, dizer isso aqui em uma linha. Não colar um ROADMAP inteiro.

## `AGENTS.md` (raiz)

Obrigatório: o que é o projeto (uma frase + ponte para o `00`); spec vs execução (`docs/context/` vs `ROADMAP.md`); lista dos docs de contexto que **existem**; regras que o agente não quebra; o que fazer se pedirem para avançar o projeto (seguir o ROADMAP **se existir**; se não existir, não inventar plano — apontar `06` / `roadmap-sdd`).

Não resumir o `00` no `AGENTS.md` — mandar ler.

## Esqueletos

Copiar de `assets/`, preencher, apagar placeholder. Exemplo de densidade (domínio fictício): [exemplo.md](exemplo.md).
