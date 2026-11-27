# Nordic Studio — Bugmega Sample Theme

A minimal Scandinavian agency & SaaS starter theme built for **Bugmega** (`fastpress_ast`).

## Included Files
- `theme.json` — Theme metadata (`name`, `description`, `category`, `baseTheme`, `accentColor`, `previewImage`)
- `preview.svg` — Automatic Theme Market preview artwork
- `layouts/Layout.astro` — Master layout with `SiteHeader`, `Footer`, `siteConfig.json`, `fonts.json`, and `pageCustomCode`
- `components/SiteHeader.astro` — Header Builder-compatible responsive header
- `components/Footer.astro` — Footer Builder-compatible footer
- `pages/*.astro` — All 7 page templates supporting Bugmega Page Editor `customData` (`isCustom`, `html`, `css`)
- `styles/global.css` — Theme design tokens and responsive layout rules

## How to Use with GitHub
1. Create a new **public** repository on GitHub (e.g. `nordic-studio-theme`).
2. Extract this zip and push its contents to the `main` branch.
3. Open **Bugmega → `/admin/themes`**, paste your GitHub repository URL, and click **Fetch from GitHub**.
4. The preview image (`preview.svg`) and `theme.json` fields will load automatically!
