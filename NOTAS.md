# Notas do projeto (para qualquer chat novo ler primeiro)

App pessoal de inglês do Marlon (brasileiro, iniciante, fala por voz com a IA). Respostas em português do Brasil, curtas e simples. Só uso pessoal.

## Como é
- Um único `index.html` (JS e CSS embutidos). Publicado no GitHub Pages: https://marlon13963-svg.github.io/Ingl-s-APP/
- Estado salvo em `localStorage["ingles-marlon-v2"]`. Chave do Gemini em `localStorage["gemini-key"]` (o usuário cola no app; nunca guardar no repositório).
- Deploy: `git push` na branch `main`, publica em 1 a 2 minutos.

## O que já tem
- Trilha A1 a B1.2 (301 frases em unidades), nivelamento, testes de checkpoint, prova completa (leitura, uso, escuta, fala), treino de sons, shadowing, escrita guiada e conversa com a Teacher (Gemini).
- Repetição espaçada (1 dia, 3 dias, ~7, ~16; erro volta em 10 min) e reforço dentro da sessão.
- Fala rápida do inglês americano em todas as frases (gonna, wanna, ligações ‿, T virando D).
- Toque na palavra: tradução (dicionário offline de 503 palavras, Gemini para o resto), salvar e revisar.
- Escuta com voz humana: lista `HUMAN` (~60 frases do Tatoeba), tocada por link `https://audio.tatoeba.org/sentences/eng/{id}.mp3`; só conta a escuta quando o som realmente toca.

## Próximo passo pedido
Baixar os mp3 do Tatoeba para uma pasta `audio/` no repositório, trocar os links pelos arquivos locais e manter o link do Tatoeba como reserva. (O chat anterior não alcançava o PC do Marlon.)

## Outras pendências
- Mais frases com voz humana; A1 ainda sem gravação humana; vídeos curtos com legenda; conteúdo até B2.
- O Marlon ainda precisa trocar a chave do Gemini que colou num chat.
