---
tipo: agentes
---
# 🤖 Time de Agentes

```
                 [[JARVIS]] (diretor, lê a Central e distribui)
                     │
     ┌───────────────┼────────────────┐
[[Gestor de TI]]  [[Social Media]]  [[Tráfego Pago]]
 ├ [[PO]]
 ├ [[Dev]]
 └ [[QA]]
```

## Como eles colaboram
- **Memória única:** todos leem e escrevem neste vault. Ninguém guarda contexto "na cabeça".
- **Consulta entre agentes:** um agente lê as notas do outro. Exemplos:
  - [[Tráfego Pago]] usa os criativos aprovados em `40-Marketing/Aprovados/`.
  - [[Social Media]] consulta as tarefas do [[Dev]] para anunciar novidades do produto.
  - [[PO]] consulta os relatórios de [[Tráfego Pago]] para priorizar o que os clientes pedem.
- **Passagem de bastão:** o status no frontmatter diz quem age em seguida
  (ex.: `status: aguardando-qa` → o [[QA]] pega).
- **Aprovação:** tudo que sai para o mundo passa pela [[Fila de Aprovação]].

## Onde ficam as instruções de verdade
Os prompts dos agentes estão em `.claude/agents/` (pasta oculta no Obsidian).
Estas notas são o "mapa" para você ver no grafo.
