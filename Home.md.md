# Repository Architecture & File Directory

This technical wiki serves as a line-by-line developer guide. Select a file from the repository structure below to view its detailed code walkthrough, functional analysis, and implementation details.

---

### 📂 Root Directory

#### ⚙️ Project Configuration & Workflows
*   **`.github/workflows/`** – [[View Actions Workflow|github-workflows]] (Documentation for automated CI/CD pipelines, e.g., `test42`).
*   **`.nojekyll`** – [[View .nojekyll Guide|nojekyll]] (Explanation of why this file bypasses the GitHub Pages Jekyll build process).
*   **`CONTRIBUTING.md`** – [[View Contributor Guidelines|contributing-md]] (Guidelines, JSON structures, and rules for project contributors).
*   **`README.md`** – [[View README Documentation|readme-md]] (The high-level project overview and repository landing page).

#### 🌐 Core Web Files
*   **`index.html`** – [[View index.html Walkthrough|index-html]] (Comprehensive walkthrough of the semantic HTML5 layout and DOM injection points).
*   **`style.css`** – [[View style.css Walkthrough|style-css]] (Detailed analysis of CSS variables, utility classes, and responsive media queries).
*   **`script.js`** – [[View script.js Walkthrough|script-js]] (Deep dive into the JavaScript logic, global state, and time-calculation functions).

#### 🖼️ Graphic Assets & Application Icons
*   **`avatar.png`** – [[View Avatar Assets|avatar-png]] (Usage and resolution requirements for user avatars).
*   **`favicon.ico`** – [[View Legacy Favicon|favicon-ico]] (The legacy browser shortcut icon configuration).
*   **`favicon-16x16.png` & `favicon-32x32.png`** – [[View Standard Favicons|favicons-png]] (Standard web browser tab icons).
*   **`android-chrome-192x192.png` & `android-chrome-512x512.png`** – [[View Android Icons|android-icons]] (High-resolution icons for Android devices and Chrome PWA installations).
*   **`apple-touch-icon.png`** – [[View iOS Apple Icon|apple-touch-icon]] (iOS-specific web clip icon configuration for Apple devices).

#### 📑 SEO & Metadata
*   **`site.webmanifest`** – [[View Webmanifest Parameters|site-webmanifest]] (Analysis of the PWA manifest parameters, theme colors, and display modes).
*   **`sitemap.xml`** – [[View Sitemap Structure|sitemap-xml]] (Structure of the search engine indexing schema for GachaDeadlines).
