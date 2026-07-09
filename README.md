# lazy-blog

A simple, accessible, and lightweight static blog. Write your posts in Markdown, run a single command, deploy the result anywhere a static site can live.

No database. No build framework. No client-side markdown rendering. Just a Node.js script that turns `.md` files into HTML pages.

## Quick Start

You need [Node.js](https://nodejs.org/) 20 or later installed.

```bash
git clone https://github.com/snowmeister/lazy-blog.git
cd lazy-blog
npm install
npm run build
```

The finished site is in the `dist/` directory. Open `dist/index.html` in a browser to see it, or upload `dist/` to any static host.

## How It Works

Posts live as `.md` files in the `posts/` directory. The build script reads each file, converts the body to HTML, and writes one HTML page per post into `dist/<slug>/index.html`. The root `dist/index.html` lists the posts newest-first.

A `dist/posts.json` file is also written. The JavaScript that runs in the browser reads this file to populate the navigation, the tag filter, and the pagination.

The generated site works without JavaScript: each post has its own URL and the post body is real HTML in the file, not a runtime fetch.

## Adding a Post

Create a new `.md` file in `posts/`. The filename should end in `.md`. The contents start with a YAML front matter block:

```markdown
---
title: "My New Post"
description: "A short summary used on the blog roll."
tags:
  - opinion
  - general
date: 2026-07-08
---

The body of the post goes here. Standard Markdown is supported.
```

| Field | Required | Notes |
|---|---|---|
| `title` | yes | The post's display title. |
| `tags` | yes | An array of tag strings. Used for the filter. |
| `description` | no | A short summary. Used in the blog roll's post card. |
| `date` | no | ISO date string. If omitted, the file's last-modified time at build is used. Note: if the post is checked into git, the mtime will be the clone time, not the original write time — set an explicit `date` in front matter for stable history. |
| `slug` | no | Override the URL slug. If omitted, the first five words of the title are used. |
| `image` | no | Reserved for future use. The default templates do not render this field. If you want a per-post hero image or social-media preview, customise the template and use this field. |

Then run `npm run build` again. The new post appears in the output.

## Customising the Site

| Want to change | Edit |
|---|---|
| How a post page looks | `scripts/templates/post.html` |
| How the blog roll looks | `scripts/templates/index.html` |
| Colours, fonts, layout | `css/style.css` (CSS variables are at the top) |
| Client-side nav behaviour | `js/main.js` |
| How slugs are derived | The `SLUG_WORD_COUNT` constant in `scripts/build.js` |

The two template files use simple `{{PLACEHOLDER}}` substitution. The available placeholders are documented in comments at the top of each template.

## Deploying

The `dist/` directory is a complete static site. It can be deployed to any static host — Vercel, Netlify, GitHub Pages, an S3 bucket, a USB stick, anything. There is no server-side requirement and no build step on the host. Upload `dist/` and you're done.

The generated pages use a `{{BASE_PATH}}` placeholder for asset and link URLs. The build substitutes `'./'` for the root page and `'../'` for per-post pages, so the site works at the URL root of any host (e.g. `https://example.com/`) and at subpath hosts (e.g. `https://example.com/my-blog/`). If you need to deploy to a different base path, edit the `basePath` arguments in `scripts/build.js` (`buildPosts` for per-post pages, `writeIndex` for the root).

### GitHub Pages (automated)

A GitHub Actions workflow at `.github/workflows/deploy.yml` builds the site and publishes it to GitHub Pages on every push to `main`.

To enable it on your fork:

1. In your repo's **Settings → Pages**, set **Source** to **GitHub Actions**.
2. Push to `main`. The first deploy creates the `github-pages` environment and publishes the site.

The workflow auto-detects whether the repo is a user page or a project page by comparing the repo name to `<owner>.github.io`. For a project page (e.g. `lazy-blog`), it sets `BASE_PATH=./lazy-blog/` so all asset and link URLs are relative to the project root. For a user page (repo named `<owner>.github.io`), it sets `BASE_PATH=/` so the site deploys at the URL root.

To override the auto-detected path, set a `BASE_PATH` variable in your repo's **Settings → Variables and secrets → Actions → Variables**. The value should end with `/` (e.g. `./my-blog/` or `/`).

## Markdown Reference

The "How to Use This Template" post in the example content walks through the Markdown features lazy-blog supports. For a general Markdown reference, see `docs/markdown-cheatsheet.md`. Note that lazy-blog only supports a subset of the syntax described there — anything outside the common subset may not render correctly.

## Project Structure

```
lazy-blog/
├── posts/                  # source: .md files, the only thing you author
├── scripts/
│   ├── build.js            # the build script
│   └── templates/          # HTML templates for the per-post page and the root
├── css/                    # styles, copied into dist/ as-is
├── js/                     # browser scripts, copied into dist/ as-is
├── images/                 # post images, copied into dist/ as-is
├── docs/                   # reference documentation
├── .github/workflows/      # GitHub Actions deploy workflow
└── dist/                   # generated output (gitignored)
```

## Previous Versions

Lazy-blog has been completely rewritten. The current version is a static-site generator: posts are Markdown files, `npm run build` produces a complete static site in `dist/`, and the result is deployed as-is.

The previous version was a single-page app that fetched Markdown at runtime. That version is preserved on the [`legacy-spa`](../tree/legacy-spa) branch for anyone who wants to continue using it. It will not be maintained further.

## License

MIT. See `LICENSE`.
