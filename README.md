ï»¿# robo-chaveiro

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

[![RobêÂ´ Chaveiro](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

## O que êÂ©

Este êÂ© um projeto aberto para transformar uma plaquinha com tela de 1,54" numa espêÂ©cie de bichinho de bolso que
conversa por voz: a crianêÂ§a segura um botêÂ£o, fala, e ele responde em voz alta, com um rosto de olhos grandes na
tela. Ele "pensa" de um de trêÂªs jeitos: pelo computador de casa, direto num serviêÂ§o de IA na internet (OpenRouter),
ou pelo computador de casa repassando para esse serviêÂ§o. Os pais vêÂ£o configurar tudo pelo celular. Hoje existe o
projeto no papel e o servidor de casa, que jêÂ¡ funciona num projeto irmêÂ£o; a placa e o programa dela ainda nêÂ£o.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/**

ê°Å¸Å½Â¬ VêÂ­deo: https://www.youtube.com/watch?v=735cjrp4KiM êÂ· Short: https://youtube.com/shorts/sbQqWAy1ByE

## Mais detalhes

A placa êÂ© a SpotPear ESP32-S3 1,54" (provêÂ¡vel "muma", versêÂ£o "emo"), comprada no AliExpress em 15/11/2026 por
R$ 132,14. O "cêÂ©rebro" de casa êÂ© o servidor que jêÂ¡ funciona no
[robo-cores3-lite](https://github.com/linnoff88-dev/robo-cores3-lite) (opêÂ§êÂ£o B): Whisper ê¢â â `claude -p` pela
assinatura ê¢â â voz Chatterbox. Desenhados tambêÂ©m: cêÂ©rebro A1 (direto no OpenRouter) e A2 (servidor como ponte),
para usar longe de casa, o aviso de bateria acabando, o painel dos pais e corpos de bicho com o chaveiro como
rosto. Nada disso estêÂ¡ implementado, e nenhuma API foi chamada.

**Estado em 15/11/2026: sêÂ³ a definiêÂ§êÂ£o. Placa a caminho, nenhum firmware.**

| Para | Onde |
|---|---|
| O que êÂ©, a placa, seguranêÂ§a, ideias | [DEFINICAO.md](DEFINICAO.md) |
| Fases e critêÂ©rio de pronto | [PLANO.md](PLANO.md) |
| Regras do projeto | [CLAUDE.md](CLAUDE.md) |
| Retomar o trabalho | [handoffs/latest.md](handoffs/latest.md) |
| Fotos do anêÂºncio e ficha da placa | [referencias/](referencias/) |
| Ideia para depois: corpos de boneco e bicho com o chaveiro como rosto | [ideias/corpos/PROPOSTAS.md](ideias/corpos/PROPOSTAS.md) |

## O processo, do inêÂ­cio ao fim

Legenda: ê°Å¸Â§Â  sessêÂ£o com o Nei êÂ· ê¢Å¡â¢ê¯Â¸Â comando/script êÂ· ê°Å¸Â¤â `claude -p`

| # | Passo | Comando | Quem | Existe hoje? |
|---|---|---|---|---|
| 1 | Ler a definiêÂ§êÂ£o e responder as perguntas abertas | [handoffs/latest.md](handoffs/latest.md) | ê°Å¸Â§Â  | sim |
| 2 | Receber a placa e ligar, sem ativar o XiaoZhi | [PLANO.md](PLANO.md), F0 | ê°Å¸Â§Â  | nêÂ£o: placa a caminho |
| 3 | Ver a porta da placa | `arduino-cli board list` | ê¢Å¡â¢ê¯Â¸Â | nêÂ£o testado: sem placa |
| 4 | Subir o servidor (no outro projeto) | `python3 ~/projetos/robo-cores3-lite/servidor/servidor.py` | ê¢Å¡â¢ê¯Â¸Â | sim |
| 5 | Dentro de cada turno: escrever a resposta | `claude -p --model haiku --tools "" --strict-mcp-config --no-session-persistence ê¢â¬Â¦` (feito pelo servidor) | ê°Å¸Â¤â | sim (no robo-cores3-lite) |
| 6 | Achar pinos de êÂ¡udio nos esquemas e escolher a placa no compilador | [PLANO.md](PLANO.md), F1 | ê°Å¸Â§Â  | nêÂ£o |
| 7 | Instalar biblioteca de tela (avisar o Nei antes) | a definir | ê¢Å¡â¢ê¯Â¸Â | nêÂ£o |
| 8 | Escrever, compilar e gravar o firmware | `arduino-cli compile/upload --fqbn <a definir> firmware/chaveiro` | ê¢Å¡â¢ê¯Â¸Â | nêÂ£o |
| 9 | Conversar na bancada: 5 perguntas seguidas (cêÂ©rebro B) | [PLANO.md](PLANO.md), F2 | ê°Å¸Â§Â  | nêÂ£o |
| 10 | Gravar as frases de bateria (Chatterbox local) e testar o aviso sem rede | [PLANO.md](PLANO.md), F2b | ê¢Å¡â¢ê¯Â¸Â ê°Å¸Â§Â  | nêÂ£o |
| 11 | Configurar pelo celular (nome, Wi-Fi) e painel da famêÂ­lia (limites, histêÂ³rico) | `python3 painel/painel.py` (a criar), porta 8771; [PLANO.md](PLANO.md), F2c | ê¢Å¡â¢ê¯Â¸Â ê°Å¸Â§Â  | nêÂ£o: sêÂ³ desenho |
| 12 | Argola, capinha, persona de crianêÂ§a | [PLANO.md](PLANO.md), F3 | ê°Å¸Â§Â  | nêÂ£o |
| 13 | CêÂ©rebro A (A1 direto ou A2 ponte), sêÂ³ com autorizaêÂ§êÂ£o escrita do Nei | [PLANO.md](PLANO.md), F3b | ê°Å¸Â§Â  | nêÂ£o: sêÂ³ desenho |
| 14 | Opcionais (troca automêÂ¡tica, têÂºnel, espera, palavra de ativaêÂ§êÂ£o, guia) | [PLANO.md](PLANO.md), F4 | ê°Å¸Â§Â  | nêÂ£o |
| 15 | Guia PT/EN/ES no GitHub Pages | skill `projetos-landing-guia` | ê°Å¸Â§Â  | sim ê¢â¬â [PUBLICACAO.md](PUBLICACAO.md) |
| 16 | Portal ARCKHÉ AI, ARCKHÉbuscas e catêÂ¡logo PRO | skill `atualiza-portal` | ê°Å¸Â§Â  | ver [PUBLICACAO.md](PUBLICACAO.md) |
| 17 | TêÂ³pico no grupo ARCKHÉ.ROBOT do Telegram + MENU | skill `postar-telegram` | ê°Å¸Â§Â  | ver [PUBLICACAO.md](PUBLICACAO.md) |
| 18 | VêÂ­deo no canal lives6 e no guia | marca `<!-- VIDEO: -->` no guia | ê°Å¸Â§Â  | ver [PUBLICACAO.md](PUBLICACAO.md) |

O êÂºnico passo com `claude -p` êÂ© o 5, feito pelo servidor do robo-cores3-lite, pela assinatura, sem ferramentas.

## Regras

- Nenhuma API externa sem autorizaêÂ§êÂ£o explêÂ­cita do Nei. Isso inclui a nuvem do XiaoZhi do firmware de fêÂ¡brica.
- Claude sêÂ³ pela assinatura (`claude -p`).
- Repo pêÂºblico `linnoff88-dev/robo-chaveiro` desde 15/11/2026 (ordem do Nei: publicar no portal, no ARCKHÉ.ROBOT e no lives6).

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>