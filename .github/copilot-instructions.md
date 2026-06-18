# TernasxTheme — Copilot Instructions

> Custom Ghost theme for **laternasinistrorsa.it**, forked from [TryGhost/Starter](https://github.com/TryGhost/Starter). Italian-language blog with a red/dark color scheme. Requires **Ghost >= 5.0.0**.
> Reference: [Ghost Theme Docs](https://docs.ghost.org/themes/)

## Structure

The theme follows the [Ghost theme structure](https://docs.ghost.org/themes/structure/). Required files: `index.hbs`, `post.hbs`, `package.json`.

```
├── assets/
│   ├── css/           # Source stylesheets (loaded directly via {{asset}}, NOT bundled)
│   │   ├── vars.css   # CSS custom properties, @font-face (Geist + Inter fallback)
│   │   ├── index.css  # Header, dropdown menu, footer, global layout
│   │   ├── home.css   # Homepage grid layout, news list cards
│   │   ├── content.css# Shared Ghost content + Koenig card styling (used by post/page)
│   │   ├── post.css   # Post-only layout and navigation
│   │   ├── page.css   # Page-only layout
│   │   └── archive.css# Tag/author archive layouts and cards
│   ├── built/        # Rollup output (IIFE JS + PostCSS bundle) — do NOT edit directly
│   ├── fonts/        # Geist-Regular, Geist-Medium, Geist-Black (.woff/.woff2)
│   ├── images/       # Theme SVGs (logo, vectors)
│   └── js/index.js   # Rollup entry — currently only `import "../css/index.css"`
├── partials/
│   └── pagination.hbs  # Pagination partial with inline <style> block
├── default.hbs       # Base layout: <html>, <head>, header, footer, inline menu JS
├── index.hbs         # Homepage (context: index/home) - fallback se non si usa routes.yaml
├── page-home.hbs     # Homepage editabile (usata con routes.yaml + page Ghost con slug "home")
├── post.hbs          # Single post (context: post)
├── page.hbs          # Static page (context: page)
├── tag.hbs           # Tag archive (context: tag)
├── author.hbs        # Author archive (context: author)
├── error.hbs         # Error pages (404/500) with inline <style>
└── package.json      # Theme config: image_sizes, custom settings, posts_per_page
```

### Templates

- `default.hbs` — Layout wrapper. All templates extend it with `{{!< default}}`. Contains `{{ghost_head}}`, `{{ghost_foot}}`, `{{asset}}` helpers, and the inline `<script>` for the dropdown menu.
- `index.hbs` — Homepage with `{{#foreach posts limit="5"}}` for a news feed. Fallback se non si usa `routes.yaml`.
- `page-home.hbs` — Homepage editabile tramite Ghost Admin. Usa `{{#post}}` per titolo/excerpt/content dalla page "home", mantiene la sezione news con `{{#get "posts"}}`. **Richiede setup `routes.yaml`** (vedi sezione Routing).
- `post.hbs` — Uses `{{#post}}` block helper to access post data. Navigation text in Italian: "Prossimo articolo" / "Articolo precedente".
- `page.hbs` — Uses `{{#post}}` (pages use the post context). Conditionally shows title/feature image via `{{#if @page.show_title_and_feature_image}}`.
- `tag.hbs` / `author.hbs` — Archive pages with `{{#foreach posts}}` grids and `{{pagination}}` partial. Author page heading: "Articoli di {{name}}".
- `error.hbs` — Italian error messages. Uses `{{#match statusCode "404"}}` for specific copy.
- Custom one-off templates follow Ghost convention: `page-{slug}.hbs`, `tag-{slug}.hbs`, `author-{slug}.hbs`.

### Helpers (required)

The theme uses these [required Ghost helpers](https://docs.ghost.org/themes/structure/#helpers):
- `{{asset "css/vars.css"}}` — Fingerprinted asset URLs
- `{{body_class}}` — Context-aware CSS classes on `<body>` (e.g. `home-template`, `post-template`)
- `{{ghost_head}}` / `{{ghost_foot}}` — Ghost injected metadata and scripts
- `{{navigation}}` — Site navigation from Ghost Admin (used in dropdown menu)
- `{{img_url feature_image size="s"}}` — Responsive image URLs with defined sizes

### Partials

Only `partials/pagination.hbs` exists. Include with `{{> pagination}}`. New partials go in `partials/` and are referenced with `{{> partial-name}}`.

## Contexts

Each URL maps to a [context](https://docs.ghost.org/themes/contexts/) that determines available data and template:

| Context | Template | Body Class | Key Data |
|---------|----------|------------|----------|
| index (home) | `index.hbs` | `home-template` | `posts` collection, `{{@site}}` |
| post | `post.hbs` | `post-template` | `{{#post}}` block, `{{next_post}}`, `{{prev_post}}` |
| page | `page.hbs` | `page-template` | `{{#post}}` block (pages use post context) |
| tag | `tag.hbs` | `tag-template` | `{{name}}`, `{{description}}`, `posts` |
| author | `author.hbs` | `author-template` | `{{name}}`, `{{bio}}`, `{{profile_image}}`, `posts` |
| error | `error.hbs` | `error-template` | `{{statusCode}}`, `{{message}}` |

Use `{{#is "index"}}` to detect context (e.g. conditionally loading `home.css` in `default.hbs`).

## Styling

### CSS Architecture

CSS is loaded directly via `{{asset}}` helpers in `default.hbs`, **not** through the Rollup PostCSS bundle. Place new styles in the correct source file:

| File | Scope |
|------|-------|
| `vars.css` | Custom properties, `@font-face`, font variables |
| `index.css` | Header, dropdown menu, footer, global body styles |
| `home.css` | Homepage-only (`.homepage`, `.news-section`, `.article` cards) |
| `content.css` | Shared Ghost `{{content}}` output + Koenig cards (scoped to `.gh-content`) |
| `post.css` | Post-only layout and navigation |
| `page.css` | Page-only layout |
| `archive.css` | Tag/author archive layout and cards |

CSS is conditionally loaded in `default.hbs` by context:
- `content.css` for `post, page, tag, author`
- `post.css` for `post`
- `page.css` for `page`
- `archive.css` for `tag, author`
- `home.css` for `index`

### Color System (`vars.css`)

- `--rosso-terna: #bf1925` — Primary red (header, buttons, tags, accents)
- `--lilla: #cf93ff` — Lilac (post titles, content headings, links)
- `--sfondo-scuro: #282828` — Dark background for post containers
- `--sfondo-testo: #323232` — Content page body background
- `--home-split: 60%` — Homepage split: red left panel / `#4a1b1f` right panel
- Homepage header/footer use split backgrounds via `::before`/`::after` pseudo-elements
- Non-home pages: full red header via `body:not(.home-template)` selectors

### Typography (`vars.css`)

- `var(--font-regular)` — Geist-Regular (body text)
- `var(--font-medium)` — Geist-Medium (article titles, navigation)
- `var(--font-black)` — Geist-Black (main headings, homepage title)
- Fallback chain: Geist → Inter (Google Fonts) → system sans-serif

### Ghost Content Styling (`content.css`)

The `{{content}}` helper outputs HTML from the Ghost editor. `content.css` must style:
- Standard elements: headings (`.gh-content h1-h6` use `--lilla`), `blockquote` (left border `--rosso-terna`), lists, code blocks
- Image cards: `.kg-image-card`, `.kg-width-wide`, `.kg-width-full` — support wide/full breakout styles
- Editor cards: Ghost auto-includes `cards.min.css`/`cards.min.js` via `{{ghost_head}}` for gallery, bookmark, toggle, callout, audio, video, file, button, and signup cards (configurable via `config.card_assets` in `package.json`)
- Scope all content styles to `.gh-content` (templates add this class to `.post-content` and `.page-content`)

### Homepage Layout (`home.css`)

- CSS Grid: `grid-template-columns: var(--home-split) 1fr` — left (red intro) + right (dark news list)
- News cards: `.article` with `.article-link` grid (`160px` image + content)
- Responsive breakpoint at `≤992px`: `--home-split: 100%`, layout stacks vertically

### Dropdown Menu (`index.css` + `default.hbs`)

- Inline JS in `default.hbs` toggles `.open` on `.dropdown-menu` and rotation on `.menu-icon`
- CSS animation: `max-height` transition with `overflow: hidden`
- On homepage, dropdown width is limited to `var(--home-split)`

## Custom Settings

Defined in `package.json` → `config.custom` ([docs](https://docs.ghost.org/themes/custom-settings/)). Accessed in templates via `@custom`:

| Setting | Type | Options | Usage |
|---------|------|---------|-------|
| `navigation_layout` | select | Logo on the left / Logo in the middle / Stacked | `data-navigation-layout="{{@custom.navigation_layout}}"` on `.header` |
| `color_scheme` | select | Light / Dark / Auto | `data-color-scheme="{{@custom.color_scheme}}"` on `<body>` |
| `post_image_style` | select | Wide / Full / Small / Hidden | `data-image-style="{{@custom.post_image_style}}"` on `.post` |

## Assets & Images

Image sizes in `package.json` → `config.image_sizes` ([docs](https://docs.ghost.org/themes/assets/)):

| Name | Width | Used for |
|------|-------|----------|
| `xs` | 150px | — |
| `s` | 300px | News list thumbnails (`{{img_url feature_image size="s"}}`) |
| `m` | 600px | Post cards, author avatars |
| `l` | 1000px | — |
| `xl` | 2000px | Feature images in post/page templates |

Use `{{img_url image size="m"}}` in templates. For responsive srcsets, combine multiple sizes.

## Commands

| Command | Purpose |
|---------|---------|
| `npm run dev` | Watch mode with livereload (Rollup watches `.hbs`, CSS, JS) |
| `npm run build` | Production build (minified CSS/JS → `assets/built/`) |
| `npm run zip` | Build + create `.zip` for Ghost upload |
| `npm run test` | Run [`gscan`](https://docs.ghost.org/themes/gscan/) theme validator (auto-builds first via `pretest`) |

## Development Setup

1. Symlink into Ghost: `ln -s /path/to/TernasxTheme /ghost/content/themes/ternasx-ghost-theme`
2. `npm install`
3. `npm run dev` — livereload at `localhost`. Restart Ghost (`ghost restart`) for `package.json` changes.

## When Editing

- **CSS**: Place in the correct source file by scope (see table above). These load directly, not via Rollup.
- **JS**: `assets/js/index.js` only imports CSS. New modules go there; small scripts use inline `<script>` in templates (established pattern).
- **New templates**: Use Ghost naming (`page-{slug}.hbs`, `custom-{name}.hbs`). Always start with `{{!< default}}`.
- **New partials**: Place in `partials/`, include with `{{> partial-name}}`.
- **Content card styling**: Ghost auto-injects card CSS/JS. Override individual cards by targeting `.kg-*` classes in `post.css`, or exclude specific cards via `config.card_assets.exclude` in `package.json`.
- **Routing**: Default Ghost routing (`routes.yaml`) is used — homepage collection at `/`, taxonomies at `/tag/{slug}/` and `/author/{slug}/`.
- **Language**: All user-facing strings **must be in Italian**.

## Routing & Editable Homepage

### Default (senza routes.yaml)
`index.hbs` viene usato per `/` con testi hardcoded da `{{@site.title}}` e `{{@site.description}}`.

### Homepage editabile (con routes.yaml)
Per gestire la homepage dall'editor Ghost:

1. **Crea `routes.yaml`** in `/ghost/content/settings/` (esempio in `other/routes.yaml`):
```yaml
routes:
  /:
    template: page-home
    data: page.home

collections:
  /articoli/:
    permalink: /articoli/{slug}/
    template: post
```

2. **Carica in Ghost Admin**: Settings → Labs → Routes → Upload YAML

3. **Crea Page "home"**: 
   - New Page nell'admin Ghost
   - Slug: `home`
   - Visibile solo quando routes.yaml è attivo
   - Title → diventa il titolo homepage
   - Excerpt → sottotitolo
   - Content → contenuto editabile extra (opzionale)

4. **Sezione News**: Rimane automatica con ultimi 5 post via `{{#get "posts" limit="5"}}`

**Pro**: Testi homepage editabili visualmente, senza toccare il tema.  
**Contro**: Richiede configurazione routes.yaml iniziale.
