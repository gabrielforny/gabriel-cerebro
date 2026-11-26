# 🧠 gabriel-cerebro

Segundo cérebro do Gabriel + time de agentes de IA (JARVIS).
É um vault do Obsidian que funciona como **memória compartilhada** entre os agentes.

## Instalação no PC (uma vez)
1. Instale o **Obsidian** (obsidian.md) — grátis.
2. Clone o repositório:
   ```bash
   git clone https://github.com/gabrielforny/gabriel-cerebro.git
   ```
3. No Obsidian: **Abrir pasta como cofre** → selecione `gabriel-cerebro`.
4. Configurações → Plugins da comunidade → instale **Obsidian Git** (sincroniza com o GitHub).
   - Sugestão: auto pull ao abrir e auto commit/push a cada 10 min.
5. (Opcional) Plugins úteis: **Dataview** (consultas nas notas) e **Templater**.
6. Veja o grafo: `Ctrl+G`. As cores por área já vêm configuradas.

## Rodando os agentes
**Opção A — Claude Code (recomendado, incluso no plano pago do Claude)**
```bash
npm install -g @anthropic-ai/claude-code
cd gabriel-cerebro
claude
```
Depois digite `/bom-dia`, `/nova-ideia ...`, `/posts-semana Sensei Manager` etc.

**Opção B — Gemini CLI (camada grátis com conta Google)**
```bash
npm install -g @google/gemini-cli
cd gabriel-cerebro
gemini
```
Ele lê o `GEMINI.md`, que aponta para as mesmas regras.

**Opção C — Claude no navegador (Claude in Chrome)**
Peça ao Claude para trabalhar no repo `gabrielforny/gabriel-cerebro`. É ele quem controla o
navegador (ChatGPT para imagens, Meta Business Suite, Google Ads, Meta Ads).

## Estrutura
| Pasta | Conteúdo |
|---|---|
| `00-Central/` | Central de Comando, Pendências, Fila de Aprovação, Decisões, Log |
| `10-Empresa/` | Perfil profissional e notas de cada produto |
| `20-Agentes/` | Descrição do time e de como eles colaboram |
| `30-Dev/` | Tarefas, bugs e repositórios |
| `40-Marketing/` | Marca, calendário, rascunhos, aprovados, publicados, prompts |
| `50-Trafego/` | Regras e limites, campanhas, relatórios |
| `90-Templates/` | Modelos de notas |
| `.claude/` | Subagentes e comandos do Claude Code |

## Regra principal
Os agentes preparam tudo; **o Gabriel aprova** o que publica, gasta dinheiro ou vai para produção.
Veja `00-Central/Fila de Aprovação.md`.
