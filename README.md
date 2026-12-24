# Research Portfolio & Blog

A minimalist, academic-style online CV + research blog, built with
[Zola](https://www.getzola.org/) (a static site generator written in Rust).

## Requirements

- [Rust](https://rustup.rs/) (installed via `rustup`)
- [Zola](https://www.getzola.org/documentation/getting-started/installation/) (`winget install getzola.zola`)

## Preview locally

```sh
zola serve
```

Then open <http://127.0.0.1:1111>. The site rebuilds and reloads automatically
when you edit a file.

## Build for production

```sh
zola build
```

The static site is written to `public/`.

## Project structure

```
blog-research/
├── config.toml          # Site settings (name, links, base_url, ...)
├── content/
│   ├── _index.md        # Homepage intro
│   ├── cv/
│   │   └── _index.md    # Your CV (Markdown)
│   └── blog/
│       ├── _index.md    # Blog index (sort + pagination settings)
│       └── *.md         # Individual posts
├── templates/           # HTML templates (Tera)
├── static/
│   └── style.css        # Theme
└── public/              # Generated site (gitignore this)
```

## Editing your details

1. **`config.toml`** — set your name, role, affiliation, email, social links, and
   `base_url` (your final domain).
2. **`content/_index.md`** — homepage intro paragraph.
3. **`content/cv/_index.md`** — fill in your CV sections (interests, education,
   experience, publications, skills).
4. **`content/blog/*.md`** — write posts in Markdown.

### Adding a post

Create `content/blog/my-post.md`:

```toml
+++
title = "My post title"
date = 2026-12-24
description = "One-line summary."
[taxonomies]
tags = ["research", "idea"]
+++

Your Markdown body here.
```

## Deploying

The `public/` folder is a plain static site. Host it on any static host:

- **GitHub Pages** — push to a repo, enable Pages from `main` (or a `/docs` folder).
- **Netlify / Vercel** — build command `zola build`, publish directory `public`.
- **Cloudflare Pages** — same settings.

## Going further

- Add a photo to `static/` and reference it in `content/_index.md`.
- Add more taxonomies (e.g. `categories`) in `config.toml`.
- Tweak colors/fonts in `static/style.css` (CSS variables at the top).
- Enable full-text search with `build_search_index = true` in `config.toml`.
