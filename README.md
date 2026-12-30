# Aditya Kumar Singh: portfolio site

A single static page: `index.html` plus certificate images in `certs/` (plain HTML, CSS and JavaScript, no build step).

## Add before going live
- `resume.pdf` is the résumé the View and Download buttons open. Replace it to update.
- `photo.jpg` (square headshot) next to `index.html`. It replaces the "AKS" circle automatically.
- Projects live in the `P` array in the script; each entry fills a card and its full-page deep dive.

## Hosting options
1. GitHub Pages: push these files to a repo named `0Advi.github.io`, enable Pages on `main`. Free, URL `https://0advi.github.io`.
2. Vercel: import the repo as a static site (no framework, no build command). Free on Hobby, custom domain supported.
3. Netlify or Cloudflare Pages: same as Vercel, drag-and-drop deploy works too.

Edit content in the arrays at the top of the `<script>` block (`jobs`, `P`, `certs`, `skills`).
