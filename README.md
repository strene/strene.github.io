# strene.github.io

Personal website of Øystein Klemetsdal, built with [Hugo](https://gohugo.io/) and the
[PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme (git submodule in `themes/PaperMod`).

## Local preview

```bash
git submodule update --init --recursive   # first time only
hugo server
```

Then open <http://localhost:1313/>.

## Where things live

| What | File |
|---|---|
| Site settings, home page text, menu, social links | `hugo.toml` |
| About page | `content/about.md` |
| Publications | `data/publications.yaml` |
| Talks | `data/talks.yaml` |
| Organized events | `data/events.yaml` |
| Supervised students | `data/students.yaml` |
| Blog posts | `content/posts/<date>-<slug>/index.md` (images next to `index.md`) |
| Slides, posters, PDFs | `static/files/` (link as `/files/name.pdf`) |
| List rendering | `layouts/_shortcodes/entries.html`, `layouts/_shortcodes/events.html` |
| Custom styling | `assets/css/extended/entries.css` |

Entries in the data files are listed newest first within each section; the list numbers are
generated automatically. Fields for publications and talks: `authors`, `year`, `title`, `venue`
(Markdown), and optionally `note`, `doi`, `book_doi`, `url`, `pdf`, `video`, `sharedit`, `open_access`.

## New blog post

```bash
hugo new content posts/2026-12-01-my-post/index.md
```

## Deployment

Pushing to `master` runs `.github/workflows/hugo.yml`, which builds the site with a pinned Hugo
version and publishes it to GitHub Pages. In the repository settings, *Pages → Build and deployment
→ Source* must be set to **GitHub Actions**.
