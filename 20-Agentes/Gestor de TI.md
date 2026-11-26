---
tipo: agente
---
# 🧑‍💼 Gestor de TI

Processo conduzido pelo [[JARVIS]] (subagentes não podem chamar outros subagentes no Claude Code,
então o diretor faz a coordenação).

Ciclo:
1. **Ideia** do Gabriel → [[PO]] escreve a tarefa em `30-Dev/Tarefas/` com critérios de aceite.
2. [[Dev]] implementa num branch do repositório indicado em [[Repositórios]].
3. [[QA]] testa contra os critérios. Se falhar, abre bug em `30-Dev/Bugs/` e devolve ao [[Dev]].
4. Repete 2–3 até passar (máx. 3 voltas; depois disso, chama o Gabriel).
5. Pedido de merge entra na [[Fila de Aprovação]].

Detalhes: [[Fluxo de Desenvolvimento]]. Comando: `/nova-ideia`.
