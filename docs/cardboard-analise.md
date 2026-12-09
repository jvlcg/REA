# Cardboard → Studio: análise de fontes públicas e rota clean-room

Data: 2026-12-08. Baseado só em material que a Cardboard publica (lista de fontes no fim).

## 0. Regra do jogo

Os Termos da Cardboard (§5) proíbem "reverse engineer, disassemble, decompile", "determine … source code,
algorithms, methods or techniques" e "automated scripts … to collect information". Por isso esta rota:

- **Não faz:** decompilar o app Mac ou o binário `cb`; desofuscar os bundles JS do editor web; sondar endpoints
  privados; copiar o texto dos guias internos (`cb docs …`) para dentro do Studio.
- **Faz:** lê o que eles publicam para agentes (llms.txt, docs, skill Apache-2.0 no GitHub, changelog) e descreve
  comportamento e conceitos. O Studio implementa tudo com código próprio e componentes abertos (clean-room).

## 1. O que já é público (e revela a arquitetura)

### 1.1 Projeto = pasta + timeline como código

- Um projeto é uma pasta `<Nome>.cardboard/` com um `timeline.tsx`: um espelho TSX literal da timeline,
  regenerado a cada save. Editar o arquivo e salvar muda o projeto; o app aberto segue em ~200 ms como **um passo de
  undo**.
- O arquivo é **parseado, nunca executado**: atributos são literais (sem variáveis, chamadas ou spreads). Para laços e
  helpers existe um script `.tsx` separado rodado com `--eval`.
- Cabeçalho do arquivo: aspecto, duração, **tabela de mídia** (nomes usados em `src`), elenco, `diagnostics` (o que
  foi rejeitado e por quê) e `// cardboard:rev <n>`.
- Identidade: item sem `id` é novo; item apagado do arquivo é removido; item mantido conserva o `id`; trocar o `id`
  substitui o item e perde o histórico de undo. Só o que foi tocado muda, então edições humanas em outros itens
  sobrevivem.
- `project.json` existe mas nunca é escrito à mão; `timeline.d.ts` (tipagens) fica ao lado (não público).

### 1.2 Modelo de elementos

| Elemento | Atributos citados publicamente |
|---|---|
| `<timeline>` | `aspect` ("16:9", "9:16", …) |
| `<track>` | `kind` (`video` / `audio`), `name`. **A primeira track é a camada de cima** (vale para todos os tipos). |
| `<clip>` | `src`, `start`/`end` (segundos da timeline), `in`/`out` (segundos da fonte), `transform {x,y,scale,rotation}`, `autoReframe` |
| `<image>` | `src`, `start`, `end`, `transform` |
| `<text>` | `textContent`, `fontSize`, `color`, `start`, `end` |
| `<audio>` | `src`, `start`, `end`, `volume`, `audioFadeOut {duration}` |
| `<code>` | Gráfico JSX: **uma função pura de `{ time, width, height, assets }`**, lintado ao aplicar |
| `<shader>` | Fragment shader GLSL que redesenha tudo abaixo dele no intervalo, recebendo **o matte da pessoa** do vídeo abaixo como textura; parâmetros com controle rotulado, `amount`, `fadeIn`/`fadeOut`, `region` |

Regras de comportamento:

- Clip/imagem sem `transform` preenche o quadro ao aplicar (16:9 em 9:16 escala pela altura e centraliza) e é
  marcado `autoReframe`; mudar o `aspect` re-preenche esses clips na primeira track de vídeo.
- **`pending`**: o agente primeiro coloca cada elemento com nome, início, fim e track, mas sem conteúdo. Ele aparece
  como bloco rotulado "piscando", não renderiza e bloqueia export. Depois o agente preenche um elemento por save.

### 1.3 Loop do agente

1. Listar projetos → imprimir a timeline e ler o cabeçalho.
2. **Posicionar antes de preencher** (elementos `pending`).
3. Reler (agora cada placeholder tem `id`), preencher um por vez.
4. Aplicar edições pequenas (não o arquivo inteiro); `check` faz dry-run.
5. Ler `diagnostics` e contagem de `pending` (deixar zero) → `verify` → `look` em instantes escolhidos.
6. Errou? `history` e `undo [rev]` (o undo restaura como **nova** revisão, mantendo as posteriores).

O agente "não vê nem ouve": verifica por quadros (`look`, `grab`, `filmstrip`, folha de contato) e números
(transcrição com tempo por palavra, níveis, silêncio, loudness).

### 1.4 Superfície de ferramentas (41 no conector do Claude)

| Grupo | Ferramentas |
|---|---|
| Projetos | `list_projects`, `create_project`, `project_status`, `show_projects` |
| Timeline | `print_timeline`, `check_timeline` (dry-run), `apply_timeline` (cria versão), `verify_timeline` (gaps, sobreposições, texto fora da tela, mídia faltando), `timeline_history`, `undo_timeline`, `look` (quadros como o player desenha) |
| Mídia | `list_media`, `download_media`, `capture_web_page` (inclui gravação de scroll), `search_footage`, `search_music`, `search_sfx`, `probe_media`, `grab_frame`, `filmstrip`, `detect_scenes`, `matte_media`, `upload_media` |
| Áudio e fala | `read_music_map`, `save_music_map`, `music_facts`, `music_fit_check`, `waveform_image`, `waveform_levels`, `process_audio` (limpeza de fala, remover música, separar stems), `transcribe_media` (tempo por palavra), `search_transcript`, `caption_from_transcript`, `detect_silence`, `measure_loudness` |
| Preview/export | `export_video` (pool de export na nuvem → job), `job_status`, `cancel_job`, `show_preview` |
| Ajuda | `docs` (guia de edição; **conteúdo não público**), `send_feedback` |
| Só no endereço completo | `generate_video`, `generate_image`, `generate_voice`, `generate_music`, `generate_sfx`, `list_voices`, `search_voices`, `clone_voice` |

**Mapa musical** (conceito interessante): `music_facts` levanta os fatos da edição (fala, trechos quietos, cortes,
ritmo, títulos, áudio já colocado) → `save_music_map` grava o que o vídeo precisa da música parte por parte, com os
momentos a marcar → `music_fit_check` mede cada take de música contra o mapa (nível por parte e em volta de cada
momento, cobertura).

### 1.5 Legendas: taxonomia de 21 presets

- **Atrás do falante** (exige matte/segmentação): `landmark`, `margin-type`, `poster-stack`, `soft-script`,
  `chrome-italic`, `scrapbook-cutout`, `marker-circle`, `neo-brutal`, `hero-world-wall`.
- **Na frente**: `Cascade`, `rapid-reveal`, `stacked-emphasis`, `word-pop`, `pulse-cut`, `beast-mode`, `butter-serif`
  (padrão), `minimal-modern`, `spotlight`, `classic`, `subtitle`, `bold`.

A distinção "atrás/na frente" é o insight: metade do valor visual vem de compor texto **entre** fundo e pessoa.

### 1.6 Arquitetura de execução

- Web: compositor **WebGL2 próprio** + decoder **WebCodecs**, tudo local no navegador.
- Mac: footage fica no Mac; só quadros e transcrição vão para a nuvem processar. Projetos sincronizam.
- Agente via chat: roda num "computador na nuvem" (sandbox que já tem o `cb`), cobrando créditos pelo tempo.
- Preview rápido de 720p local; export final num pool separado, por job.
- Export de timeline para Premiere (XML) e DaVinci (FCPXML).
- O "computador na nuvem" é um workspace **por conta**: acorda quando o agente pede algo, dorme após 5 min sem
  trabalho (preview/export o mantém acordado) e cobra ~3 créditos de uso por hora acordado.
- Arquivos, projetos, previews e exports ficam em Google Cloud Storage; guardam os **20 previews mais recentes** por
  projeto.
- `project_status` existe para o agente diagnosticar uploads, edições, previews e exports que falharam, sem expor
  detalhes técnicos ao usuário. Quando outro chat está usando o projeto, a resposta é "ocupado, libera em ~X min"
  (o que indica um lock por conta; inferência, não documentado).

### 1.7 Modelos citados no changelog público

Director na web em Claude Opus 5; geração com Seedance 2, Nano Banana 2, Gemini Omni Flash 1 e `wan-3.0`
(para histórias multi-cena até 30 s).

### 1.8 Onde eles mesmos dizem que ainda não resolveram (página "hard problems")

Colaboração em tempo real com mídia pesada; busca multimodal instantânea; contexto do agente; prever a próxima ação;
decompor referências de estilo; motion graphics editáveis quadro a quadro; memória de estilo por criador/time;
verificação ("linter de vídeo") ligada a métricas de engajamento; controle de versão com branch/merge.
São bons pontos para o Studio se diferenciar.

## 2. Caixa-preta: o que não é público e como o Studio constrói o seu

| Capacidade | O que é público | Rota Studio (código próprio, componentes abertos) |
|---|---|---|
| Guias técnicos (`motion-graphics`, `synced-captions`, `behind-subject-compositing`, `color-grading`, `3d-scenes`, `code`, `shader`, `source`, `generate`, `voice`) | Só os nomes dos tópicos | Escrever os guias do Studio do zero, a partir da prática de edição e literatura aberta |
| Tabela completa de elementos/atributos (`timeline.d.ts`) | Elementos da seção 1.2 | Definir o schema do Studio (TypeScript + validação) e versioná-lo |
| Compositor em tempo real | "WebGL2 + WebCodecs" | Studio é local: avaliar compositor GPU próprio (WebGL2/WebGPU no front, ou nativo) e ffmpeg para decode/encode/export |
| Matte da pessoa / legenda atrás do falante | Existe `matte_media` e textura de matte no `<shader>` | Modelos abertos de segmentação/matting de vídeo; cache de matte por clip |
| Auto-reframe / seguir falante | Reframe pelo sujeito, troca suave entre falantes | Detecção de rosto + detecção de falante ativo + suavização temporal do recorte |
| Transcrição por palavra, busca, legendas | Ferramentas e comportamento | Modelo aberto de transcrição com alinhamento por palavra; um único cache compartilhado por legendas, busca e cortes |
| Cortes de silêncio, cenas, batida, loudness | Ferramentas e comportamento | Análise de energia/VAD, detecção de cena, detecção de beat/onset, medição de loudness (LUFS) |
| Limpeza de voz e stems | `process_audio` | Modelos abertos de separação de fontes e redução de ruído |
| Mapa musical | Conceito (1.4) | Design próprio: seções com alvo de energia, marcadores e verificação de cobertura |
| Prompts do Director e receitas | Lista pública de ~80 receitas (nome, formato, aspecto) | Receitas do Studio = templates de timeline + guia técnico próprio |
| Verificação | `verify` + `look` | Lints estruturais (gaps, overlaps, safe area, mídia faltando) + folha de contato para o agente revisar |

## 3. Ordem sugerida (trabalho em paralelo)

1. **Modelo da timeline como código**: schema, parser sem eval, ids, revisões, diagnostics, `pending`.
2. **Ferramentas de timeline**: print / check / apply / verify / history / undo.
3. **Análise de mídia**: probe, grab, filmstrip, cenas, transcrição por palavra, silêncio, loudness, níveis.
4. **Renderização**: preview rápido (720p) e `look` (quadros + folha de contato); depois export.
5. **Camada visual**: presets de legenda (frente/atrás), matte, auto-reframe, `<code>`, `<shader>`, mapa musical.

## 4. Bloco para colar no chat do Studio (Fase 1)

```text
Contexto: Studio é uma infraestrutura local de edição de vídeo dirigida por agente. Fase 1: modelo de timeline como
código. Especificação (escrita do zero, sem copiar código de terceiros):

1. Projeto = pasta <Nome>.studio/ com timeline.tsx (fonte de verdade editável) e um estado interno que só o Studio
   escreve.
2. timeline.tsx é PARSEADO, nunca executado. Atributos só literais (número, string, boolean, objeto/array literal).
   Qualquer variável, chamada ou spread vira diagnostic de erro, não exceção.
3. Elementos: <timeline aspect>, <track kind="video|audio" name>, <clip src start end in out transform autoReframe>,
   <image src start end transform>, <text textContent fontSize color start end>, <audio src start end volume
   fadeIn fadeOut>, <code> (gráfico: função pura de {time,width,height,assets}), <shader> (GLSL sobre as camadas
   abaixo). start/end = segundos da timeline; in/out = segundos da fonte. A primeira track é a camada de cima.
4. Identidade: item sem id é novo; item ausente foi removido; item mantido conserva o id; id trocado = substituição.
   Aplicar só muda o que foi tocado.
5. Revisões: cada apply gera rev n+1 (undo restaura uma rev antiga como NOVA rev). Cabeçalho gerado no topo do
   arquivo: rev, aspect, duração, tabela de mídia, diagnostics, número de itens pending.
6. pending: elemento com nome, start, end e track, sem conteúdo. Não renderiza, bloqueia export.
7. Comandos (CLI e, depois, ferramentas MCP): print, check (dry-run com diff), apply (edições parciais), verify
   (gaps, sobreposição na mesma track, texto fora da área segura, mídia faltando), history, undo [rev].
8. Testes: round-trip print→parse→print idêntico; apply parcial preserva itens não tocados; undo cria nova rev;
   atributo não literal gera diagnostic.
Comece pelo schema em TypeScript e pelo parser, com testes.
```

## 5. Bloco para colar no chat do Studio (Fase 2: ferramentas do agente)

```text
Fase 2: expor a timeline ao agente. Sobre o modelo da Fase 1, criar ferramentas (CLI com --json e servidor MCP local
com as mesmas operações):

- Leitura: list_projects, print_timeline (arquivo + cabeçalho), timeline_history, list_media, project_status
  (estado de ingestões, edições, previews e exports, com motivo da falha).
- Edição: create_project, check_timeline (dry-run: diff + diagnostics, nada muda), apply_timeline (edições parciais
  por id; cada uma vira uma rev), undo_timeline [rev] (restaura como nova rev).
- Verificação: verify_timeline (gaps, sobreposição na mesma track, texto fora da área segura, mídia ausente,
  pending restantes, clip com in/out fora da duração da fonte).
- Cada ferramenta declara se só lê ou se muda o projeto; as que mudam podem ser marcadas "pode substituir".
- Lock por projeto: duas sessões não editam o mesmo projeto ao mesmo tempo; a segunda recebe "ocupado" com estimativa.
- Jobs: operações longas devolvem job_id; job_status espera/consulta; cancel_job interrompe.
Testes: cada ferramenta tem teste de contrato (entrada/saída JSON); apply concorrente com lock; undo após várias revs.
```

## 6. Bloco para colar no chat do Studio (Fase 3: análise de mídia)

```text
Fase 3: o agente não vê nem ouve; ele precisa de quadros e números. Ferramentas (tempos em segundos da FONTE):

- probe_media: duração, resolução, fps, codec, canais e taxa de áudio, rotação.
- grab_frame (um quadro em t), filmstrip (N quadros espaçados numa imagem só), detect_scenes (lista de cortes).
- transcribe_media: transcrição com tempo por palavra, guardada em cache no projeto e reutilizada por legendas,
  busca e cortes; search_transcript devolve tempos na fonte E na timeline.
- detect_silence (trechos abaixo de limiar por duração mínima), measure_loudness (LUFS por segundo e só na fala),
  waveform_levels (níveis em N pontos, para achar batidas e pico), waveform_image.
- look (na timeline, tempos da TIMELINE): renderiza quadros em instantes ou num intervalo e monta folha de contato;
  opção --stats para métricas de cor e --compare contra referência.
Tudo local (ffmpeg + modelos abertos), com cache por hash do arquivo. Testes com mídia sintética gerada pelo ffmpeg
(tom + silêncio, barras de cor com cortes) para validar silêncio, cenas e loudness.
```

## 7. Fase 4: motor de renderização (design próprio)

O que é público da Cardboard: compositor WebGL2 + decoder WebCodecs no navegador, preview 720p rápido, export final
separado. O resto abaixo é design do Studio.

Decisões principais:

- **Um único motor para tudo.** Editor, `look`, preview e export usam o mesmo compositor (WebGL2 numa página),
  rodando no navegador do editor ou num Chromium headless controlado pelo Studio. Assim o preview nunca difere do
  export.
- **Tempo por índice de quadro.** Quadro `n` = tempo `n / fps` da timeline; cada elemento converte para tempo da
  fonte (`in + (t - start) * speed`). Nada de "tocar e capturar": cada quadro é renderizado por pedido.
- **Decode/encode:** Mediabunny 1.66.x (MPL-2.0; lê o quadro exato num tempo e grava MP4 a partir de canvas com
  WebCodecs). Antes de usar, testar `canDecode`/`canEncode` do codec; se o Chromium headless não tiver H.264
  (comum em builds abertos no Linux), cair para ffmpeg recebendo quadros crus.
- **Ordem das camadas:** desenhar da última track para a primeira (a primeira fica por cima).
- **Por tipo de elemento:** `clip`/`image` viram textura com `transform`; `text` é desenhado em canvas 2D com fontes
  carregadas explicitamente (sem fonte do sistema, para ser determinístico); `code` devolve SVG/JSX desenhado por uma
  função pura do tempo e rasterizado em textura; `shader` recebe o composto de baixo como textura.
- **Contrato do `<shader>`:** uniforms `u_time`, `u_resolution`, `u_below` (composto das camadas abaixo),
  `u_matte` (matte da pessoa do clip abaixo, se existir), `u_amount` já com `fadeIn`/`fadeOut` aplicados, e `u_region`.
  Parâmetros declarados com rótulo, tipo, mínimo, máximo e padrão.
- **Áudio:** mixagem offline (volume, fades, ducking) e normalização de loudness com alvo configurável por
  plataforma; o mesmo mix serve preview e export.
- **Preview:** 720p, qualidade de encode menor, em cache por número de revisão; guardar só os N mais recentes.
- **Export:** resolução cheia, job com progresso e cancelamento, verificação final (duração, A/V em sincronia).

Testes que definem "pronto":

1. Determinismo: renderizar o mesmo quadro duas vezes dá o mesmo hash.
2. Precisão: um vídeo sintético com o número do quadro escrito na imagem; o quadro `n` da timeline mostra o número
   esperado (inclui `in`/`out` e mudança de velocidade).
3. Sincronia: clip sintético com flash + bip; no export, o bip cai no mesmo quadro do flash (tolerância de 1 quadro).
4. Golden frames: imagens de referência por tipo de elemento, comparação com tolerância de pixel.
5. Fallback: export funciona com o encoder do navegador desligado (caminho ffmpeg).

## 8. Fase 5: camada visual (design próprio)

### 8.1 Legendas

- Novo elemento `<captions preset source>`: as palavras vêm do cache de transcrição (tempo por palavra); o arquivo
  guarda só o agrupamento e correções, não reescreve tempos à mão.
- Agrupamento: máximo de caracteres por linha e de linhas, quebra em pausas acima de um limiar e em pontuação, palavra
  ativa destacada no tempo dela.
- Preset é **dado**, não código: fonte, tamanho, cores, estilo da palavra ativa, animação de entrada, posição e
  `layer: "front" | "behind"`. Nomes e estilos próprios do Studio.
- Área segura por plataforma (interface do TikTok/Reels/Shorts cobre partes da tela); `verify` acusa legenda fora
  dela.
- **Atrás da pessoa:** compor fundo → texto → pessoa recortada (usando o matte). Sem matte disponível, cair para
  `front` e gerar diagnostic.

### 8.2 Matte da pessoa

- Worker Python local: detectar a pessoa num quadro inicial (MediaPipe, Apache-2.0) → caixa como prompt para o
  preditor de vídeo do SAM 2 (Apache-2.0; `init_state` → `add_new_points_or_box` → `propagate_in_video`) → máscaras
  salvas como vídeo em tons de cinza alinhado aos quadros da fonte.
- Pós-processamento: suavizar bordas, pequena erosão, estabilização temporal.
- Cache por hash do arquivo + intervalo; o renderizador só lê o matte pronto.
- Dois níveis: segmentação rápida por quadro para o editor/preview e SAM 2 para export, se a máquina aguentar
  (SAM 2 é pesado sem GPU).

### 8.3 Reenquadramento que segue o sujeito

- Detectar rostos em amostras (ex.: 5 a 10 por segundo) e ligar as detecções em trilhas (sobreposição de caixas).
- Escolher o sujeito: o falante ativo; sem fala, o maior/mais central.
- Janela de recorte no aspecto de destino, com zona morta (não mexe por pouco) e suavização temporal; em corte de cena,
  pular direto em vez de deslizar.
- **O resultado vira keyframes de `transform` no clip**, editáveis na timeline (não "queimados" no vídeo). Exige
  estender a Fase 1 com keyframes: `keyframes={[{ t, x, y, scale, rotation, ease }]}`.

### 8.4 Quem está falando (troca entre falantes)

- WhisperX (BSD-2) dá palavras com tempo e, com diarização pyannote, qual falante disse cada palavra. O modelo de
  diarização exige token do Hugging Face e aceite dos termos do modelo.
- Associar falante ↔ rosto: correlacionar a abertura da boca de cada trilha de rosto (pontos faciais do MediaPipe)
  com os turnos de cada falante.
- Layouts: um rosto, dividido, grade, picture-in-picture. Tempo mínimo em cada plano (ex.: 1,5 s) e corte levemente
  antes do início da fala.

### 8.5 Outras análises da Fase 5

- Batida: librosa (ISC) para beats/onsets, alimentando cortes no ritmo e o mapa musical.
- Separação de voz/música: Demucs (MIT).
- Cenas: PySceneDetect (verificar licença antes de adotar).

Testes que definem "pronto": legenda atrás da pessoa visível só fora da silhueta (golden frame); reenquadramento
mantém o rosto dentro da área central em ≥95% dos quadros de um vídeo de teste; troca de falante acerta o rosto em
≥90% dos turnos de uma entrevista de teste com 2 pessoas; keyframes gerados podem ser editados e o render acompanha.

## 9. Perfil de hardware do Studio

Máquina: RTX 4070 Ti (12 GB de VRAM; 16 GB se for a versão Super), 64 GB de RAM DDR5, Ryzen 9. A banda da DDR5 ajuda
no trânsito de quadros crus (compositor → ffmpeg) e no cache de decodificação; não muda nenhuma decisão.

- **Tudo da Fase 5 roda localmente.** Não precisa de nuvem nem de qualidade reduzida no export.
- **Fila única de GPU.** Um processo worker em Python atende uma fila e roda um modelo pesado por vez (WhisperX, SAM 2,
  separação de áudio), descarregando o anterior. O compositor do editor também usa a GPU; jobs pesados não rodam
  enquanto o usuário está reproduzindo, ou rodam com prioridade baixa.
- **WhisperX:** modelo `large-v3`, `float16`, começar com `batch_size` 16; se faltar memória, reduzir o batch e depois
  usar `int8` (é o que a documentação recomenda, nessa ordem).
- **SAM 2:** modelo `large` para export e `base_plus` ou `small` para pré-visualização; processar o clip em blocos de
  alguns segundos (com o prompt reaproveitado do bloco anterior) para não estourar a VRAM em vídeos longos. Os 64 GB
  de RAM permitem manter os quadros do bloco em memória.
- **Recorte no editor:** com essa GPU dá para usar o SAM 2 `small` também na pré-visualização; MediaPipe fica como
  modo rápido.
- **Encoder de hardware (NVENC).** A série 40 codifica H.264, HEVC e AV1 em hardware. Export final: compositor →
  quadros crus → ffmpeg com `h264_nvenc`/`hevc_nvenc`/`av1_nvenc` (testar quais o ffmpeg instalado expõe). Preview
  pode continuar no encoder do navegador.
- **Cache de decodificação** grande na RAM (vários GB) para scrub fluido.
- **Sistema operacional:** Windows 11 (detalhes em 9.1).

### 9.1 Arquitetura no Windows 11

Dois lados, uma máquina:

| Lado | O que roda | Por quê |
|---|---|---|
| **Windows** | Editor, compositor WebGL2, ffmpeg com NVENC/NVDEC, arquivos do projeto e originais | Melhor acesso à GPU para vídeo, codecs H.264/HEVC de hardware, sem atravessar sistemas de arquivos |
| **WSL2 (Ubuntu)** | Worker de IA em Python: WhisperX + pyannote, SAM 2, Demucs | O SAM 2 recomenda "fortemente" WSL com Ubuntu no Windows; a pilha é mais testada no Linux |

Regras:

- **Driver:** só o driver NVIDIA do Windows (atualizado). Dentro do WSL **não** se instala driver NVIDIA de Linux
  (a NVIDIA avisa que isso sobrescreve o driver mapeado do Windows); `nvidia-smi` dentro do WSL deve mostrar a placa.
  O CUDA Toolkit dentro do WSL só é necessário para compilar a extensão CUDA opcional do SAM 2 (sem ela, o SAM 2
  funciona e só pula um pós-processamento de máscara).
- **Comunicação:** o worker expõe uma API HTTP em `localhost` (o WSL2 encaminha localhost para o Windows): enviar job
  `{tipo, entradas, parâmetros}` → `job_id`; consultar progresso; cancelar; resultado = caminhos dos arquivos gerados.
- **O worker nunca lê o original pesado.** Ler arquivos do Windows a partir do WSL (`/mnt/c/...`) é lento. O lado
  Windows prepara entradas leves com ffmpeg (decodificação por NVDEC): áudio WAV mono 16 kHz para transcrição e
  diarização; quadros proxy (JPEG na resolução necessária, só do intervalo pedido) para o SAM 2. O worker devolve
  arquivos pequenos: transcrição JSON, matte como vídeo em tons de cinza.
- **Pasta de troca** dentro do cache do projeto, convertendo caminhos com `wslpath`. Escrever em arquivo temporário e
  renomear no fim (o Windows trava arquivos abertos; o editor nunca lê um resultado pela metade).
- **Memória do WSL:** por padrão o WSL2 usa até metade da RAM (32 GB aqui), o que basta. Se o editor precisar de
  mais cache, limitar o WSL em `%UserProfile%\.wslconfig`.
- **Encoder no navegador:** testar `VideoEncoder.isConfigSupported` para H.264 no Chrome/Electron do Windows; o export
  final usa ffmpeg com NVENC de qualquer forma (ver lista de encoders com `ffmpeg -hide_banner -encoders`).
- **Diarização:** o modelo pyannote exige token do Hugging Face e aceite dos termos do modelo; o token fica numa
  variável de ambiente do WSL, nunca no repositório.

Checklist de instalação (o chat do Studio executa e confere cada item):

1. Driver NVIDIA do Windows atualizado; `nvidia-smi` no Windows.
2. `wsl --install -d Ubuntu`; dentro dele, `nvidia-smi` mostra a 4070 Ti.
3. Ambiente Python no WSL com PyTorch CUDA; `python -c "import torch; print(torch.cuda.is_available())"` → `True`.
4. WhisperX, SAM 2 (checkpoints `large` e `small`), Demucs; teste curto de cada um com mídia sintética.
5. ffmpeg no Windows com NVENC (`h264_nvenc` aparece na lista de encoders).
6. API do worker respondendo do Windows em `http://localhost:<porta>/health`.

## Fontes públicas usadas

- https://www.cardboard.ai/llms.txt e https://www.cardboard.ai/llms-full.txt
- https://www.cardboard.ai/hard-problems
- https://www.cardboard.ai/changelog
- https://www.cardboard.ai/terms (§5)
- https://www.cardboard.ai/auth.md e https://www.cardboard.ai/desktop
- https://docs.cardboard.ai/mcp/tools.md, https://docs.cardboard.ai/mcp/chatgpt.md, https://docs.cardboard.ai/llms-full.txt
- https://www.cardboard.ai/.well-known/agent-skills/cardboard-video-editing/SKILL.md
- https://github.com/Cardboard-Inc/cardboard-mcp (Apache-2.0; `skills/cardboard/SKILL.md`)
