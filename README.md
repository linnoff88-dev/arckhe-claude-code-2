# Claude Code 2.0 na prÃ¡tica

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![Claude Code na prÃ¡tica](guia/assets/banner.jpg)](https://inematds.github.io/claude-code-2/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

Este guia mostra, em linguagem simples, as 13 novidades mais Ãºteis do Claude Code, o assistente da Anthropic que trabalha nos seus arquivos e no seu computador. Ã‰ para quem cria conteÃºdo, ensina ou toca um negÃ³cio e quer usar a IA no dia a dia sem saber programar. Cada novidade traz o que ela resolve, onde ligar, um cuidado e um prompt pronto para colar. Para usar, basta o app do Claude no Mac ou no Windows e um plano pago (Pro, Max ou Ultra); algumas novidades ainda estÃ£o em teste ou sÃ³ nos EUA, e o guia avisa em cada uma.

## ðŸ“– Guia de uso

Guia completo (as 13 novidades, com prompt pronto em cada uma): **https://inematds.github.io/claude-code-2/guia/**

Curso com prÃ¡tica, em 7 aulas: **https://inematds.github.io/claude-code-2-na-pratica-v72/**

## As 13 novidades

| # | Novidade | O que faz |
|---|---|---|
| 1 | SeÃ§Ãµes por projeto | Conversas, arquivos e tarefas de cada trabalho num lugar sÃ³ |
| 2 | Side chat | Pergunta rÃ¡pida do lado (Cmd/Ctrl + ; ou `/btw`) sem sujar a conversa |
| 3 | Split view | Duas sessÃµes lado a lado |
| 4 | Ajudantes (subagentes) | Uma conversa divide o trabalho e junta o resultado |
| 5 | Computer use | O Claude usa os apps do computador (prÃ©via, Pro/Max/Ultra) |
| 6 | Projects na nuvem | Trabalho continua com o computador desligado (beta) |
| 7 | Remote Control | Acompanhar e aprovar pelo celular (`/remote-control`) |
| 8 | Navegador embutido | O Claude usa sites por vocÃª (Cmd/Ctrl + Shift + B) |
| 9 | Slides, designs e painÃ©is | Claude Slides, Design, Dashboards e Motion |
| 10 | Docs compartilhados | PÃ¡gina viva que a equipe edita e comenta com @Claude |
| 11 | Comandos de barra | `/rewind`, `/context`, `/recap`, `/goal`, `/output-style` |
| 12 | Mods | Faixas, avisos e comandos novos (versÃ£o 2.1.287+) |
| 13 | Claude Duet | Ajudante que traz as tarefas (sÃ³ EUA, lista de espera) |

Os 13 prompts em texto puro, para copiar: [`prompts/`](prompts/) (PT, EN, ES).

"Claude Code 2.0" Ã© o apelido do pacote de novidades das versÃµes 2.1.x. Fatos conferidos na documentaÃ§Ã£o oficial em 01/11/2026.

## O processo, do inÃ­cio ao fim

Legenda: ðŸ§  sessÃ£o com o Nei Â· âš™ï¸ script/timer Â· ðŸ¤– `claude -p` / subagente

1. ðŸ§  Pedido do Nei + conteÃºdo de origem (fica sÃ³ local, em `origem/`, fora do git).
2. ðŸ¤– Conferir cada afirmaÃ§Ã£o na documentaÃ§Ã£o oficial â†’ `longrun/2026-11-01-claude-code-2/FATOS.md` (repo wifi).
3. âš™ï¸ Capa e banners pelo Codex: `longrun/2026-11-01-claude-code-2/gera-imagens.sh`.
4. ðŸ§  Escrever o guia PT em `guia/index.html` (13 cartÃµes reescritos, exemplos prÃ³prios, sem citar a fonte).
5. âš™ï¸ Traduzir EN/ES em pedaÃ§os pelo tradutor central: `python3 -I longrun/2026-11-01-claude-code-2/tools/traduz_guia.py ~/projetos/claude-code-2 en` (e `es`).
6. âš™ï¸ Extrair os prompts: `python3 -I longrun/2026-11-01-claude-code-2/tools/extrai_prompts.py ~/projetos/claude-code-2`.
7. ðŸ¤– Revisor independente (agente novo) â†’ corrigir â†’ nota em `~/projetos/wifi/scripts/revisor-nota.py`.
8. âš™ï¸ Publicar: commit + push (autor inematds) â†’ GitHub Pages por Actions (`.github/workflows/pages.yml`).
9. ðŸ§  Curso v7.2 (`claude-code-2-na-pratica-v72`), explicavideo 16:9 + 9:16, rtex 9:16 â†’ lives4, INEMA.CCODE, metritds e portal inema.club.

## LicenÃ§a

ConteÃºdo aberto e gratuito Â· [INEMA.CLUB](https://inema.club)

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>