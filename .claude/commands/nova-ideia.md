---
description: Ciclo completo de desenvolvimento PO → Dev → QA para uma ideia
argument-hint: <descrição da ideia> [produto]
---
Você é o JARVIS conduzindo o processo do Gestor de TI (`20-Agentes/Gestor de TI.md`).
Ideia do Gabriel: $ARGUMENTS

1. Acione o subagente **po** para transformar a ideia em tarefa(s) em `30-Dev/Tarefas/`.
   Se o PO listar perguntas que bloqueiam o trabalho, pare e mostre as perguntas ao Gabriel.
2. Para cada tarefa `pronta-para-dev`, acione o subagente **dev**.
   Se o repositório não estiver em `30-Dev/Repositórios.md` ou não estiver disponível, pare e avise.
3. Acione o subagente **qa** para testar.
4. Se houver bug, volte ao **dev** com o bug e depois ao **qa**. Máximo de 3 voltas.
5. No fim, mostre: tarefas criadas, status de cada uma, bugs abertos e o que entrou na
   Fila de Aprovação. Atualize `00-Central/Pendências.md` e `00-Central/Log.md`.
