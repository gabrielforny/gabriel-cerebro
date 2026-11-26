---
tipo: processo
---
# 🖼️ Fluxo de Imagens no ChatGPT

Executado pelo **Claude no Chrome** (controla o navegador do Gabriel, já logado no ChatGPT).

## Pré-requisito (Gabriel, uma vez)
No ChatGPT, dentro da pasta/projeto **Gabriel**, ter um projeto por produto
(ex.: "Sensei Manager", "IntelMedic"). Nas instruções de cada projeto, cole o bloco de estilo da
[[Identidade Visual - Sensei Manager]].

## Passo a passo
1. [[Social Media]] escreve o post em `40-Marketing/Rascunhos/` com a seção **Prompt de imagem**.
2. Claude no Chrome abre o ChatGPT → projeto do produto → nova conversa.
3. Cola o prompt e espera a imagem.
4. Tira print e valida com o checklist da identidade visual.
   - Reprovou → pede ajuste específico (máx. 3 tentativas) e anota o motivo no post.
   - Aprovou → baixa a imagem (pede OK ao Gabriel para o download).
5. Salva a imagem no Google Drive (`Marketing/<produto>/<data>`) e coloca o link no post.
6. Muda o status do post para `aguardando-aprovacao` e adiciona na [[Fila de Aprovação]].

## Limites
- Depende do Chrome aberto e da cota de imagens do plano do ChatGPT.
- Leva alguns minutos por imagem. Se o volume crescer, considerar API de imagem.
