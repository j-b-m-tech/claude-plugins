---
name: music
description: Use quando o usuário digitar /music ou pedir trilha sonora, música de fundo, música livre de direitos ou efeitos sonoros para um vídeo, reels, anúncio ou produção. Busca faixas no servidor MCP "music" (free-music-library-mcp), filtra por licença segura e entrega a lista com prévia e texto de crédito pronto.
---

# /music: trilha sonora livre para vídeos

## Como agir
1. Entenda o pedido: clima/mood, gênero, duração aproximada, uso (orgânico, monetizado, cliente/publicidade). Se não disser o uso, assuma **comercial** (o mais seguro). Não faça perguntas se der para buscar já.
2. Busque com a ferramenta `search_music` do servidor **music**. Use termos em inglês (ex.: "epic cinematic", "calm corporate", "upbeat pop"); faça 2–3 buscas com variações se vierem poucos resultados. `list_sources` mostra as fontes ativas.
3. Filtre por licença:
   - **CC0 / Public Domain**: livre.
   - **CC BY**: pode usar, mas o crédito vai obrigatoriamente na descrição/créditos do vídeo.
   - **CC BY-SA**: pode usar, mas o vídeo herda a licença. Avise.
   - **CC BY-NC**: só para uso **não comercial**. Descarte se o uso for comercial/monetizado/cliente.
   - **CC BY-ND**: descarte (não pode cortar/editar).
4. Entregue até 8 opções numa tabela: Nº | Faixa | Artista | Duração | Clima/BPM | Licença | Prévia (link do MP3). Depois, o bloco **Créditos** com o texto `attribution` de cada faixa, pronto para copiar.
5. Se o usuário escolher uma faixa e houver uma pasta do projeto disponível, baixe o MP3 para `audio/` com o nome `artista - faixa.mp3` e salve o crédito em `audio/CREDITOS.txt`.

## Efeitos sonoros
Se o pedido incluir SFX (whoosh, transição, clique, impacto, ambiente), use o Higgsfield: `search_sound_effects` → `preview_sound_effect` → `download_sound_effect` só para os escolhidos.

## Nada serviu?
Ofereça gerar uma trilha sob medida com ElevenLabs (via Composio, compor música) e informe o custo antes de gerar.

## Se o servidor "music" não estiver disponível
O plugin `music` já traz o servidor (`uvx free-music-library-mcp`). Se as ferramentas não aparecerem:
- Confira se o `uv` está instalado na máquina (`uvx --version`). Na nuvem, adicione `pip install uv` ao script de setup do ambiente.
- Para liberar a fonte Jamendo, defina a variável de ambiente `MUSIC_MCP_JAMENDO_CLIENT_ID` (no PC ou nas variáveis do ambiente de nuvem). Sem ela, as outras fontes continuam funcionando.
- Reinicie a sessão do Claude Code depois de mudar algo.
