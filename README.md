![modeltex-er logo](logo.png)

# modeltex-er - Entity-relationship diagrams with TikZ

Chen, crow's foot and UML notations from one description. Part of the ModelTeX family of diagram packages (modeltex-bpmn, modeltex-uml, modeltex-base, ...); it uses [modeltex-base](https://github.com/xexeo/ModelTeX-base) for what every package does the same way: nodes, links, routing (straight, curved, orthogonal) and the label keys `label pos`, `label at`, `label align`, `label rotate`.

Status: First version (0.1.0).

Web site: https://xexeo.github.io/ModelTeX-er/

Every diagram has two languages: an **easy language** (short commands) and a **TikZ language** (styles and macros on which the easy one is built).

## Source

Everything comes from `modeltex-er.dtx` (literate program). `modeltex-er.ins` is written by hand; `latex modeltex-er.ins` generates `modeltex-er.sty`, and `lualatex modeltex-er.dtx` typesets the manual.

## Roadmap to 1.0

Version plan for this package (each step is a tagged release; the version number grows by 0.0.1 for fixes between steps):

- **0.2**: icons: `\erkey`, `\erfk`, `\erattr`, `\ernull`, option `icons=true`
- **0.3**: IDEF1X cardinalities (P, Z) and Chen total participation
- **0.4**: n-ary and weak relationships, identifying relationships
- **0.5**: subtype clusters and crow's foot variants
- **0.6**: complete manual and examples
- **0.7**: test matrix: pdfLaTeX, LuaLaTeX, MiKTeX
- **0.9**: API freeze
- **1.0**: stable release

## Declaration of AI use

This package was written by Claude Sonnet 5.5 (claude-sonnet-5-5) through Claude Code, 2026-12-19; human review pending.

License: LPPL 1.3c.
