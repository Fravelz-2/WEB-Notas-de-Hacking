<p align="center">
  <a href="README.md">Español</a> · <a href="README.en.md">English</a>
</p>

<h1 align="center">Hacking Notes</h1>

<p align="center">
  <img src="public/screenshot.png" alt="Screenshot of the notes site" width="800">
</p>

<p align="center">A published notes garden. The archive is closed.</p>

A notes site built with Astro and Starlight. The collection is at [fravelz.github.io/WEB-Notas-de-Hacking](https://fravelz.github.io/WEB-Notas-de-Hacking/). It is not a product that keeps growing.

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licencia-Apache--2.0-blue" alt="Licencia Apache 2.0"></a>
  <a href="https://github.com/FraVelz/WEB-Notas-de-Hacking/actions/workflows/ci.yml"><img src="https://github.com/FraVelz/WEB-Notas-de-Hacking/actions/workflows/ci.yml/badge.svg" alt="CI status"></a>
</p>

<p align="center">
  <a href="https://skillicons.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=astro,md,nodejs,pnpm,githubactions&theme=dark&perline=6">
      <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=astro,md,nodejs,pnpm,githubactions&theme=light&perline=6">
      <img alt="Astro, Markdown, Node.js, pnpm, GitHub Actions" src="https://skillicons.dev/icons?i=astro,md,nodejs,pnpm,githubactions&perline=6">
    </picture>
  </a>
</p>

## ✨ Features

- Markdown notes published as a site.
- Apache-2.0 license and CI in `ci.yml`.
- Closed as a notes garden, not as a product.

> [!NOTE]
> The site shows the archive that is already written. It is not a board that updates itself.

## 🛠️ Tech stack

- **Astro and Starlight** — the notes site.
- **pnpm** — `pnpm dev` and `pnpm build`.

## 🚀 Quick start

```bash
pnpm install
pnpm dev
```

> [!IMPORTANT]
> `pnpm build` is the command that publishes the static site. CI uses `ci.yml`.

## 📖 Usage

Notes live in the repo content. `pnpm preview` serves the local build.

> [!TIP]
> `pnpm lint:md` checks Markdown before you touch a published note.

## 🤝 Contributing

> [!CAUTION]
> Treat it as a closed archive. Adding pages does not turn it into a new product.

Repository by [FraVelz](https://github.com/FraVelz).

## 📄 License

Apache-2.0. The text is in [LICENSE](LICENSE).
