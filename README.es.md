# Claude Code 2.0 en la prÃ¡ctica

[![Claude Code en la prÃ¡ctica](guia/assets/banner-es.jpg)](https://linnoff88-dev.github.io/

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## QuÃ© es

Esta guÃ­a presenta, en lenguaje sencillo, las 13 novedades mÃ¡s Ãºtiles de Claude Code, el asistente de Anthropic que trabaja con tus archivos y tu computadora. EstÃ¡ dirigida a quienes crean contenido, enseÃ±an o llevan un negocio y quieren usar la IA en el dÃ­a a dÃ­a sin saber programar. Cada novedad explica quÃ© resuelve, dÃ³nde activarla, quÃ© precauciÃ³n tener y ofrece un prompt listo para copiar y pegar. Para usarla, basta con la app de Claude en Mac o Windows y un plan pago (Pro, Max o Ultra); algunas novedades todavÃ­a estÃ¡n en prueba o solo estÃ¡n disponibles en EE. UU., y la guÃ­a lo indica en cada caso.

## ðŸ“– GuÃ­a de uso

GuÃ­a completa (las 13 novedades, cada una con un prompt listo): **https://linnoff88-dev.github.io/

Curso prÃ¡ctico, en 7 lecciones: **https://linnoff88-dev.github.io/

## Las 13 novedades

| # | Novedad | QuÃ© hace |
|---|---|---|
| 1 | Secciones por proyecto | Conversaciones, archivos y tareas de cada trabajo en un solo lugar |
| 2 | Side chat | Haz una pregunta rÃ¡pida al lado (Cmd/Ctrl + ; o `/btw`) sin ensuciar la conversaciÃ³n |
| 3 | Split view | Dos sesiones lado a lado |
| 4 | Ayudantes (subagentes) | Una conversaciÃ³n divide el trabajo y reÃºne el resultado |
| 5 | Computer use | Claude usa las apps de la computadora (vista previa, Pro/Max/Ultra) |
| 6 | Projects en la nube | El trabajo continÃºa aunque la computadora estÃ© apagada (beta) |
| 7 | Remote Control | Sigue y aprueba desde el celular (`/remote-control`) |
| 8 | Navegador integrado | Claude usa sitios web por ti (Cmd/Ctrl + Shift + B) |
| 9 | Presentaciones, diseÃ±os y paneles | Claude Slides, Design, Dashboards y Motion |
| 10 | Documentos compartidos | PÃ¡gina dinÃ¡mica que el equipo edita y comenta con @Claude |
| 11 | Comandos de barra | `/rewind`, `/context`, `/recap`, `/goal`, `/output-style` |
| 12 | Mods | Barras, avisos y comandos nuevos (versiÃ³n 2.1.287+) |
| 13 | Claude Duet | Ayudante que trae las tareas (solo EE. UU., lista de espera) |

Los 13 prompts en texto sin formato, listos para copiar: [`prompts/`](prompts/) (PT, EN, ES).

Â«Claude Code 2.0Â» es el apodo del conjunto de novedades de las versiones 2.1.x. Datos verificados en la documentaciÃ³n oficial el 01/11/2026.

## El proceso, de principio a fin

Leyenda: ðŸ§  sesiÃ³n con Nei Â· âš™ï¸ script/temporizador Â· ðŸ¤– `claude -p` / subagente

1. ðŸ§  Pedido de Nei + contenido de origen (se queda solo en local, en `origem/`, fuera de git).
2. ðŸ¤– Verificar cada afirmaciÃ³n en la documentaciÃ³n oficial â†’ `longrun/2026-11-01-claude-code-2/FATOS.md` (repo wifi).
3. âš™ï¸ Portada y banners con Codex: `longrun/2026-11-01-claude-code-2/gera-imagens.sh`.
4. ðŸ§  Escribir la guÃ­a PT en `guia/index.html` (13 tarjetas reescritas, ejemplos propios, sin citar la fuente).
5. âš™ï¸ Traducir EN/ES por partes con el traductor central: `python3 -I longrun/2026-11-01-claude-code-2/tools/traduz_guia.py ~/projetos/claude-code-2 en` (y `es`).
6. âš™ï¸ Extraer los prompts: `python3 -I longrun/2026-11-01-claude-code-2/tools/extrai_prompts.py ~/projetos/claude-code-2`.
7. ðŸ¤– Revisor independiente (agente nuevo) â†’ corregir â†’ calificaciÃ³n en `~/projetos/wifi/scripts/revisor-nota.py`.
8. âš™ï¸ Publicar: commit + push (autor linnoff88-dev) â†’ GitHub Pages mediante Actions (`.github/workflows/pages.yml`).
9. ðŸ§  Curso v7.2 (`claude-code-2-na-pratica-v72`), explicavideo 16:9 + 9:16, rtex 9:16 â†’ lives4, ARCKHÉ.CCODE, metritds y portal ARCKHÉ AI.

## Licencia

Contenido abierto y gratuito Â· [ARCKHÉ AI](https://ARCKHÉ AI)