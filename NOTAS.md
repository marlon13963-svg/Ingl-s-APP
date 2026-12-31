# Notas do projeto (para qualquer chat novo ler primeiro)

App pessoal de inglês do Marlon (brasileiro, iniciante, fala por voz com a IA). Respostas em português do Brasil, curtas e simples. Só uso pessoal.

## Como é
- Um único `index.html` (JS e CSS embutidos). Publicado no GitHub Pages: https://marlon13963-svg.github.io/Ingl-s-APP/
- Estado salvo em `localStorage["ingles-marlon-v2"]`. Chave do Gemini em `localStorage["gemini-key"]` (o usuário cola no app; nunca guardar no repositório).
- Deploy: `git push` na branch `main`, publica em 1 a 2 minutos.

## O que já tem
- Telas: Início (`viewHome`: treino do dia e trilha, com só o nível atual aberto), Treinar (`viewPractice`: escuta, sons, shadowing, pronúncia, palavras, prova, testes, vídeos), Teacher, Progresso (`viewProg`: só a evolução) e Configurações (`viewConf`, no botão do topo: meta, chave, cópia do progresso, plano, metodologia).
- Regras de design: um só botão principal por tela no Início, área de toque de 48 px, texto de apoio com 14 a 15 px, contraste mínimo 4,5:1 (`--btn` é o degradê dos botões). Ícones de botão são SVG em `ICP`/`ico()`; em `h()`, um emoji de `ICE` dentro de botão vira ícone.
- Cópia do progresso: baixar e restaurar em Configurações (sem a chave do Gemini).
- Trilha A1 a B1.2 (301 frases em unidades), nivelamento, testes de checkpoint, prova completa (leitura, uso, escuta, fala, escrita), treino de sons, shadowing, escrita guiada e conversa com a Teacher (Gemini).
- Repetição espaçada (1 dia, 3 dias, ~7, ~16; erro volta em 10 min) e reforço dentro da sessão.
- Ritmo: 6 frases novas por dia, mas a pessoa pode pedir mais (`viewMore`). Freio da bola de neve: com 12 revisões esperando entram 3 novas, com 24 entra nenhuma (`newBase`), e `spreadDay` espalha as revisões pelos dias mais vazios. "Praticar as que já vi" (`sess.free`) não muda a agenda, só o erro volta antes. No fim do treino, se sobrar revisão, `viewSummary` pergunta se quer revisar mais 12 ou deixar para depois.
- Gemini (`gem`): tenta até 5 modelos (flash e flash-lite), começa pelo último que respondeu (`gemini-saude-v1`), chama o próximo em paralelo se passar de 7 s, e deixa de lado por um tempo os que falham.
- Conversa ao vivo (`liveStart`, `liveConnect`, `viewLive`): Gemini Live por WebSocket com a chave do usuário; microfone em PCM 16 kHz, resposta em 24 kHz; reconecta com `sessionResumption`; para em 30 min, com 3 min de silêncio ou 30 s em segundo plano. Funciona com a chave do Marlon (confirmado em 30/12/2026). O roteiro de professora fica em `liveSys` (tema da trilha, frases vistas, palavras que travam, correção em português). Após 12 s de silêncio, o app pede para ela dar o começo da resposta (no máximo 2 vezes seguidas).
- Memória entre as ligações: ao encerrar (mínimo 40 s e 2 falas), `memRun` pede ao Gemini um resumo da transcrição e atualiza `S.mem` (resumo, erros, para rever, domina, pedidos, próxima). Entra no roteiro em `liveSys`. Se falhar, a transcrição fica em `S.memP` e tenta na próxima. Ver e apagar em Configurações. O tema da ligação (`liveUnit`) anda separado da trilha: começa na unidade atual e pula as já feitas por voz (`S.callT`). `trailNews` conta para ela o que ele avançou na trilha desde a última ligação (`S.callSnap`).
- Gravação na conversa por turnos: Cancelar, De novo e Enviar. Nada é enviado sem tocar em Enviar. Nas lições e na prova também há Cancelar gravação.
- Fala rápida do inglês americano em todas as frases (gonna, wanna, ligações ‿, T virando D). Mostra dois jeitos: 💼 educada (`POLITE`: contrações e ligações, ex.: meet‿you) e 🙂/😎 do dia a dia ou bem informal (`FASTRULES`, `VERYINF`, ex.: meet ya).
- Toque na palavra: tradução (dicionário offline de 503 palavras, Gemini para o resto), salvar e revisar.
- Voz humana na trilha: a lista `VOZ` tem 89 gravações do Tatoeba com texto igual ao da frase. `say()` usa a gravação quando existe; senão, a voz do celular (`sayPhone`). O 🐢 é sempre a voz do celular.
- Gravação da fala: `listen()` só termina quando a pessoa toca de novo (ou após 60 s sem fala nova). Se o Chrome fechar numa pausa, reabre e junta os trechos.
- Correção da fala (`compareSpoken`): nomes e palavras que não são do inglês (`notEnglish`: acento, maiúscula no meio da frase fora de `ENCAP`, ou lista `NAMES`) não contam na nota; número em algarismo, palavras de som igual (`HOMO`) e formas como wanna/want to valem. Só precisa entrar em `NAMES` a palavra em português sem acento e com minúscula, ou nome no começo da frase.
- Reforço na lição: frase nova volta 2 vezes se saiu certa de primeira, 3 se teve erro, e mais 1 se foi mal no reforço. O tipo de exercício não se repete para a mesma frase (`sess.used`) e ela não volta logo em seguida (`spaceQueue`).
- Relatório da prova: explica o nível, o que cada habilidade mede, onde errou, por quê e o que treinar (`viewReport`). As explicações ficam em `WHY` (chave = texto da pergunta): toda pergunta nova em READ, USE ou OPEN precisa de uma. O último relatório fica em `S.lastRep`.
- Escrita da prova: último item, só aparece com a chave do Gemini. Temas em `WRITE` (frases, texto curto, mensagem, e-mail, opinião), correção em `gradeWriting`. A nota entra no relatório, mas não no cálculo do nível.
- Escuta com voz humana: lista `HUMAN` (~60 frases do Tatoeba), tocada do arquivo local `audio/{id}.mp3`; se falhar, usa o link `https://audio.tatoeba.org/sentences/eng/{id}.mp3` e, por último, a voz do celular; só conta a escuta quando o som realmente toca. Ao abrir o app, `preloadHuman` guarda todos os mp3 no aparelho (Cache API) para tocar sem atraso.

## Pendências
- A prova só mede até o B1.
- Mais frases com voz humana; vídeos curtos com legenda; conteúdo até B2.
- O Marlon ainda precisa trocar a chave do Gemini que colou num chat.
