# Claude Code 2.0 na prêÂ¡tica

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![Claude Code na prêÂ¡tica](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

Este guia mostra, em linguagem simples, as 13 novidades mais êÂºteis do Claude Code, o assistente da Anthropic que trabalha nos seus arquivos e no seu computador. êâ° para quem cria conteêÂºdo, ensina ou toca um negêÂ³cio e quer usar a IA no dia a dia sem saber programar. Cada novidade traz o que ela resolve, onde ligar, um cuidado e um prompt pronto para colar. Para usar, basta o app do Claude no Mac ou no Windows e um plano pago (Pro, Max ou Ultra); algumas novidades ainda estêÂ£o em teste ou sêÂ³ nos EUA, e o guia avisa em cada uma.

## ê°Å¸ââ Guia de uso

Guia completo (as 13 novidades, com prompt pronto em cada uma): **https://linnoff88-dev.github.io/

Curso com prêÂ¡tica, em 7 aulas: **https://linnoff88-dev.github.io/

## As 13 novidades

| # | Novidade | O que faz |
|---|---|---|
| 1 | SeêÂ§êÂµes por projeto | Conversas, arquivos e tarefas de cada trabalho num lugar sêÂ³ |
| 2 | Side chat | Pergunta rêÂ¡pida do lado (Cmd/Ctrl + ; ou `/btw`) sem sujar a conversa |
| 3 | Split view | Duas sessêÂµes lado a lado |
| 4 | Ajudantes (subagentes) | Uma conversa divide o trabalho e junta o resultado |
| 5 | Computer use | O Claude usa os apps do computador (prêÂ©via, Pro/Max/Ultra) |
| 6 | Projects na nuvem | Trabalho continua com o computador desligado (beta) |
| 7 | Remote Control | Acompanhar e aprovar pelo celular (`/remote-control`) |
| 8 | Navegador embutido | O Claude usa sites por vocêÂª (Cmd/Ctrl + Shift + B) |
| 9 | Slides, designs e painêÂ©is | Claude Slides, Design, Dashboards e Motion |
| 10 | Docs compartilhados | PêÂ¡gina viva que a equipe edita e comenta com @Claude |
| 11 | Comandos de barra | `/rewind`, `/context`, `/recap`, `/goal`, `/output-style` |
| 12 | Mods | Faixas, avisos e comandos novos (versêÂ£o 2.1.287+) |
| 13 | Claude Duet | Ajudante que traz as tarefas (sêÂ³ EUA, lista de espera) |

Os 13 prompts em texto puro, para copiar: [`prompts/`](prompts/) (PT, EN, ES).

"Claude Code 2.0" êÂ© o apelido do pacote de novidades das versêÂµes 2.1.x. Fatos conferidos na documentaêÂ§êÂ£o oficial em 01/11/2026.

## O processo, do inêÂ­cio ao fim

Legenda: ê°Å¸Â§Â  sessêÂ£o com o Nei êÂ· ê¢Å¡â¢ê¯Â¸Â script/timer êÂ· ê°Å¸Â¤â `claude -p` / subagente

1. ê°Å¸Â§Â  Pedido do Nei + conteêÂºdo de origem (fica sêÂ³ local, em `origem/`, fora do git).
2. ê°Å¸Â¤â Conferir cada afirmaêÂ§êÂ£o na documentaêÂ§êÂ£o oficial ê¢â â `longrun/2026-11-01-claude-code-2/FATOS.md` (repo wifi).
3. ê¢Å¡â¢ê¯Â¸Â Capa e banners pelo Codex: `longrun/2026-11-01-claude-code-2/gera-imagens.sh`.
4. ê°Å¸Â§Â  Escrever o guia PT em `guia/index.html` (13 cartêÂµes reescritos, exemplos prêÂ³prios, sem citar a fonte).
5. ê¢Å¡â¢ê¯Â¸Â Traduzir EN/ES em pedaêÂ§os pelo tradutor central: `python3 -I longrun/2026-11-01-claude-code-2/tools/traduz_guia.py ~/projetos/claude-code-2 en` (e `es`).
6. ê¢Å¡â¢ê¯Â¸Â Extrair os prompts: `python3 -I longrun/2026-11-01-claude-code-2/tools/extrai_prompts.py ~/projetos/claude-code-2`.
7. ê°Å¸Â¤â Revisor independente (agente novo) ê¢â â corrigir ê¢â â nota em `~/projetos/wifi/scripts/revisor-nota.py`.
8. ê¢Å¡â¢ê¯Â¸Â Publicar: commit + push (autor linnoff88-dev) ê¢â â GitHub Pages por Actions (`.github/workflows/pages.yml`).
9. ê°Å¸Â§Â  Curso v7.2 (`claude-code-2-na-pratica-v72`), explicavideo 16:9 + 9:16, rtex 9:16 ê¢â â lives4, ARCKHê.CCODE, metritds e portal ARCKHê AI.

## LicenêÂ§a

ConteêÂºdo aberto e gratuito êÂ· [ARCKHê AI](https://ARCKHê AI)

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>