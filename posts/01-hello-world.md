---
title: "Hello, World!"
description: "Welcome to your new blog. Here's how to get started."
tags:
  - example
  - general
date: 2026-07-01
slug: hello-world
---

Welcome to your new blog. This is the first post.

## Adding your own content

To add a new post, create a `.md` file in the `/posts` directory. Each post is a Markdown file with a small block of YAML at the top — the "front matter" — that holds the metadata for the post.

Here's what a complete post looks like:

```markdown
---
title: "My First Post"
description: "A short summary of the post."
tags:
  - introduction
  - general
date: 2026-07-08
---

The body of the post goes here. Standard Markdown is supported.
```

The `title` and `tags` fields are required. The `description` and `date` fields are optional — if you omit `date`, the build will use the file's last-modified time.

## Building the site

After you've added or edited a post, run the build:

```bash
npm run build
```

This reads every `.md` file in `/posts`, converts the body to HTML, and writes the finished static site to `/dist`. The `/dist` directory is the whole site — open `dist/index.html` in a browser, or upload it to any static host.

## What's next

The next post walks through the Markdown features supported by the build. When you're ready, delete this post and the cheatsheet, and start writing.
