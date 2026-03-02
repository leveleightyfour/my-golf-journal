# CLAUDE.md

This file provides guidance for AI assistants working in this repository.

## Project Overview

**My Golf Journal** is a Jekyll-based static site hosted on GitHub Pages. It serves as a landing page for an iOS/Android golf journaling app. The site is config-driven — most changes are made in `_config.yml` rather than in HTML/SCSS.

## Tech Stack

- **Static Site Generator**: Jekyll (Ruby)
- **Templating**: Liquid
- **Styling**: SCSS/SASS
- **Markdown Processor**: Kramdown
- **Hosting**: GitHub Pages

## Common Commands

```bash
# Install dependencies
bundle install

# Start local development server (watches for changes)
bundle exec jekyll serve

# Build for production
bundle exec jekyll build
```

The built site outputs to `_site/` (gitignored).

## Project Structure

```
_config.yml          # Primary config — app info, colors, features, social links
_includes/           # Reusable HTML components (header, footer, features, etc.)
_layouts/            # Page templates (default.html, page.html)
_pages/              # Markdown content pages (changelog, privacy policy, terms)
_sass/               # SCSS partials
assets/              # Images, SVGs, screenshots, videos
main.scss            # Main stylesheet entry point (includes Jekyll front matter)
index.html           # Home page
Gemfile              # Ruby gem dependencies
```

## Key Conventions

- **Primary configuration** lives in `_config.yml`. App name, icon, description, colors, features, and social links are all set there.
- **Content pages** (e.g. changelog, privacy policy) live in `_pages/` as Markdown files with YAML front matter:
  ```yaml
  ---
  layout: page
  title: Page Title
  include_in_header: true  # Set to true to appear in the navigation
  ---
  ```
- **Liquid variables** from `_config.yml` are accessed via `{{ site.variable_name }}`.
- **Relative URLs** should use the `relative_url` filter: `{{ path | relative_url }}`.

## What to Edit

| Goal | File(s) to Edit |
|---|---|
| App info (name, icon, description, price) | `_config.yml` |
| Site colors and theme | `_config.yml`, `main.scss` |
| Feature list | `_config.yml` (`features:` array) |
| Navigation pages | `_pages/*.md` (set `include_in_header: true`) |
| Page layout/structure | `_includes/*.html`, `_layouts/*.html` |
| App screenshots | `assets/screenshot/` |
| App preview videos | `assets/videos/` |

## Notes

- There is no Node.js/npm toolchain — only Ruby/Bundler.
- There is no test framework.
- The site is derived from the "App Landing Page" Jekyll theme by Emil Baehr (MIT licensed).
