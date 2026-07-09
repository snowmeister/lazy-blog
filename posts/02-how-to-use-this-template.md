---
title: "How to Use This Template"
description: "A quick reference for the Markdown features supported by the build."
tags:
  - guide
  - markdown
date: 2026-07-03
slug: how-to-use-this-template
---

This template uses standard Markdown. Anything you can write in a regular `.md` file will render correctly in the built site.

## Headings

```markdown
# Heading 1
## Heading 2
### Heading 3
```

## Text Formatting

- **Bold**: `**Bold**`
- *Italic*: `*Italic*`
- `Inline code`: `` `Inline code` ``

## Links

```markdown
[Link text](https://example.com)
```

## Lists

Unordered:

- Item one
- Item two
- Item three

Ordered:

1. First
2. Second
3. Third

## Code Blocks

Use triple backticks to fence a code block. The language is optional but useful for syntax highlighting:

```markdown
```js
const greeting = 'Hello, World!';
console.log(greeting);
```
```

## Quotes

> A line of quoted text.
> Multiple lines stack into the same blockquote.

## Images

Add the image file to the `/images` directory at the repo root. Reference it from a post with:

```markdown
![A description of the image](/images/your-image.png)
```

The build copies `/images` into the output, so the absolute path works on any deployment.

## What to read next

The `README.md` in the repo root has the full build and deployment instructions, including how to customise the layout and colour scheme.
