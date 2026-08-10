# Technical Documentation Hub: `GachaDeadlines`

This technical wiki serves as a line-by-line developer guide for the Gacha Deadlines Tracker. Select a file from the repository structure below to view its detailed code walkthrough, functional analysis, and implementation details.

---

## 📂 Root Directory Overview

### ⚙️ Project Configuration & Workflows

| File | Purpose | Documentation Link |
|------|---------|-------------------|
| `.github/workflows/test42` | CI/CD pipeline configuration | [View Actions Workflow](test42-walkthrough) |
| `.nojekyll` | Disables Jekyll build process for GitHub Pages | [View .nojekyll Guide](nojekyll-guide) |
| `CONTRIBUTING.md` | Contribution guidelines & JSON structures | [View Contributor Guidelines](contributing-guidelines) |
| `README.md` | High-level project overview & landing page | [View README Documentation](readme-documentation) |

---

### 🌐 Core Web Files

| File | Function | Technical Analysis |
|------|----------|-------------------|
| `index.html` | Semantic HTML5 layout & DOM injection points | [View index.html Walkthrough](index-html-walkthrough) |
| `style.css` | CSS variables, utility classes, responsive media queries | [View style.css Walkthrough](style-css-walkthrough) |
| `script.js` | JavaScript logic, global state, time-calculation functions | [View script.js Walkthrough](script-js-walkthrough) |

---

### 🖼️ Graphic Assets & Application Icons

| Asset | Resolution | Purpose |
|-------|------------|---------|
| `avatar.png` | Variable | User avatar display |
| `favicon.ico` | 16×16 / 32×32 | Legacy browser shortcut icon |
| `favicon-16x16.png` | 16×16 | Standard web browser tab icon |
| `favicon-32x32.png` | 32×32 | Standard web browser tab icon |
| `android-chrome-192x192.png` | 192×192 | Android PWA installation |
| `android-chrome-512x512.png` | 512×512 | Android PWA installation |
| `apple-touch-icon.png` | 180×180 | iOS web clip icon |

---

### 📑 SEO & Metadata

| File | Analysis Scope |
|------|---------------|
| `site.webmanifest` | [View Webmanifest Parameters](webmanifest-parameters) – PWA manifest, theme colors, display modes |
| `sitemap.xml` | [View Sitemap Structure](sitemap-structure) – Search engine indexing schema |

---

> ### 📚 Wiki Navigation Guide
>
> - **Home** — This page (repository architecture overview)
> - **script js** — Complete line-by-line JavaScript documentation (countdown engine, timezone logic, event database)
> - **Additional pages** — Coming soon for `index.html` and `style.css` deep dives

---

> ### ⚠️ Technical Architecture Notes
>
> - Single-page application (SPA) architecture with dynamic DOM injection
> - No server-side dependencies—fully client-side JavaScript operation
> - Event data stored statically in `script.js` (requires manual updates)
> - Timezone handling via regional offset calculator (`getGameOffset()`)
> - CORS-free deployment (no external API calls required)