# Your Docs Site Name

Short description of what this site documents and who it is for.

![CI](https://img.shields.io/github/actions/workflow/status/IQKV/YOUR-REPO/build-nodejs-project.yml?label=CI)
![License](https://img.shields.io/github/license/IQKV/YOUR-REPO)

---

## What this site covers

<!-- Describe the product(s) this site documents and the audience it serves. -->

This documentation site ships with four pre-built guides covering the full iQ Key Value
platform. Each guide is a plain Markdown file under `docs/` — edit the content, register
new pages in the sidebar, and the site rebuilds.

**Platform overview** — introduces the platform, the two applications it ships with
(the tenant-facing app and the platform admin console), and how workspace models work.

**Tenant app guide** — end-user walkthrough covering sign-up and email verification,
sign-in and workspace selection, password reset, and the dashboard.

**Platform admin guide** — operator manual covering admin sign-in and session rules,
the dashboard metrics, and user and organization management.

**Home page** — VitePress home layout with a hero section, three value cards, and
calls to action into the overview and the two app guides.

---

## Feature status

| Feature                     | Status | Notes                               |
| --------------------------- | ------ | ----------------------------------- |
| Home landing page           | Done   | Hero + feature cards                |
| Platform overview           | Done   |                                     |
| Tenant app guide            | Done   |                                     |
| Platform admin guide        | Done   |                                     |
| Top nav and sidebar         | Done   |                                     |
| Local search                | Done   | Offline, no external service        |
| GitHub edit links           | Done   |                                     |
| Custom stylesheet overrides | Done   |                                     |
| Dev container (Node 24)     | Done   |                                     |
| Static build + nginx image  | Done   |                                     |
| Release automation          | Done   | release-it + conventional changelog |

---

## Adding content

- Add or edit guides as Markdown files in `docs/`.
- Register every new page in the `sidebar` array in `docs/.vitepress/config.mts` — an
  unregistered page is unreachable from the navigation.
- Use frontmatter (`prev` / `next`) where in-page navigation needs explicit control.
- Theme overrides go in `docs/.vitepress/theme/` (`style.css`).
- Run `pnpm docs:build` to verify the site builds before merging.

---

## Tech Stack

- VitePress 1.6 · Vue 3.5
- TypeScript for config and theme entry points
- OxFmt · OxLint · Stylelint
- Husky · lint-staged · commitlint · release-it

---

## Quick Start

```bash
git clone https://github.com/IQKV/YOUR-REPO.git
cd YOUR-REPO

pnpm install

pnpm docs:dev
# → http://localhost:5173
```

For setup details, scripts, and deployment see the
[developer README](README.boilerplate.md).

---

## License

MIT — see [LICENSE](LICENSE).

## Contributing

[Contributing Guidelines](.github/CONTRIBUTING.md) · [Code of Conduct](.github/CODE_OF_CONDUCT.md)
