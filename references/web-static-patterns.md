# Web Static & SPA Patterns

Coverage **medium** per siti web statici, single-page application semplici, static site generators.

## Detection rapida

| Indizio | Tipo |
|---|---|
| `index.html` in root + nessun bundler config | HTML/CSS/JS vanilla |
| `vite.config.js` + `index.html` + `src/main.ts` | **Vite vanilla SPA** |
| `astro.config.mjs` + `src/pages/` | **Astro** (SSG/SSR ibrido) |
| `hugo.toml` / `config.toml` + `content/` + `layouts/` | **Hugo** (Go-based SSG) |
| `_config.yml` + `_posts/` + Gemfile con `jekyll` | **Jekyll** (Ruby-based SSG) |
| `.eleventy.js` / `eleventy.config.js` + `_includes/` | **Eleventy (11ty)** (JS-based SSG) |
| `gatsby-config.js` | **Gatsby** (React SSG) |
| `next.config.js` con `output: "export"` | **Next.js Static Export** |
| `_quarto.yml` | **Quarto** (academic/scientific publishing) |
| `mkdocs.yml` | **MkDocs** (Python, doc sites) |
| `docusaurus.config.js` | **Docusaurus** (Meta, doc sites React-based) |
| `vitepress` in deps | **VitePress** (Vue-based doc sites) |

---

## HTML/CSS/JS vanilla

### Detection
- `index.html` in root, no bundler
- `<script src="...">` con file JS locali (no `type="module"` o con)
- CSS in `<link>` o `<style>`

### Pattern comuni
- Multi-page: file HTML separati (`index.html`, `about.html`, `contact.html`)
- Shared header/footer: spesso duplicato (anti-DRY) o tramite include manuale
- Asset path: `/css/`, `/js/`, `/img/`, `/fonts/`
- Build: nessuno, deploy diretto del file system

### Modern vanilla
- ES modules: `<script type="module" src="main.js">`
- Import maps: `<script type="importmap">`
- Web Components: `customElements.define`
- HTMX: progressive enhancement via attributes

### Hosting
- Static hosts: Netlify, Vercel, GitHub Pages, Cloudflare Pages, S3+CloudFront
- Tipicamente `index.html` come entry, redirect SPA via `_redirects` (Netlify) o `vercel.json`

---

## Static Site Generators (SSG)

### Astro
- **Astro Islands**: zero JS by default, idratazione selettiva
- `src/pages/` → file-based routing
- `src/layouts/` → layout components
- `src/components/` → componenti (.astro, o React/Vue/Svelte/Solid)
- Content collections: `src/content/<collection>/`
- Output: HTML statico, SSR opzionale, server endpoints

Struttura tipica:
```
src/
├── pages/                    # Routes (index.astro, about.astro)
├── layouts/                  # Layout.astro
├── components/               # Card.astro, Header.astro
├── content/                  # Markdown collections
│   ├── blog/
│   └── config.ts             # Collection schema (Zod)
├── styles/
└── env.d.ts
public/                       # Static assets served as-is
astro.config.mjs
```

### Hugo (Go)
- Velocissimo (Go binary), no JS bundling
- `content/` markdown + frontmatter
- `layouts/` templates (Go template syntax)
- `themes/` riusabili
- `data/` JSON/YAML/TOML data files
- `static/` asset serviti as-is

### Jekyll (Ruby)
- GitHub Pages native default
- `_posts/`, `_layouts/`, `_includes/`
- Liquid templating
- Plugins via Gemfile

### Eleventy (11ty)
- Più flessibile, vari template engine (Nunjucks, Liquid, Markdown, EJS, Handlebars)
- `_includes/`, `_layouts/`
- `.eleventy.js` config-based

### Docusaurus
- React-based, doc-focused
- MDX support nativo
- `docs/`, `blog/`, `src/pages/`
- Versioning built-in
- i18n built-in

### MkDocs (Python)
- Markdown → site
- `mkdocs.yml` config
- Material for MkDocs è il theme dominante
- Plugin ecosystem ricco

---

## SPA Single-Page Application (semplice)

### Vite vanilla
- Bundler senza framework
- `index.html` punto di ingresso
- `src/main.ts` / `src/main.js`
- HMR built-in
- Output `dist/`

### Single-page con React/Vue/Svelte (no SSR)
- Vite o Create React App (deprecated)
- Routing: react-router, vue-router, svelte-spa-router
- Deploy: static host con fallback a `index.html` (SPA mode)

---

## Build tools per static

### Bundlers
- **Vite** (modern default)
- **Webpack** (legacy)
- **Parcel** (zero-config)
- **esbuild** standalone
- **Rollup** (libraries, raro per static site)

### CSS
- **PostCSS** (Tailwind, autoprefixer, nesting)
- **Sass/SCSS** (legacy ma ancora comune)
- **Less** (raro)
- **Tailwind CSS**: spesso usato anche per static (`tailwind.config.js`; nelle versioni recenti può non esserci e la config sta nel CSS, `@import "tailwindcss"`)

### Image optimization
- `astro:assets` (Astro)
- `next/image` (Next)
- `sharp` (Node, image processing)
- Plugin Vite: `vite-imagetools`, `vite-plugin-image-optimizer`

---

## SEO & metadata patterns

- `<head>` con OpenGraph, Twitter Cards
- Sitemap: `sitemap.xml` (auto-generato in molti SSG)
- Robots: `robots.txt`
- Structured data: JSON-LD nel `<head>`

---

## Deployment patterns

### Static hosting
- **Vercel**: `vercel.json`, deploy via git push o CLI
- **Netlify**: `netlify.toml`, `_redirects`
- **Cloudflare Pages**: integration con Cloudflare DNS/Workers
- **GitHub Pages**: `gh-pages` branch o GitHub Actions
- **AWS S3 + CloudFront**: classic AWS static hosting
- **Surge.sh**: CLI deploy

### CDN-first
- Tutti gli asset via CDN
- Edge caching aggressive
- Invalidation strategy (build → invalidate cache)

---

## Common antipatterns

- **Unminified JS/CSS** in production
- **Render-blocking resources** non lazy-loaded
- **No favicons / manifest** → bad UX su mobile
- **No 404.html** → host shows default
- **CSS in document `<style>`** quando dovrebbe essere external
- **inline JS large** invece di external + cache
- **Mancanza meta viewport** → mobile rotta
- **HTTP-only assets** quando il sito è HTTPS (mixed content)
