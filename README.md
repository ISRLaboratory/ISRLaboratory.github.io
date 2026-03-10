# ISR Laboratory Project Pages

This repository hosts the ISR Laboratory website for publications, paper pages, and research demos using GitHub Pages and Jekyll.

## Local Development

```bash
bundle install
bundle exec jekyll serve
```

Open `http://127.0.0.1:4000` in your browser.

## Repository Layout

- `index.md`: homepage with featured papers.
- `papers.md`: central listing of all papers where front matter contains `paper: true`.
- `2026/<paper-slug>/`: one folder per paper containing `index.md` and paper-specific assets.
- `_layouts/`: shared site and paper layouts.
- `_includes/`: reusable fragments for authors and video links.
- `assets/css/style.css`: global site styling.
- `docs/CONTRIBUTING.md`: practical workflow for adding new papers.

## Adding a New Paper

1. Duplicate `2026/template-paper/`.
2. Rename the copied folder to your paper slug.
3. Update front matter and content in `index.md`.
4. Replace placeholder images in that folder.
5. Add external video links in `video_links`.

## Asset Policy

Keep paper-specific images and files inside that paper folder whenever practical, for example:

- `2026/example-paper/teaser.png`
- `2026/example-paper/method.png`
