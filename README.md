# Notas de Hacking

[English version](./README.EN.md)

Apuntes de ciberseguridad, con foco en pentesting. Sitio estático de documentación: las notas están en Markdown y la barra lateral las ordena.

| | |
| --- | --- |
| Autor | [Fravelz](https://github.com/FraVelz) |
| Licencia | Apache-2.0. Ver [LICENSE](./LICENSE). |
| Sitio | https://fravelz.github.io/WEB-Notas-de-Hacking/ |

## Tecnologías

- Astro, Starlight
- Markdown / MDX
- pnpm

## Estructura base

Esqueleto del repositorio. El contenido interno cambia; estas piezas se mantienen.

```text
src/
  content/      notas
  pages/        páginas del sitio
  styles/       tema
public/         estáticos
scripts/       tareas
```

## Puesta en marcha

```bash
pnpm install
pnpm dev
```
