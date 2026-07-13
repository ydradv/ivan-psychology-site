# Jekyll + GitHub Pages + GitHub Actions — Guidelines for Claude Code

This document provides complete instructions for building, configuring, and deploying a Jekyll static site via GitHub Pages with GitHub Actions CI/CD. Follow these guidelines precisely when creating or modifying any Jekyll project.

---

## 1. Project Structure

Jekyll uses "convention over configuration". Files and folders starting with `_` are internal and are NOT copied to the output folder verbatim.

```
my-site/
├── _config.yml            # Primary site configuration (YAML)
├── Gemfile                # Ruby gem dependencies
├── Gemfile.lock           # Locked gem versions — ALWAYS commit this
├── index.md               # Homepage (or index.html)
├── about.md               # Example static page
│
├── _posts/                # Blog posts (chronological content)
│   └── YYYY-MM-DD-title.md  # STRICT naming format — date required!
│
├── _drafts/               # Unpublished posts (no date in filename)
│   └── my-draft.md
│
├── _layouts/              # HTML templates wrapping pages/posts
│   ├── default.html
│   └── post.html
│
├── _includes/             # Reusable snippets (header, footer, nav)
│   ├── header.html
│   └── footer.html
│
├── _data/                 # Site data files (YAML/JSON/CSV/TSV)
│   └── navigation.yml     # Accessible via site.data.navigation
│
├── _sass/                 # Sass partials (imported into main CSS)
│   └── _variables.scss
│
├── assets/                # Static files — copied as-is to output
│   ├── css/
│   ├── js/
│   └── images/
│
├── _site/                 # Generated output — ADD TO .gitignore
├── .jekyll-cache/         # Build cache — ADD TO .gitignore
└── .github/
    └── workflows/
        └── deploy.yml     # GitHub Actions deployment workflow
```

### Critical naming rules
- Posts: `_posts/YYYY-MM-DD-my-post-title.md` — date in filename is **mandatory**
- Drafts: `_drafts/my-draft.md` — no date
- Collections: `_collection_name/` — must match name defined in `_config.yml`

### .gitignore (always include)
```
_site/
.jekyll-cache/
.jekyll-metadata
.bundle/
vendor/
node_modules/
```

---

## 2. Gemfile

```ruby
source "https://rubygems.org"

# Use github-pages gem to mirror GitHub's build environment exactly.
# This prevents version drift between local and CI builds.
gem "github-pages", group: :jekyll_plugins

# Fix for Ruby 3.0+ — webrick was removed from stdlib
gem "webrick"

group :jekyll_plugins do
  gem "jekyll-seo-tag"
  gem "jekyll-sitemap"
  gem "jekyll-feed"
  gem "jekyll-include-cache"
end
```

> **Rule:** Always run `bundle install` after modifying Gemfile.
> Always commit `Gemfile.lock` — it ensures GitHub Actions uses identical gem versions.

---

## 3. _config.yml

### Personal / Organization site (`username.github.io`)
```yaml
title: "My Site"
description: "Site description for SEO"
author: "Your Name"

# For personal site served at root domain
url: "https://username.github.io"
baseurl: ""

# Theme
theme: minima  # or remote_theme for GitHub Pages

# Plugins (must be on GitHub Pages whitelist)
plugins:
  - jekyll-seo-tag
  - jekyll-sitemap
  - jekyll-feed
  - jekyll-include-cache

# Exclude from build — prevents unnecessary processing
exclude:
  - Gemfile
  - Gemfile.lock
  - README.md
  - vendor/
  - node_modules/
  - .github/

# Markdown processor
markdown: kramdown
highlighter: rouge
```

### Project site (`username.github.io/repo-name`)
```yaml
url: "https://username.github.io"
baseurl: "/repo-name"   # REQUIRED — must match repository name exactly
```

> **Critical:** `baseurl` must be set to `/repo-name` for project pages.
> Leave `baseurl: ""` for personal/organization sites.

---

## 4. Front Matter

Every file Jekyll should process **must** have Front Matter — the triple-dashed YAML block at the top.

```yaml
---
layout: post           # which template from _layouts/ to use
title: "My Post Title"
date: 2024-03-22 10:00:00 +0300
permalink: /custom-url/   # optional: override default URL
published: true           # optional: false to hide without deleting
categories: [tech, web]
tags: [jekyll, static-site]
author: "Name"            # any custom variable — accessible as page.author
---

Post content starts here...
```

**Rules:**
- Even an empty `---\n---` block triggers Jekyll processing
- `layout` refers to a file in `_layouts/` without extension
- Posts: `date` in Front Matter overrides the date in the filename
- Custom variables become accessible as `{{ page.variable_name }}`

---

## 5. Liquid Templating

### Objects — output data with `{{ }}`
```liquid
{{ page.title }}           <!-- current page title -->
{{ site.title }}           <!-- from _config.yml -->
{{ site.email }}           <!-- from _config.yml -->
{{ content }}              <!-- injects page content into layout -->
{{ page.author }}          <!-- custom Front Matter variable -->
{{ site.data.navigation }} <!-- from _data/navigation.yml -->
```

### Tags — logic with `{% %}`
```liquid
<!-- Conditionals -->
{% if page.title %}
  <h1>{{ page.title }}</h1>
{% elsif page.name %}
  <h1>{{ page.name }}</h1>
{% else %}
  <h1>Untitled</h1>
{% endif %}

<!-- Loop through posts -->
{% for post in site.posts %}
  <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
  <time>{{ post.date | date: "%B %d, %Y" }}</time>
{% endfor %}

<!-- Loop through data file -->
{% for item in site.data.navigation %}
  <a href="{{ item.url }}">{{ item.name }}</a>
{% endfor %}

<!-- Variable assignment -->
{% assign recent_posts = site.posts | limit: 5 %}
{% capture full_title %}{{ site.title }} — {{ page.title }}{% endcapture %}
```

### Filters — transform values with `|`
```liquid
{{ "/assets/css/main.css" | relative_url }}  <!-- prepends baseurl — ALWAYS use for internal links -->
{{ post.url | absolute_url }}                <!-- full URL with domain -->
{{ post.date | date: "%Y-%m-%d" }}          <!-- format date -->
{{ page.content | markdownify }}             <!-- convert Markdown to HTML -->
{{ site.posts | where: "category", "tech" }} <!-- filter array -->
{{ "hello world" | capitalize }}             <!-- Hello world -->
{{ site.posts | size }}                      <!-- count items -->
{{ data | jsonify }}                         <!-- convert to JSON for JS -->
```

> **Rule:** Always use `| relative_url` filter for internal links and asset paths.
> This ensures `baseurl` is prepended correctly for project pages.

### Includes
```liquid
<!-- Basic include -->
{% include header.html %}

<!-- Include with parameters -->
{% include youtube.html id="dQw4w9WgXcQ" %}
<!-- In youtube.html: <iframe src="...{{ include.id }}..."> -->

<!-- Cached include (performance) — for static partials -->
{% include_cached footer.html %}
```

### Layout inheritance
```html
<!-- _layouts/default.html -->
<!DOCTYPE html>
<html>
  <head>
    <title>{{ page.title }} | {{ site.title }}</title>
    {% seo %}
  </head>
  <body>
    {% include header.html %}
    {{ content }}
    {% include footer.html %}
  </body>
</html>
```

```yaml
# _layouts/post.html Front Matter — nests inside default
---
layout: default
---
<article>
  <h1>{{ page.title }}</h1>
  <time>{{ page.date | date: "%B %d, %Y" }}</time>
  {{ content }}
</article>
```

---

## 6. Approved Plugins for GitHub Pages

Only these plugins work on GitHub Pages native build. For others — use GitHub Actions.

| Plugin | Purpose | Usage |
|--------|---------|-------|
| `jekyll-seo-tag` | SEO meta tags, Open Graph, Twitter Cards | `{% seo %}` in `<head>` |
| `jekyll-sitemap` | Auto-generate sitemap.xml | No template tag needed |
| `jekyll-feed` | Atom feed for posts | `{% feed_meta %}` in `<head>` |
| `jekyll-paginate` | Basic post pagination | `paginator` object |
| `jekyll-include-cache` | Cache static includes for faster builds | `{% include_cached %}` |
| `jemoji` | GitHub emoji support | `:emoji_name:` in content |

### jekyll-seo-tag setup (required in layout)
```html
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  {% seo %}   <!-- place before </head> -->
</head>
```

```yaml
# _config.yml additions for SEO
title: "Site Title"
description: "Site description"
author:
  name: "Your Name"
  email: "you@example.com"
twitter:
  username: yourhandle
social:
  name: "Your Name"
  links:
    - https://github.com/yourhandle
```

---

## 7. GitHub Actions Deployment Workflow

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy Jekyll to GitHub Pages

on:
  push:
    branches: ["main"]
  workflow_dispatch:  # allow manual trigger from Actions tab

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false  # don't cancel in-progress deploys

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Pages
        uses: actions/configure-pages@v4

      - name: Build with Jekyll
        uses: actions/jekyll-build-pages@v1
        with:
          source: ./
          destination: ./_site

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: ./_site

  deploy:
    runs-on: ubuntu-latest
    needs: build
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

### GitHub Repository Setup (one-time)
1. Go to **Settings → Pages**
2. Set **Source** to `GitHub Actions` (not branch)
3. Push to `main` — the workflow triggers automatically

---

## 8. Local Development Workflow

### Prerequisites
- Ruby 2.7.0+ (use `rbenv` or `rvm` for version management)
- RubyGems, GCC, Make

### Setup
```bash
# Install Jekyll and Bundler
gem install jekyll bundler

# Create new site
jekyll new my-site
cd my-site

# Install dependencies from Gemfile
bundle install
```

### Development server
```bash
# Start server (always use bundle exec)
bundle exec jekyll serve

# With live reload — auto-refreshes browser on file save
bundle exec jekyll serve --livereload

# Show drafts
bundle exec jekyll serve --drafts

# Access at: http://localhost:4000
```

### Build for production
```bash
JEKYLL_ENV=production bundle exec jekyll build
```

### Environment-conditional content (e.g. analytics)
```liquid
{% if jekyll.environment == "production" %}
  <!-- Google Analytics script here -->
{% endif %}
```

### Common errors and fixes

| Error | Fix |
|-------|-----|
| `Could not locate Gemfile` | Run commands from site root directory |
| `jekyll serve` fails on Ruby 3.0+ | Run `bundle add webrick` |
| Post not showing | Check filename: must be `YYYY-MM-DD-title.md` |
| CSS/assets not loading | Check `url` and `baseurl` in `_config.yml` |
| Red ✗ on GitHub build | Syntax error in `_config.yml` or Front Matter — check Actions logs |
| Windows UTF-8 error | Run `chcp 65001` before Jekyll commands |

---

## 9. Key Rules Summary

1. **Always use `bundle exec`** before any Jekyll command locally
2. **Always commit `Gemfile.lock`** — prevents CI/local version drift
3. **Always use `| relative_url`** filter for internal links and assets
4. **`_site/` goes in `.gitignore`** — never commit generated output
5. **Posts require date in filename**: `YYYY-MM-DD-title.md`
6. **`baseurl`**: empty string for personal sites, `/repo-name` for project sites
7. **Front Matter is required** on every file Jekyll should process
8. **GitHub Pages whitelist**: only approved plugins work without GitHub Actions
9. **`Gemfile.lock` in repo** = same gems in GitHub Actions as locally
10. **GitHub repository setting**: Pages source must be set to `GitHub Actions`
