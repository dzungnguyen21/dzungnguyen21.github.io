+++
title = "Welcome — how this site works"
date = 2026-12-24
description = "A quick tour of the setup: Zola, Markdown, and how to add new posts."
[taxonomies]
tags = ["meta", "zola"]
+++

This site is a static portfolio and research blog built with [Zola](https://www.getzola.org/), a
static site generator written in **Rust**.

## How to add a new post

1. Create a Markdown file in `content/blog/`, e.g. `content/blog/my-idea.md`.
2. Add front matter at the top:

```toml
+++
title = "My idea"
date = 2026-12-24
description = "One-sentence summary shown in the list."
[taxonomies]
tags = ["research", "idea"]
+++
```

3. Write the body in Markdown, then run:

```sh
zola serve
```

and open <http://127.0.0.1:1111> to preview.

## Writing with Markdown

You can use **bold**, *italics*, [links](https://example.com), block quotes, and math-style
notation. Code blocks are syntax-highlighted:

```rust
fn main() {
    println!("Hello, research!");
}
```

> A block quote for emphasis — useful when quoting a paper.

## Building for deployment

```sh
zola build
```

The static site is written to `public/`. Push it to a Git repository and enable GitHub Pages
(or drag it to Netlify/Vercel) to publish.
