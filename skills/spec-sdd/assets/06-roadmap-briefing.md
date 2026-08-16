# 06 — Briefing para gerar o ROADMAP

Este documento **não é o roadmap**. É a instrução para um modelo, lendo `00` aos demais context docs mais este arquivo, produzir ou atualizar `ROADMAP.md` (skill `roadmap-sdd`). As restrições abaixo pesam mais do que a ordem “óbvia” de construir o produto.

## Restrições

- **[Solo / time — o que o autor decidiu.]** Fases sequenciais e pequenas se for solo.
- **[O que é o trabalho agora]** (aprendizado, caderno, MVP de software, etc.). Isso é fase, não custo indireto, se o projeto registra o que foi testado.
- **Artefato útil antes de produto/site**, salvo o autor ter pedido o contrário.
- **Núcleo = [o que o autor já usa].** Horizonte ≠ backlog.
- **Conteúdo/escopo segue o uso real**, não quota.
- **Dogfooding.** Se houver `AGENTS.md`, o ROADMAP não o contradiz.
- **Curadoria / público:** [fechada agora / outro]. Comunidade só como nota de horizonte se o autor não pediu.
- **Sem infra paga ou complexa** no caminho padrão, salvo spec.
- **Site/app só com gate do autor.** DoD mínimo = [o que o autor definiu], não paridade com o horizonte.
- **SDD para modelo menor.** Uma tarefa = um objetivo, docs explícitos, aceite testável, um commit.

## Formato esperado do ROADMAP.md

Lista executável, não ensaio de fases. Alinhar ao `roadmap-sdd`:

- Topo: prompts mestre (agente / autor / continuação), fechar tarefa, decisão do autor, regras permanentes.
- Progresso com checkboxes e tabela de decisões `(pendente)`.
- Fases com objetivo, pronto quando, depende de.
- Cada tarefa: tipo, bloqueio, docs, arquivos permitidos, fazer, fora de escopo, aceite, como testar, commit sugerido em Conventional Commits (`type(id): descrição`).
- **PARAR — decisão do autor** nos forks ainda abertos.
- Seção **Fora do roadmap atual** para o horizonte.

## Decisões ainda abertas

| Tarefa futura (id sugerido) | O que decidir | Registrada |
|---|---|---|
| [ ] | [fork] | `(pendente)` |

## O que o roadmap não deve fazer

- Estimar prazos em datas.
- Usar tráfego/SEO como critério de pronto.
- Tratar horizonte como fase 0.
- Tarefas vagas sem aceite testável.
- Deixar o modelo escolher sozinho um fork importante.
- Gerar a spec de novo no lugar deste `docs/context/`.
