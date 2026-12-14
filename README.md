# the singularity is here

My blog — a simple static site built with Jekyll:

- **Jekyll 4.4.1** (static site generator, native GitHub Pages support)
- **Minima 2.5.2** (the default Jekyll theme — clean, classic blog look)
- **jekyll-feed** (RSS/Atom feed at `/feed.xml`)
- **jekyll-seo-tag** (SEO metadata)
- Post URLs: `/jekyll/update/YYYY/MM/DD/post-title.html`
- Deployed automatically to GitHub Pages via GitHub Actions

## Quick start (5 minutes)

### 1. Create the GitHub repo

Create a new **public** repository on GitHub named:

```
okutrades.github.io
```

(Replace `okutrades` with your GitHub username — this special name makes it
your personal site. If you'd rather have a project site, any repo name works too.)

### 2. Push this folder to it

```bash
cd my-blog
git remote add origin https://github.com/okutrades/okutrades.github.io.git
git push -u origin main
```

### 3. Enable GitHub Pages

In the repo: **Settings → Pages → Build and deployment → Source: GitHub Actions**.

The included workflow (`.github/workflows/pages.yml`) builds and deploys the site
on every push to `main`. After ~1 minute your blog is live at
`https://okutrades.github.io`.

### 4. Personalize `_config.yml`

Already set up for you:

```yaml
title: the singularity is here   # shown in the header
description: A home for my ideas.  # tagline (edit anytime)
url: https://okutrades.github.io
# no email is shown in the footer
```

## Writing a post

Create a file in `_posts/` named `YYYY-MM-DD-slug.markdown`:

```markdown
---
layout: post
title: "My Post Title"
date: 2026-12-15
categories: jekyll update
---

Your content here, in Markdown.
```

Commit and push — the site rebuilds automatically.

## Local preview

Requires Ruby 3.x:

```bash
bundle install
bundle exec jekyll serve
# open http://localhost:4000
```

## Project layout

```
_config.yml            site settings (edit this first)
_posts/                your blog posts
index.markdown         home page (lists posts)
about.markdown         About page
Gemfile / Gemfile.lock exact dependency versions (Jekyll 4.4.1, Minima 2.5.2)
.github/workflows/     auto-deploy to GitHub Pages
```

## Notes

- This blog intentionally uses the stock, unmodified Minima theme — no CSS files
  to maintain. Minima lives in the `minima` gem (defined in `Gemfile`).
- To override a theme file later (e.g. a custom `about` page layout), copy it from
  the gem into `_layouts/` or `_includes/` in this repo — Jekyll picks repo files
  over theme files automatically.
