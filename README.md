# glivera-team.github.io

## Purpose

Jekyll blog of Glivera Team (glivera-team.com), covering business automations and AI chatbots. The repo also keeps 53 Russian and English front-end articles from 2015 to 2019 as an archive. Five short standalone EN notes were added on 2026-12-18 under `_posts/2026-12-18-*.md`; each has front matter `categories: notes`, `lang: en` and a `full_url` pointing to the full article on glivera-team.com.

## Files

| File | Purpose |
|------|---------|
| `_config.yml` | Site config: url https://glivera-team.github.io, plugins jekyll-sitemap and jekyll-seo-tag |
| `_includes/head.html` | On `/` and `/en/` prints its own short `<title>` (site.title, or site.title_en on /en/) and calls `{% seo title=false %}`; elsewhere plain `{% seo %}`. Also renders a a site-wide Organization JSON-LD pointing to glivera-team.com (no sameAs) |
| `_includes/header.html` | Site header partial |
| `_layouts/post.html` | Post layout; when `full_url` is set it renders the visible "Read the full version on glivera-team.com" and pricing link block |
| `_layouts/default.html` | Base page layout |
| `en/index.html` | English index: Notes list first, then Archive |
| `robots.txt` | Crawler rules |
| `llms.txt` | Static, hand-maintained post list for LLM crawlers; update it by hand whenever a note is added |
| `feed.xml` | Custom RSS feed, kept on purpose; jekyll-feed is deliberately not used because it would collide with it |
| `_posts/` | Archive articles plus the 2026-12-18 notes |
| `_sass/`, `css/` | Styles |

## Entry points

GitHub Pages builds and publishes on push to master. There is no GitHub Actions workflow.

## Gotchas

- Posts must not carry rel=canonical to glivera-team.com; each post is self-canonical via jekyll-seo-tag.
- Because of the `notes` category, post URLs follow the default permalink `/notes/YYYY/MM/DD/slug.html`; `llms.txt` lists these URLs, so keep them in sync.
- jekyll-seo-tag appends site.description to the home `<title>` (~230 chars); `head.html` suppresses it on `/` and `/en/` only. Other pages keep `Page | site.title`. Verified 2026-12-18 with github-pages 233.
- The Gemfile only lists jekyll-admin and is not used by GitHub Pages. A local check needs the github-pages gem; it was built on 2026-12-18 in a ruby:3.1 container with github-pages 233, without the Gemfile.
- Do not link glivera-team.com and glivera.com to each other in JSON-LD.
- `about.md` and `about_eng.md` still say front-end agency; `about.md` is handled separately.
- Any new note must pass the content gate before publishing.

## Relationships

- glivera-team-astro repo holds the full articles that the notes link to via `full_url`.
- seo-hub holds the plan memo at `output/github-io-blog/2026-12-18-memo.md`.
