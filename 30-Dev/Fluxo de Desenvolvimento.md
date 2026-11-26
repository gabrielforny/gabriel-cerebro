---
tipo: processo
---
# 🔁 Fluxo de Desenvolvimento

| Status da tarefa | Quem age | Próximo status |
|---|---|---|
| `ideia` | [[PO]] escreve a tarefa | `pronta-para-dev` |
| `pronta-para-dev` | [[Dev]] implementa no branch `tarefa/<id>-<slug>` | `aguardando-qa` |
| `aguardando-qa` | [[QA]] testa | `aprovada-qa` ou `bug` |
| `bug` | [[Dev]] corrige o bug em `30-Dev/Bugs/` | `aguardando-qa` |
| `aprovada-qa` | Gabriel aprova o merge na [[Fila de Aprovação]] | `concluido` |

Regras:
- Id da tarefa: `T-AAAAMMDD-NN` (ex.: `T-20261126-01`).
- Bugs: `B-<id da tarefa>-NN`, com link para a tarefa.
- No máximo 3 voltas Dev ↔ QA; depois o [[JARVIS]] chama o Gabriel.
- O Dev nunca faz push direto em `main`/`master` nem deploy em produção.
