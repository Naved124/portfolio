# Portfolio

The one-page portfolio at https://navedkhan.dev/portfolio/. Hand-built Jekyll, no theme gem, deployed to GitHub Pages with GitHub Actions.

The first screen states four facts. Every section after it opens with one of those facts and then shows the proof. Dark only, one typeface (Geist), and one piece of motion: the four facts arrive in turn on load (off with reduced motion).

## Local development

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000/portfolio/

## Updating

- `_data/advisories.yml`: one entry per project reported to. While a report is in triage only the target, count, severity and status show. Once published, add `id` (GHSA or CVE) and `url` and the status column links to it. The "Found N" count on the page is the sum of `count`.
- `_data/projects.yml`: Tephra and Fulgurite use `built` and `links`; the other projects show `name`, `what`, `lang` and their first link.
- `index.html`: the claims, the numbers, and the About list.
- `assets/portfolio-card.png`: the link preview (1200x630).

## Structure

- `_config.yml`: site metadata and contact links
- `_layouts/default.html`: top bar and footer
- `assets/css/style.css`: all styles
- `assets/fonts/geist/`: Geist and Geist Mono (SIL OFL 1.1)
- `.github/workflows/jekyll.yml`: builds and deploys to Pages on every push to `main`
