# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A personal blog built with **Hexo 8.1.1** (site title "JiaWei's Blog", language `zh-CN`, timezone `Asia/Shanghai`). Content is Markdown under `source/_posts/`; the active theme is **yilia** (`themes/landscape` exists but is unused — `theme: yilia` in root `_config.yml`). Custom domain `werls.top` is set via `source/CNAME`.

## Common Commands

`hexo-cli` is **not** installed globally in this environment — always invoke Hexo through `npx`:

```bash
npx hexo server            # local dev server at http://localhost:4000
npx hexo generate          # build static site into ./public
npx hexo clean             # clear db.json, public/, and theme build cache
npx hexo new "Post Title"  # create a post (uses scaffolds/post.md)
npx hexo new page "About"  # create a standalone page under source/
npx hexo new draft "Idea"  # create a draft (not rendered unless render_drafts: true)
```

Dependencies must be installed first (`npm install`) — `node_modules/` is gitignored and is not present on a fresh clone. Node v25.6.0 is the local runtime; CI uses `node:26.4.0` (GitLab) and `lts/*` (GitHub).

## Architecture

### Two parallel CI/CD pipelines (both trigger on `main`)

- **`.github/workflows/pages.yaml`** — builds with `npx hexo generate` and deploys `./public` to the **`pages` branch** via `peaceiris/actions-gh-pages@v4` (GitHub Pages).
- **`.gitlab-ci.yml`** — builds with `hexo generate` and serves `./public` via GitLab Pages artifacts.

Editing one pipeline does not affect the other; both must stay consistent if deployment behavior changes.

### Configuration is split across two `_config.yml` files

- **Root `_config.yml`** — site-wide: URL/permalink, writing defaults (`post_asset_folder: true` means each post gets a same-named asset folder), pagination, theme selection, and plugin config for **live2d** (the Shizuku 看板娘 widget), **plantuml** (renders via the public `plantuml.com` server to SVG), and **jsonContent** (feeds search).
- **`themes/yilia/_config.yml`** — theme-specific: nav menu, subnav social links, MathJax (`mathjax: true`), TOC (`toc: 2` = always show), reward, comments (all providers currently disabled), avatar/favicon, and Google Analytics (`G-0MBWL9BR6G`). When a setting exists in both files, the theme config wins for theme-rendered output.

### The yilia theme has its own webpack build (do not edit `source/` directly)

`themes/yilia/` contains a self-contained **webpack 1.x** build chain:

- Author SCSS/JS in `themes/yilia/source-src/` (`css/` and `js/`).
- Run `npm install` then `npm run dev` **inside `themes/yilia/`** to rebuild. Webpack emits hashed assets (`main.<hash>.css/js`, `mobile.<hash>.js`, `slider.<hash>.js`) into `themes/yilia/source/` and regenerates `layout/_partial/script.ejs` and `css.ejs`.
- The compiled `themes/yilia/source/` files are what Hexo serves — hand-editing them is overwritten on the next theme build. `layout/` (EJS templates) is edited directly and is not webpack-managed.

This build uses ancient tooling (webpack 1, node-sass 3, babel 6). Modifying theme source is rarely needed for content work; prefer theme config changes or post-level front matter.

### Content layout

- `source/_posts/*.md` — posts. Permalink is `:year/:month/:day/:title/`.
- `source/about/`, `source/record/` — standalone pages linked from the yilia nav menu.
- `source/images/` — shared images (avatar, favicon, post images).
- `source/404.md` — custom 404 (`layout: "404"` → `themes/yilia/layout/404.ejs`).
- `scaffolds/` — `post.md` / `page.md` / `draft.md` front-matter templates used by `hexo new`.

### Key Hexo plugins (from `package.json`)

`hexo-generator-{archive,category,index,tag}`, `hexo-generator-json-content` (search index), `hexo-tag-chart` (Chart.js in posts via `{% chart %}`), `hexo-filter-plantuml` (PlantUML diagrams), `hexo-helper-live2d` + `live2d-widget-model-shizuku` (看板娘), and the standard renderers (`ejs`, `marked`, `stylus`).

### `package.json` `overrides` field

The root `package.json` pins transitive dependencies (`braces`, `tar`, `minimist`, `ws`, etc.) via the `overrides` field to patch known CVEs in the dependency tree. Dependabot bumps these and the direct deps; preserve the `overrides` block when editing dependencies.

## Things to know

- **`db.json` is committed** (Hexo's build cache) and is cached by both CI pipelines. It is normally a throwaway, but here it is tracked — do not delete it as part of a normal change; `npx hexo clean` regenerates it locally.
- **`pnpm-lock.yaml` is gitignored** — this repo is npm-only; do not introduce a pnpm lockfile.
- Posts default to `render_drafts: false`, so drafts under `source/_drafts/` are invisible until moved to `_posts/`.
- When adding a post with images, create a matching asset folder (same name as the post) because `post_asset_folder: true`.
