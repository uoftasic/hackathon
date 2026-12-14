# hackathon.uoftasic.com

The website for the UofT ASIC IC Hackathon, built with [Quarto](https://quarto.org/).

- `index.qmd`: the landing page (custom HTML, styled by `styles/landing.css`).
- `asic-docs/`: documentation for the ASIC track, served at `/asic-docs/`.
- `trillium-docs/`: documentation for the Trillium (first-year) track, served at `/trillium-docs/`.
- `styles/hackathon.scss`: the dark theme, derived from the docs.uoftasic.com dark theme with yellow as the accent.

Placeholders on the landing page are marked with `class="tba"` or a `TODO` comment.

## Local preview

```bash
quarto preview
```

## Deployment

`.github/workflows/publish.yml` renders the site and deploys `_site/` to GitHub Pages on every push to `main`. The custom domain is `hackathon.uoftasic.com` (`CNAME`).
