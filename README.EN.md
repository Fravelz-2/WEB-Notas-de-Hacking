# Hacking notes

[Versión en español](./README.md)

Cybersecurity notes, focused on pentesting. Static documentation site: notes are Markdown and the sidebar sets their order.

| | |
| --- | --- |
| Autor | [Fravelz](https://github.com/FraVelz) |
| Licencia | Apache-2.0. See [LICENSE](./LICENSE). |
| Sitio | https://fravelz.github.io/WEB-Notas-de-Hacking/ |

## Stack

- Astro, Starlight
- Markdown / MDX
- pnpm

## Base layout

Repository skeleton. Inner files change; these pieces stay.

```text
src/
  content/      notes
  pages/        site pages
  styles/       theme
public/         static files
scripts/       tasks
```

## Run

```bash
pnpm install
pnpm dev
```
