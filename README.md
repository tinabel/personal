# tinabellvance.com

A static site built with [Zola](https://www.getzola.org/) and hosted on GitHub Pages.

## Development

```sh
brew install zola
zola serve          # http://127.0.0.1:1111, reloads on change
zola build          # writes the site to public/
```

## Layout

| Path         | Contents                               |
| ------------ | -------------------------------------- |
| `content/`   | Pages and writings (Markdown)          |
| `templates/` | Tera templates                         |
| `sass/`      | Stylesheets                            |
| `static/`    | Images and JavaScript, copied as is    |
| `design/`    | Source artwork, not published          |
| `zola.toml`  | Site settings                          |

## Adding a writing

Create `content/writings/my-title.md`. The filename becomes the URL.

```yaml
---
title: "My title"
date: 2026-01-31
extra:
  summary: Shown on the Writing page.
---
```

Add `draft: true` to keep it unpublished. A future date does **not** hide a writing.

Zola treats `{{`, `{%` and `{#` in Markdown as template syntax, including inside code blocks. Wrap such text in `{% raw %}` and `{% endraw %}`.

## Deployment

Pushing to `main` runs `.github/workflows/deploy.yml`. To upgrade Zola, change both `ZOLA_VERSION` and `ZOLA_SHA256` there.
