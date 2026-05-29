# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run develop       # Start with autoReload enabled (development)
npm run start         # Start without autoReload (production)
npm run build         # Build the admin panel
npm run seed:example  # Seed demo content (runs scripts/seed.js standalone)
npm run deploy        # Deploy to Strapi Cloud
```

There is no test suite or linter configured in this project.

## Architecture

This is a **Strapi v5** headless CMS project (v5.28.0) configured as a blog template. It exposes a REST/GraphQL API and an admin panel at `http://localhost:1337`.

### Content Types

Defined in `types/generated/contentTypes.d.ts`:

| Type | Kind | Draft & Publish |
|------|------|----------------|
| `api::article.article` | Collection | Yes |
| `api::author.author` | Collection | No |
| `api::category.category` | Collection | No |
| `api::about.about` | Single Type | No |
| `api::global.global` | Single Type | No |

**Article** has: `title`, `description` (max 80 chars), `slug` (UID from title), `cover` (media), `author` (manyToOne), `category` (manyToOne), `blocks` (dynamic zone).

**Global** has: `siteName`, `siteDescription`, `favicon`, `defaultSeo` (embedded SEO component). Used for site-wide settings.

### Shared Components (`shared.*`)

Used in dynamic zones on Article, About:
- `shared.media` — single file attachment
- `shared.quote` — `title` + `body`
- `shared.rich-text` — `body` (Markdown)
- `shared.slider` — multiple images
- `shared.seo` — `metaTitle`, `metaDescription`, `shareImage`

### Bootstrap & Seed

`src/bootstrap.js` runs on every server startup. It calls `seedExampleApp()`, which checks a `pluginStore` flag (`initHasRun`) and imports demo data only on the first run. The seed imports in order: categories → authors → articles → global → about, uploads images from `data/uploads/`, and sets public `find`/`findOne` permissions on all content types.

`scripts/seed.js` contains the same logic but also bootstraps a full Strapi instance so it can run standalone via `npm run seed:example`. To re-seed, clear the database first (delete `.tmp/data.db` for SQLite).

### Database

Defaults to SQLite at `.tmp/data.db`. Switch by setting `DATABASE_CLIENT=mysql` or `DATABASE_CLIENT=postgres` and the corresponding `DATABASE_*` environment variables. See `config/database.js` for all supported env vars.

### Strapi v5 API Patterns

Use the Document Service API for application content types:
```js
strapi.documents('api::article.article').create({ data: { ... } });
strapi.documents('api::article.article').findMany({ filters: { ... } });
```

Use the legacy query API for plugin types (no Document Service support):
```js
strapi.query('plugin::users-permissions.role').findOne({ where: { type: 'public' } });
strapi.query('plugin::upload.file').findOne({ where: { name: 'foo' } });
```

### Environment Setup

Copy `.env.example` to `.env` and populate all required secrets (`APP_KEYS`, `API_TOKEN_SALT`, `ADMIN_JWT_SECRET`, `TRANSFER_TOKEN_SALT`, `JWT_SECRET`). The server listens on `HOST=0.0.0.0` / `PORT=1337` by default.

### Admin Customization

`src/admin/app.example.js` and `src/admin/vite.config.example.js` are templates. Rename them (remove `.example`) to activate admin panel customization or custom Vite config.

### REST API Defaults

Configured in `config/api.js`: `defaultLimit=25`, `maxLimit=100`, `withCount=true`.
