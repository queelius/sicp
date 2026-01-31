# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A collection of blog posts exploring ideas from *Structure and Interpretation of Computer Programs* (SICP) — on abstraction, composition, and computation as a medium for expressing ideas. Posts also appear on [metafunctor.com](https://metafunctor.com/series/sicp/).

## Build Commands

```bash
make docs        # Build mkdocs site (cleans first, copies posts to docs/post/, runs mkdocs build)
make docs-serve  # Serve locally at localhost:8000 (copies posts, runs mkdocs serve)
make docs-clean  # Remove site/ and docs/post/
```

Dependencies: `pip install mkdocs mkdocs-material`

## Architecture

The build copies `post/*/` into `docs/post/` before mkdocs processes them. The `post/` directory is the source of truth for content; `docs/post/` is generated and gitignored.

Navigation is manually curated in `mkdocs.yml` (reverse chronological). When adding a new post, you must add its nav entry there.

Math rendering uses MathJax v3 configured in `docs/javascripts/mathjax.js` with `\(...\)` for inline and `\[...\]` for display math.

## Adding a New Post

1. Create `post/YYYY-MM-DD-slug/index.md`
2. Add nav entry in `mkdocs.yml` under `Posts:` (newest first)
3. Use this frontmatter format:

```yaml
---
title: "Post Title"
date: YYYY-MM-DD
draft: false
tags: [tag1, tag2, sicp]
categories: [Category1, Category2]
series: ["sicp"]
series_weight: NUMBER          # controls ordering within the series
description: "Short description"
linked_project: [project1]     # optional: references to external projects
---
```

## Content Conventions

- Posts use admonition blocks, fenced code with syntax highlighting (Python, C++, R, Bash, JSON, Scheme), and MathJax math notation
- Inline math: `\(...\)`, display math: `\[...\]`
- Internal cross-references use relative paths: `/post/YYYY-MM-DD-slug/`
- All posts belong to `series: ["sicp"]` and should include `sicp` in tags
