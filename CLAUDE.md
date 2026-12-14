# Documentation lives in `/docs` (Wikidown wiki)

- The `/docs` folder is a Wikidown wiki and the published
  darkmatter.consulting site: structured markdown with `.order` navigation
  files, rendered by `wikidown export-html` via
  `.github/workflows/pages.yml`.
- Never edit `/docs/*.md` directly. Use the `wikidown` CLI
  (`new`, `write`, `edit`, `write-section`, `append`, `move`) so `.order`
  files and breadcrumbs stay consistent, and run
  `wikidown check-links --root docs` after content changes.
- Content changes go in wiki pages. List-like changes (nav, contact
  details) go in `docs/_data/*.json`. Per-page meta descriptions go in
  `docs/_data/seo.json`; blog post date/author/description go in
  `docs/_data/blog.json`.
- Templates (`docs/_layouts/`, `docs/_includes/`, `docs/assets/site.css`)
  are left alone unless the task is explicitly about the site's look or
  structure.
- Do not push without Mark's go-ahead.
