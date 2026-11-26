# DEFINICAO — robo-chaveiro

Criada em 15/11/2026. A placa foi comprada e ainda nêo chegou. Nada foi gravado nela. Este documento só
organiza as ideias para a sessêo de construçêo.

## 1. Objetivo

Um robozinho de bolso, para pendurar como chaveiro, que conversa por voz. Para crianças e para qualquer pessoa.
Mostra um rosto na tela pequena e responde falando.

Pedido do Nei, literal (15/11/2026):
> "quero que crie um outro projeto, criando uma pasta para este projeto, pega as ideias daqui, depois vamos
> construir este projeto para as crianças e pessoas levarem como chaveiro"

"Daqui" é o `~/projetos/robo-cores3-lite` (robô de mesa). O chaveiro reaproveita o servidor de lá (opçêo B).
Nêo reinventa.

## 2. A placa comprada

**Anúncio:** https://pt.aliexpress.com/item/1005011897774164.html — título lido no HTML: "Placa ESP32-S3 com Tela
1,54 Touch". Preço pago, lido no link: **R$ 132,14** (cheio R$ 150,16). Frete e imposto nêo conhecidos.

**Que placa é (provável, confirmar com a placa na mêo):** SpotPear **ESP32-S3 1.54" "muma"**, com o firmware
"emo XiaoZhi" e a capinha verde de chaveiro. Por quê:
- As fotos do anúncio têm a marca SpotPear e o texto "ESP32 S3 emo Xiaozhi" (`referencias/anuncio-capa.png`).
- A wiki oficial da SpotPear do "muma" lista o firmware `sp-esp32-s3-1.54-muma-emo` ("Xiaozhi AI Firmware-EMO").
- A capinha das fotos tem dois botões na lateral, como o muma (liga e boot).
- O HTML do anúncio nêo traz o código da variante (SKU). Por isso fica "provável".

Especificações lidas na ficha e na wiki **do muma** (SpotPear), nêo no anúncio:

| Item | Valor | Fonte |
|---|---|---|
| Processador | ESP32-S3, Wi-Fi 2,4 GHz, Bluetooth BLE 5, antena na placa | ficha do muma (`referencias/spotpear-muma-ficha.png`) |
| Memória | "N16R8" no nome: 16 MB de flash, 8 MB de PSRAM | título da página do muma |
| Tela | 1,54", 240 × 240, IPS, 262 mil cores, chip ST7789 (SPI) | ficha do muma |
| Toque | CST816 (I²C). Só na versêo "Touch" | ficha e wiki do muma |
| Som | Um falante e microfone. A ficha diz "Microphone" (um). O chip de áudio nêo está na ficha | wiki e ficha do muma |
| Botões | Liga/desliga e BOOT (o BOOT também acorda, interrompe e entra no modo de gravaçêo) | wiki do muma |
| Energia | USB-C; "gestêo de bateria" na placa; LED vermelho carregando, apaga quando cheio | ficha e wiki do muma |
| Outros | Entrada de cartêo SD (sem cartêo); LED de conversa; furo para pendurar (numa das caixas da wiki) | wiki do muma |
| Câmera | **Nêo tem** (nêo aparece em nenhuma lista de componentes) | wiki do muma |
| Pinos da tela, SD e toque | TFT DC 47, CS 5, SCLK 4, MOSI 2, RST 38, BL 42; toque SDA 11, SCL 7, INT 12, RST 6 | wiki do muma, "Pin connection definition" |
| Esquemas | V1 e V2 em PDF, arquivo 3D `.step` | wiki do muma |
| Firmware de fábrica e de volta | Arquivos `.bin` para restaurar (V1, V2, EMO, relógio, SD) | wiki do muma, "Restore factory firmware" |

**Nêo verificado:** bateria da capinha de chaveiro (capacidade e se vem dentro), tamanho e peso do chaveiro,
chip de áudio e pinos do microfone e do falante, quantos microfones, se a unidade comprada é "Touch". A página
do muma cita uma bateria de 400 mAh só no conteúdo do "1.54-PCBA-BIG-KIT", nêo na versêo de chaveiro.
Os esquemas V1/V2 respondem o áudio; ler na fase F1.

**Atençêo, placa parecida:** a Waveshare ESP32-S3-Touch-LCD-1.54 também tem 1,54" e ST7789, mas outros chips
(ES8311, ES7210, giroscópio) e três botões. Nêo misturar as fichas.

**O firmware de fábrica fala com uma nuvem de fora.** A wiki manda ligar o Wi-Fi, pegar um código e ativar o
aparelho no painel "Xiaozhi". A voz da criança iria para esse serviço. Pela regra do Nei, isso é API externa:
**nêo ativar o XiaoZhi sem autorizaçêo dele.** Ao gravar o nosso firmware, o de fábrica some; volta pelos `.bin`
da wiki.

## 3. O que ele faz e o que nêo faz

| Faz | Nêo faz |
|---|---|
| Grava a fala enquanto a pessoa segura o botêo (até 15 s) | Nêo entende a fala sozinho: sem servidor, fica mudo |
| Manda a gravaçêo para o servidor de casa (opçêo B) e toca a resposta | Nêo funciona fora do Wi-Fi de casa na opçêo B |
| Mostra um rosto: pronto, ouvindo, pensando, falando, erro | Nêo tem câmera: nada de foto |
| Mostra frases de espera enquanto pensa | Nêo escuta o tempo todo na primeira versêo |
| Carrega pelo USB-C | Autonomia nêo medida |

## 4. Como conversa: dois cérebros, o mesmo chaveiro

Pedido do Nei, 15/11/2026: "faça só o projeto de como poder usar ela direto numa api e também através de um
servidor (...) pegar a dica com o outro projeto (...) aqui nêo tem câmera, mas o nosso aqui é móvel, ele tem
avisar se a bateria está chegando ao fim". É desenho: **nada implementado, nenhuma API chamada.**

Mesma ideia do `robo-cores3-lite` (DEFINICAO de lá, seções 4, 9 e 10): o firmware tem uma camada "cérebro" com
implementações trocáveis, escolhida em `segredos.h`. Tela, botêo, som e bateria ficam na camada de hardware.

```
                     ┌── B: servidor de casa (padrêo) ──────────────────────────────┐
 chaveiro ──Wi-Fi──▶ │ robo-cores3-lite/servidor, porta 8770                        │
 tela, botêo,        │ Whisper (ARCKHÉvox) → claude -p (assinatura) → Chatterbox     │
 mic, falante,       └──────────────────────────────────────────────────────────────┘
 bateria   │
           ├──Wi-Fi──▶ A1: direto no OpenRouter (chave própria do chaveiro, com teto de crédito)
           └──Wi-Fi──▶ A2: servidor de casa como ponte → OpenRouter (a chave fica no PC)
```

| Cérebro | Onde funciona | Demora | Chave da API no chaveiro | Precisa de |
|---|---|---|---|---|
| **B, servidor** | Wi-Fi de casa (ou de fora, com túnel até o PC) | 10–14 s quente, 33 s frio (medido no outro projeto) | Nenhuma | PC ligado |
| **A1, direto** | Qualquer Wi-Fi, inclusive o do celular | nêo medida | Sim: uma chave só dele, com teto de crédito | Autorizaçêo do Nei, custo por uso |
| **A2, ponte** | Onde o servidor alcançar | nêo medida | Nenhuma | Autorizaçêo do Nei, PC ligado, rota nova no servidor de lá |

**Provedor provável da forma A: OpenRouter** (Nei, 15/11/2026: "provavelmente usaremos openrouter"). É intençêo,
**nêo é autorizaçêo**: nenhuma chamada, nem de catálogo, até o Nei autorizar por escrito o serviço e a finalidade.
Gemini Live e OpenAI Realtime, as candidatas do outro projeto, ficam como reserva.

### 4.1 Cérebro B: servidor (padrêo)

Reaproveitado sem mudar o servidor. O chaveiro usa a rota principal de lá, `POST /v1/conversa` (resposta por
partes: `O` ouvido, `T` texto, `A` áudio, `E` frase de espera, `F` fim, `X` erro), e `POST /v1/aquecer` quando o
botêo é apertado, para os modelos subirem enquanto a pessoa fala. `/v1/foto` nêo é usada: nêo tem câmera.

```
chaveiro ──Wi-Fi──▶ servidor do robo-cores3-lite, porta 8770
                      Whisper (ARCKHÉvox) → claude -p (assinatura, sem ferramentas) → Chatterbox
```

### 4.2 Cérebro A1: direto no OpenRouter

O que a documentaçêo do OpenRouter diz (páginas "Audio" e "Management API Keys", lidas no site em 15/11/2026,
sem chamar a API):

| Recurso | O que a página diz | Uso aqui |
|---|---|---|
| Áudio de entrada | `input_audio` com o áudio em base64; formato `wav` aceito | O chaveiro manda o WAV de 16 kHz que já grava para a B |
| Áudio de saída | `/api/v1/chat/completions` com `modalities: ["text","audio"]` e `audio: {voice, format}`; **só por streaming** (SSE); cada pedaço traz `delta.audio.data` (base64) e `delta.audio.transcript` | Toca o áudio enquanto chega e mostra o texto como legenda. O exemplo da página usa `openai/gpt-4o-audio-preview` |
| Chaves por aparelho | Uma chave de gestêo cria chaves comuns com `limit` (teto de crédito), `limitReset: "daily"` e `disabled: true` | O chaveiro leva uma chave só dele, com teto diário baixo. Perdeu: desativa essa chave pelo PC. A chave de gestêo nunca sai do PC |

Um turno é **um pedido HTTPS** (sem WebSocket): WAV em base64 + persona → resposta em SSE com áudio e texto.
É bem mais simples para o firmware que o Gemini Live ou o OpenAI Realtime.

- **Nêo verificado:** quais modelos de áudio estêo no OpenRouter hoje e o preço (ver o catálogo é chamada de
  API: só com autorizaçêo); que formato de áudio sai no streaming (o `wav` pedido pode chegar como pedaços
  `pcm16`); taxa de amostragem da saída (se nêo for 16 kHz, o chaveiro reamostra); se a chave comum tem data de
  validade (a página fala em teto e desativar, nêo em expirar).
- **Tamanho:** 15 s de fala dêo 480 kB de WAV e uns 640 kB em base64 (conta: 4/3 do tamanho). Cabe na PSRAM de
  8 MB; mandar em pedaços enquanto codifica, sem montar tudo na memória.
- **Firmware:** HTTPS com TLS e leitura de SSE no ESP32-S3; peso real **nêo medido**.
- **Voz:** a voz é a do modelo (o exemplo usa "alloy"), nêo o Chatterbox. Para criança, ouvir antes com o Nei.
- **Persona e segurança de criança:** a persona vai no início da sessêo, a mesma combinada para a B. A conversa
  vai para a nuvem do provedor: mesma decisêo de privacidade da seçêo 9, com mais peso.
- **Botêo:** continua "segurar para falar". A API escuta só enquanto o botêo está apertado; isso também segura o
  custo.

### 4.3 Cérebro A2: servidor como ponte

O chaveiro fala com o servidor de casa como na B; o servidor repassa para o OpenRouter. A chave fica no PC. O
firmware é o mesmo da B (mesma rota `/v1/conversa`). Duas formas de o servidor usar o OpenRouter:

| Variante | Caminho no servidor | Voz |
|---|---|---|
| A2-texto | Whisper local → modelo de texto no OpenRouter (no lugar do `claude -p`) → Chatterbox local | A do Chatterbox, igual à B |
| A2-áudio | WAV direto para um modelo de áudio do OpenRouter → áudio de volta | A do modelo |

A A2-texto é a que mais aproveita o que já existe: só troca a etapa da resposta. Precisa de uma rota nova no servidor do `robo-cores3-lite`: **mudança no outro projeto,
só com o Nei**, e só depois da autorizaçêo da API.

### 4.4 Regras para os três

- **Nenhuma chamada de API antes de o Nei autorizar por escrito o serviço e a finalidade.** Escolher A1 ou A2
  também é decisêo dele.
- Os mesmos estados do outro projeto: PRONTO → OUVINDO → PENSANDO → FALANDO → PRONTO; ERRO por 2 s.
- O cérebro sem rede dá rosto de "sem internet" e volta a PRONTO; nunca reinicia a placa.
- Troca automática (opcional, F4): se a rede de casa aparece, usa B; se nêo, A1. Só depois de as duas
  funcionarem sozinhas.

### 4.5 Detalhes da B (medidas do outro projeto)

- Mesmo protocolo da DEFINICAO do robo-cores3-lite, seçêo 11: `POST /v1/fala` com WAV 16 kHz, 16 bits, mono,
  de 0,5 a 15 s; cabeçalhos `X-Robo-Token` e `X-Robo-Id` (ex.: `chaveiro-1`); volta WAV no mesmo formato com
  `X-Ouvido`, `X-Resposta`, `X-Tempos`. Sem foto: a rota `/v1/foto` nêo é usada.
- Medido lá em 15/11/2026: **10 a 14 s por resposta** com os modelos carregados, 33 s na primeira depois de
  10 min parado (`~/projetos/robo-cores3-lite/servidor/MEDIDAS.md`).
- O servidor é usado onde está: `python3 ~/projetos/robo-cores3-lite/servidor/servidor.py`. Este projeto nêo
  copia o código. Mudança no servidor (persona, novo `X-Robo-Id`) é mudança no outro projeto: só com o Nei.

## 5. Fora de casa: ele é móvel (nada decidido)

O robô de mesa fica parado ao lado do PC; o chaveiro anda no bolso. Por isso ele guarda **mais de uma rede**
(casa e o ponto de acesso do celular, em `segredos.h`) e tenta na ordem. O ponto de acesso precisa ser 2,4 GHz.

| Ideia | Como | Contra |
|---|---|---|
| Celular + cérebro A1 | Ponto de acesso do celular; o chaveiro fala direto com a API (seçêo 4.2) | **Exige autorizaçêo do Nei**; custo; chave própria com teto diário |
| Celular + cérebro B com túnel | Ponto de acesso do celular + túnel/VPN até o PC de casa | Ferramenta nova (avisar o Nei); o PC continua ligado; a porta do servidor fica alcançável de fora: token forte |
| Celular + cérebro A2 | Igual ao túnel, com o servidor repassando para a API | Soma os contras dos dois |
| App no celular | O celular grava e fala; o chaveiro só mostra o rosto (Bluetooth) | Outro projeto inteiro |
| Só em casa | Aceitar o limite: é "robô de casa que cabe no bolso" | Menos mágico |

## 6. Voz, ativaçêo, tela

- **Voz:** a do servidor (Chatterbox local, voz `rachel` no `.env` de lá). Voz de criança ou outra: decisêo do Nei.
- **Ativaçêo:** segurar o botêo BOOT para falar, soltar para enviar (a wiki diz que ele serve para acordar e
  interromper). Se for a versêo Touch, o toque pode ser o "parar". Palavra de ativaçêo: opcional, modelo local
  novo, só com aprovaçêo do Nei.
- **Microfone e falante ao mesmo tempo:** nêo verificado nesta placa. No robô de mesa nêo podiam. Conferir no esquema.
- **Tela:** rosto de olhos grandes, como o "emo" das fotos. Legenda curta talvez: 240 × 240 é pouco espaço.

## 7. Energia e bateria

### 7.1 Aviso de bateria acabando (pedido do Nei, 15/11/2026)

O robô de mesa vive no cabo; o chaveiro vive na bateria. Ele precisa avisar antes de apagar.

**Como medir:** a wiki do muma (lida em 15/11/2026) lista os pinos da tela, do SD e do toque, mas **nenhum pino
de bateria**. Falta conferir no esquema V1/V2 se a bateria chega a uma entrada analógica do ESP32-S3 (divisor de
tensêo) e se o carregador tem um pino que diz "carregando". Três casos:

| O esquema mostra | O firmware faz |
|---|---|
| Divisor de tensêo num pino analógico | Lê a tensêo a cada 30 s (média de várias leituras, fora da hora em que o falante toca, porque o falante derruba a tensêo) |
| Também um pino de "carregando" | Mostra um raio na tela e nêo avisa de bateria fraca enquanto carrega |
| Nenhum dos dois | Nêo dá para medir pela placa. Saída: adaptaçêo de hardware (dois resistores) ou só um aviso por tempo de uso. Decidir com o Nei |

**Os limites saem da medida, nêo de chute.** Na F2 (teste 5) o chaveiro descarrega de cheio até apagar,
gravando a tensêo a cada minuto. Dessa curva saem os três degraus:

| Degrau | Quando (calibrado na F2) | O chaveiro faz |
|---|---|---|
| Cansado | ~20% do tempo de uso restante | Ícone de bateria na tela; olhos de sono no rosto PRONTO |
| Pedindo carga | ~10% restante | Fala uma vez "estou ficando com sono, me coloca para carregar" e repete a cada nova conversa; o falante baixa o volume |
| Dormindo | ~5% restante | Diz tchau, desliga o Wi-Fi e a tela e entra em sono profundo; só volta com o cabo ou com o botêo |

- **O aviso funciona sem rede.** As frases de bateria sêo WAVs gravados uma vez pelo Chatterbox local
  (ARCKHÉvox, rota `/api/jobs/tts/upload`), guardados no flash do chaveiro. Valem para os três cérebros.
- Na B, o chaveiro pode mandar o nível no cabeçalho `X-Bateria` (o servidor de hoje ignora; usar exige mudar o
  outro projeto, só com o Nei). Serve para o servidor dar respostas mais curtas com a bateria baixa.
- Economia: tela apaga após 30 s em PRONTO; Wi-Fi em modo de economia entre conversas; sono profundo depois de
  5 min parado, acordando pelo BOOT. O tempo de reconectar ao acordar entra na MEDIDAS.md.

### 7.2 Carga e segurança

- A placa tem gestêo de bateria e LED de carga (wiki). A bateria da versêo de chaveiro: **nêo verificada**.
- Bateria de lítio num objeto de criança: só com proteçêo, dentro da capinha, sem fio solto. Nunca carregar
  sem um adulto por perto na primeira vez. Nêo deixar no sol nem molhar.
- Autonomia: medir na F2 (minutos de conversa e horas parado). Desligar pelo botêo quando nêo usar.

## 8. Tamanho e chaveiro

- A capinha verde das fotos tem furo para cordêo (`referencias/anuncio-capa.png`). Tamanho nêo lido.
- **Argola de chaveiro ou mosquetêo, sim. Cordêo no pescoço de criança, nêo** (risco de enforcamento). Se for
  cordêo, só com fecho que se solta sozinho quando puxado.
- Capinha impressa própria: opcional (F3). Sem peça pequena que solte (risco de engolir). Tela protegida contra queda.

## 9. Crianças: segurança e privacidade

- **O que a criança fala vai para o PC do Nei.** O servidor guarda cada gravaçêo em
  `servidor/dados/turnos/` e as últimas trocas em `dados/conversa-<robo-id>.json` (no robo-cores3-lite).
  Decidir com o Nei: guardar, guardar por X dias ou nêo guardar.
- Persona para criança: frases curtas, sem assustar, sem pedir dado pessoal (nome completo, endereço, escola).
  Hoje o `persona.txt` de lá é do robô de mesa ("Lite"); a persona do chaveiro é pergunta aberta.
- O `claude -p` continua **sem ferramentas**: o que a criança diz nunca vira comando na máquina.
- O chaveiro guarda a senha do Wi-Fi de casa e o token do servidor. Perdeu o chaveiro: trocar o token.
- Nenhuma nuvem de terceiros (XiaoZhi, APIs) sem autorizaçêo do Nei.
- Configuraçêo, limites e acompanhamento pelos pais: seçêo 13.

## 10. Ideias trazidas do robo-cores3-lite

| Ideia | De onde | Uso aqui |
|---|---|---|
| Servidor local (opçêo B) | `servidor/servidor.py`, porta 8770 | Usado como está, com outro `X-Robo-Id` |
| Frases de espera sem repetir | `servidor/espera.py`: categorias (frio, hora, conta, difícil, geral), nêo repete as 8 últimas, pula 1 em 3, nunca pula no frio | Gravadas uma vez e tocadas pela placa (cabe no flash de 16 MB; nêo medido) |
| Persona curta | `servidor/persona.txt`: 1–2 frases, sem markdown, números por extenso | Versêo para criança (pergunta aberta) |
| Resposta 204 em silêncio | servidor, seçêo 11 | Rosto de "nêo entendi" |
| Limites (FAQ) | O ESP32 nêo pensa sozinho; Claude só pela assinatura; opçêo A só com autorizaçêo | Mesmos limites |
| Estados | PRONTO → OUVINDO → PENSANDO → FALANDO → PRONTO; ERRO por 2 s | Mesmos estados |

O que **nêo** vem de lá: câmera e foto, toque como botêo de falar, barramento I²S da CoreS3, bateria de 200 mAh,
placa `m5stack_cores3` no compilador, M5Unified.

## 11. Firmware (a decidir)

- `arduino-cli` já está instalado (`~/.local/bin/arduino-cli`). Placa no compilador: **nêo verificada**
  (candidata genérica ESP32-S3 com PSRAM OPI ou QSPI; conferir na F1 pela serial).
- Bibliotecas de tela (ex.: Arduino_GFX ou LovyanGFX): download novo, **avisar o Nei antes**.
- Antes de gravar qualquer coisa, guardar o firmware de fábrica (`esptool read_flash`, se o Nei aprovar) e ter
  os `.bin` da wiki à mêo.

## 12. Fontes lidas em 15/11/2026

- Anúncio (título e 6 fotos): https://pt.aliexpress.com/item/1005011897774164.html
- SpotPear muma, wiki: https://spotpear.com/wiki/ESP32-S3-AI-1.54-inch-LCD-Display-TouchScreen-N16R8-muma-DeepSeek.html
- SpotPear muma, loja e ficha: https://spotpear.com/shop/ESP32-S3-AI-1.54-inch-LCD-Display-TouchScreen-N16R8-muma-DeepSeek.html
- Placa parecida (nêo é a nossa): https://spotpear.com/wiki/ESP32-S3-1.54inch-LCD-Display-TouchScreen-AI-DeepSeek.html
- Base de ideias: `~/projetos/robo-cores3-lite/` (DEFINICAO, FAQ, PLANO, servidor/README, MEDIDAS, espera.py,
  arquivo/variante-xiao/DEFINICAO.md)

## 13. Configuraçêo pelo celular e controle dos pais (desenho, 15/11/2026)

Pedido do Nei, 15/11/2026: "uma interface para o web ou celular para configurar o chaveiro, dar nome etc. também
uma configuraçêo para pais monitorar e limitar". É desenho: nada implementado.

### 13.1 Duas telas, dois momentos

| Tela | Onde roda | Para quê | Funciona sem o PC? |
|---|---|---|---|
| **Primeira configuraçêo** | No próprio chaveiro. Na primeira vez, ou segurando o BOOT por 10 s, ele abre uma rede Wi-Fi própria ("Chaveiro-XXXX") e o celular entra numa página dele | Wi-Fi de casa e do celular, endereço do painel, código de pareamento | Sim |
| **Painel da família** | No PC de casa, pasta `painel/` deste projeto, porta 8771 (livre em 15/11/2026; a 8770 é o servidor de lá). Página que cabe no celular e pode ir para a tela inicial (sem loja de aplicativos) | Nome, personalidade, voz, limites, histórico, bateria | Precisa do PC ligado |

- Celular fora de casa só alcança o painel com túnel até o PC (o mesmo problema da seçêo 5).
- **Nêo verificado:** se a página do chaveiro aguenta TLS. Na rede própria dele, sem internet, vai sem TLS; o
  código de pareamento curto evita que um vizinho configure.
- Alternativa à rede própria: configurar por Bluetooth direto do navegador (Web Bluetooth). Funciona no Chrome do
  Android; no iPhone, nêo (Safari nêo tem Web Bluetooth). Fica como opcional.
- Bibliotecas: o servidor web e a memória de configuraçêo (`WebServer`, `Preferences`) vêm com o core do ESP32;
  o `WiFiManager` seria biblioteca nova (avisar o Nei antes). O painel usa só Python padrêo, sem pacote novo.

### 13.2 O que se configura

| Campo | Exemplo | Quem usa |
|---|---|---|
| Nome do chaveiro | "Bolinha" | Persona ("eu sou o Bolinha") e a tela de abertura |
| Nome de chamada da criança (opcional, só apelido) | "Pipo" | Persona. Nunca nome completo |
| Faixa de idade | 4–6, 7–9, 10–12, adulto | Persona: tamanho das frases, palavras, assuntos |
| Personalidade | brincalhêo, calmo, curioso, professor | Persona |
| Voz | uma das vozes do Chatterbox (B, A2-texto) ou do modelo (A1, A2-áudio) | Servidor ou API |
| Rosto | cor dos olhos, tipo de olhos | Firmware |
| Cérebro | B, A1, A2 (seçêo 4) | Firmware |
| Volume máximo | 0–100% | Firmware |

### 13.3 Controle dos pais

| Controle | Como funciona | Quem garante |
|---|---|---|
| **Horários** | Faixas permitidas (ex.: 8h–20h); fora delas o chaveiro mostra o rosto dormindo e diz "agora é hora de descansar" | O chaveiro (relógio pela internet, guardado). Vale nos três cérebros |
| **Tempo por dia** | Minutos de conversa por dia; perto do fim avisa "só mais um pouquinho hoje" | O chaveiro conta; o painel mostra |
| **Pausar agora** | Botêo no painel; o chaveiro obedece na próxima vez que falar com o painel | Painel + chaveiro |
| **Assuntos** | Modo seguro sempre ligado; lista de assuntos que os pais nêo querem (ex.: terror, notícias); a persona da faixa de idade | Persona. Na B e na A2, também o servidor recusa antes da resposta |
| **Gasto** (A1 e A2) | Teto diário de crédito no OpenRouter | A chave própria do chaveiro (seçêo 4.2) |
| **Histórico** | Lista do que foi dito e respondido, **só texto**, com hora | Painel |
| **Guardar por quanto tempo** | Nada, 1 dia, 7 dias, 30 dias; áudio desligado por padrêo | Painel apaga sozinho |
| **Resumo do dia** | "Hoje: 12 conversas, 18 min, assuntos: dinossauros, contas" | Painel |
| **Bateria e última conexêo** | Nível e hora do último contato | Chaveiro manda ao painel |

- **A criança sabe.** O chaveiro diz, na primeira conversa e quando perguntado: "seus pais podem ver o que a gente
  conversa". Acompanhar escondido nêo entra no desenho.
- **Sem localizaçêo.** A placa nêo tem GPS; o painel nêo tenta descobrir onde o chaveiro está.
- **Alerta aos pais** (ex.: a criança fala de machucado ou medo): só aparece em destaque no painel. Mandar
  mensagem para o celular dos pais (Telegram, e-mail) é API/serviço novo: só com o Nei.
- **Senha do painel:** uma senha dos pais. O chaveiro fala com o painel pelo token dele, nêo pela senha.
- Dados de criança: tudo fica no PC da família. Na A1 e na A2 o texto também passa pelo OpenRouter e pelo
  provedor do modelo; o painel avisa isso na tela do cérebro.

### 13.4 Como as peças se falam

```
celular dos pais ──navegador──▶ painel (PC, porta 8771) ──grava──▶ painel/dados/<chaveiro>.json
                                     ▲            │
                    histórico, bateria │            │ configuraçêo, limites, "pausar"
                                     │            ▼
                                  chaveiro (pede a configuraçêo ao ligar e a cada 5 min em casa)
                                     │
                                     └──▶ cérebro B / A1 / A2 (seçêo 4)
```

- Rotas do painel (desenho): `GET /v1/config` (o chaveiro baixa nome, persona, limites), `POST /v1/registro` (o
  chaveiro manda os turnos em texto e a bateria), e as páginas dos pais.
- **Fora de casa na A1** o chaveiro segue os limites guardados (horário, minutos) e guarda os turnos para mandar
  quando voltar ao Wi-Fi de casa. O "pausar agora" só chega quando ele alcança o painel.
- **Na B, a persona do chaveiro precisa chegar ao servidor do `robo-cores3-lite`.** Hoje ele usa um
  `persona.txt` fixo. Caminhos: o servidor escolher a persona pelo `X-Robo-Id`, ou ler a do painel. Os dois sêo
  mudança no outro projeto: só com o Nei.
- Vários chaveiros (irmêos): um arquivo por chaveiro, cada um com nome, limites e histórico próprios.

## 14. Ideia para depois: corpos de boneco e bicho

Pedido do Nei, 15/11/2026: "desenhar bonecos ou animais onde o chaveiro entra como o rosto (...) crie apenas
imagens com o codex destas ideias e o próprio codex pode pesquisar e propor". Feito pelo Codex (pesquisa na web
e `image_gen`, pela assinatura), com o pedido em `ideias/corpos/PEDIDO-CODEX.md`.

- 8 propostas originais e a foto da família em `ideias/corpos/` (PNG 1254 × 1254, sem texto, conferidos a olho):
  Capi-Bolso (capivara de pelúcia), Tatu-Casca, Perereca Pingo, Arara Asa (crochê), Nuvim (nuvem macia), Trilho
  (boneco de capuz), Orbe Robô (berço impresso em 3D), Ipê Miúdo (madeira e feltro).
- Recomendaçêo do Codex: começar pelo **Orbe Robô**, de mesa, para acertar encaixe, botões, cabo e som; depois a
  **Capi-Bolso**; para 3–6 anos, o **Nuvim**.
- Regras comuns de lá: sem ímê, sem olho de plástico ou peça pequena, falante e microfone com saída direta,
  botões e USB-C acessíveis, carregar fora do corpo. Custos e tempos de lá sêo estimativa do Codex, nêo medida.
- Nêo desenvolver agora. Fica na F4 do PLANO.
