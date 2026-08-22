# Bloom Coffee Journal — Marketing Site

The public marketing site for [Bloom Coffee Journal](https://coffeesjournal.com), built with Astro.

## Development

Requires Node.js 22.12 or newer.

```sh
npm install
npm run dev
npm run build
```

The production build is written to `dist/`. Astro generates the sitemap from the canonical site URL configured in `astro.config.mjs`.

## Structure

- `src/pages/` contains the landing page and legal pages.
- `src/components/` contains landing-page sections and the shared footer.
- `src/layouts/Layout.astro` owns document metadata and global assets.
- `src/styles/global.css` contains the responsive visual system.
- `public/` contains icons and crawler configuration.

Product links point to [app.coffeesjournal.com](https://app.coffeesjournal.com).
