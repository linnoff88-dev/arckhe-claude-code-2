# Claude Code 2.0 en la prêÂ¡ctica

[![Claude Code en la prêÂ¡ctica](guia/assets/capa/capa.png)](https://linnoff88-dev.github.io/arckhe-claude-code-2/

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## QuêÂ© es

Esta guêÂ­a presenta, en lenguaje sencillo, las 13 novedades mêÂ¡s êÂºtiles de Claude Code, el asistente de Anthropic que trabaja con tus archivos y tu computadora. EstêÂ¡ dirigida a quienes crean contenido, enseêÂ±an o llevan un negocio y quieren usar la IA en el dêÂ­a a dêÂ­a sin saber programar. Cada novedad explica quêÂ© resuelve, dêÂ³nde activarla, quêÂ© precauciêÂ³n tener y ofrece un prompt listo para copiar y pegar. Para usarla, basta con la app de Claude en Mac o Windows y un plan pago (Pro, Max o Ultra); algunas novedades todavêÂ­a estêÂ¡n en prueba o solo estêÂ¡n disponibles en EE. UU., y la guêÂ­a lo indica en cada caso.

## ê°Å¸ââ GuêÂ­a de uso

GuêÂ­a completa (las 13 novedades, cada una con un prompt listo): **https://linnoff88-dev.github.io/arckhe-claude-code-2/

Curso prêÂ¡ctico, en 7 lecciones: **https://linnoff88-dev.github.io/arckhe-claude-code-2/

## Las 13 novedades

| # | Novedad | QuêÂ© hace |
|---|---|---|
| 1 | Secciones por proyecto | Conversaciones, archivos y tareas de cada trabajo en un solo lugar |
| 2 | Side chat | Haz una pregunta rêÂ¡pida al lado (Cmd/Ctrl + ; o `/btw`) sin ensuciar la conversaciêÂ³n |
| 3 | Split view | Dos sesiones lado a lado |
| 4 | Ayudantes (subagentes) | Una conversaciêÂ³n divide el trabajo y reêÂºne el resultado |
| 5 | Computer use | Claude usa las apps de la computadora (vista previa, Pro/Max/Ultra) |
| 6 | Projects en la nube | El trabajo continêÂºa aunque la computadora estêÂ© apagada (beta) |
| 7 | Remote Control | Sigue y aprueba desde el celular (`/remote-control`) |
| 8 | Navegador integrado | Claude usa sitios web por ti (Cmd/Ctrl + Shift + B) |
| 9 | Presentaciones, diseêÂ±os y paneles | Claude Slides, Design, Dashboards y Motion |
| 10 | Documentos compartidos | PêÂ¡gina dinêÂ¡mica que el equipo edita y comenta con @Claude |
| 11 | Comandos de barra | `/rewind`, `/context`, `/recap`, `/goal`, `/output-style` |
| 12 | Mods | Barras, avisos y comandos nuevos (versiêÂ³n 2.1.287+) |
| 13 | Claude Duet | Ayudante que trae las tareas (solo EE. UU., lista de espera) |

Los 13 prompts en texto sin formato, listos para copiar: [`prompts/`](prompts/) (PT, EN, ES).

êÂ«Claude Code 2.0êÂ» es el apodo del conjunto de novedades de las versiones 2.1.x. Datos verificados en la documentaciêÂ³n oficial el 01/11/2026.

## El proceso, de principio a fin

Leyenda: ê°Å¸Â§Â  sesiêÂ³n con Nei êÂ· ê¢Å¡â¢ê¯Â¸Â script/temporizador êÂ· ê°Å¸Â¤â `claude -p` / subagente

1. ê°Å¸Â§Â  Pedido de Nei + contenido de origen (se queda solo en local, en `origem/`, fuera de git).
2. ê°Å¸Â¤â Verificar cada afirmaciêÂ³n en la documentaciêÂ³n oficial ê¢â â `longrun/2026-11-01-arckhe-claude-code-2/FATOS.md` (repo wifi).
3. ê¢Å¡â¢ê¯Â¸Â Portada y banners con Codex: `longrun/2026-11-01-arckhe-claude-code-2/gera-imagens.sh`.
4. ê°Å¸Â§Â  Escribir la guêÂ­a PT en `guia/index.html` (13 tarjetas reescritas, ejemplos propios, sin citar la fuente).
5. ê¢Å¡â¢ê¯Â¸Â Traducir EN/ES por partes con el traductor central: `python3 -I longrun/2026-11-01-arckhe-claude-code-2/tools/traduz_guia.py ~/projetos/claude-code-2 en` (y `es`).
6. ê¢Å¡â¢ê¯Â¸Â Extraer los prompts: `python3 -I longrun/2026-11-01-arckhe-claude-code-2/tools/extrai_prompts.py ~/projetos/claude-code-2`.
7. ê°Å¸Â¤â Revisor independiente (agente nuevo) ê¢â â corregir ê¢â â calificaciêÂ³n en `~/projetos/wifi/scripts/revisor-nota.py`.
8. ê¢Å¡â¢ê¯Â¸Â Publicar: commit + push (autor linnoff88-dev) ê¢â â GitHub Pages mediante Actions (`.github/workflows/pages.yml`).
9. ê°Å¸Â§Â  Curso v7.2 (`claude-code-2-na-pratica-v72`), explicavideo 16:9 + 9:16, rtex 9:16 ê¢â â lives4, ARCKHÉ.CCODE, metritds y portal ARCKHÉ AI.

## Licencia

Contenido abierto y gratuito êÂ· [ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-ai/)