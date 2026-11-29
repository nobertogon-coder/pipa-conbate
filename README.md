# Pipa Combate Online

Jogo multiplayer de pipa em tempo real feito em HTML5 Canvas, Web Audio API e MQTT over WebSocket, pronto para rodar no GitHub Pages ou Render.

## Arquivos do Repositório
- `index.html`: Jogo completo (lobby, física de vento, rabiola articulada, debique, relógio com áudio sintetizado, relo entre jogadores reais e convite via WhatsApp).
- `render.yaml`: Configuração automática de deploy estático no Render.

## Como publicar no GitHub e Render
1. Suba `index.html`, `render.yaml` e `README.md` para a branch `main` de um repositório no GitHub.
2. No painel do Render, clique em **New +** > **Blueprint** (ou **Static Site**), conecte o repositório e conclua o deploy.
