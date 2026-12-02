# blog

Source for Ruben Rekhi's blog, built with [Jekyll](https://jekyllrb.com) and hosted for free on GitHub Pages.

- If this repo is called `blog`, the site is at **https://rubenrekhi.github.io/blog/**
- If it's renamed to `rubenrekhi.github.io`, the site is at **https://rubenrekhi.github.io/**

Links, images and share previews adjust to the repo name automatically, so nothing in the code needs to change if you rename it.

## Turning the site on (one-time)

1. *(Optional)* To serve the blog at `rubenrekhi.github.io` rather than `rubenrekhi.github.io/blog`, rename the repo: **Settings → General → Repository name** → `rubenrekhi.github.io` → **Rename**. Do this before sharing any links, because old `/blog/...` links stop working after a rename.
2. **Settings → Pages → Build and deployment**: set **Source** to **Deploy from a branch**, then **Branch** to `main` and the folder to `/ (root)`, and click **Save**.
3. After a minute or two the live URL appears at the top of the Pages settings. You can follow each build in the **Actions** tab.

## Writing a post

Add a Markdown file to `_posts/` named `YYYY-MM-DD-your-post-slug.md`. The slug becomes the URL, for example `/your-post-slug/`.

```markdown
---
title: "Post title"
description: "One or two sentences. Shown on the homepage and in link previews."
image:                          # optional: cover image, also used for link previews
  path: /assets/images/your-post-slug/cover.jpg
  width: 2400
  height: 1200
  alt: "What the cover image shows"
x_url: https://x.com/...        # optional: adds a "Discuss on X" link at the end
---

Write the post in Markdown here.
```

Put the post's images in `assets/images/your-post-slug/` and add them with:

```liquid
{% include figure.html src="/assets/images/your-post-slug/chart.png" alt="What the image shows" caption="Optional caption" layout="wide" %}
```

`layout="wide"` lets charts and diagrams extend past the text column on large screens. There's also a link preview card:

```liquid
{% include link-card.html url="https://example.com" title="Title" description="One line about it" %}
```

Commit to `main` and GitHub Pages republishes the site in a minute or so. You can also add files directly on github.com with **Add file → Create new file**.

## Previewing locally

You need Ruby 3.x. Then run:

```sh
bundle install
bundle exec jekyll serve
```

and open http://localhost:4000. The `Gemfile` pins the same Jekyll version and plugins that GitHub Pages uses.

## Where things are

| Path | What it is |
| --- | --- |
| `_config.yml` | Site title, description and profile links |
| `index.md` | The bio on the homepage |
| `_posts/` | Blog posts |
| `_layouts/`, `_includes/` | Page templates, figure and link-card snippets |
| `assets/css/style.css` | All styling, including dark mode |
| `assets/images/` | Images, one folder per post |
