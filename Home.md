# Nayuta User Guide

Nayuta is a responsive, reading-first Astro theme for personal homepages, blogs, and notes. Write in Markdown or MDX, preview locally, and publish a static website.

![Nayuta desktop homepage](https://raw.githubusercontent.com/yuanzui-cf/nayuta/v0.3.0/docs/assets/01-home-desktop-1920x1080.png)

## Start here

Follow the illustrated walkthrough from **Use this template** to your own repository, local editing in Zed, Chrome previews, and a production build. Learn the recommended folder-based post format, then publish with GitHub Pages, Vercel, or Cloudflare Pages. The screenshots use a private repository named `test-nayuta` for demonstration; choose Public or Private for your own project. All commands use Bun; a separate Node.js installation is not required.

1. [Quick Start](Quick-Start) — install the project and preview your site.
2. [Configuration](Configuration) — set your name, avatar, navigation, colors, and default post license.
3. [Writing Posts](Writing-Posts) — organize articles and images, configure copyright cards, and use the image viewer.
4. [Pages and Sidebars](Pages-and-Sidebars) — customize your homepage, pages, friends, and widgets.
5. [Search](Search) — find articles, choose which posts are indexed, and customize the search entry point.
6. [Deployment](Deployment) — publish with GitHub Pages, Vercel, Cloudflare Pages, or another static host.
7. [FAQ](FAQ) — troubleshoot common problems.

## Everyday workflow

1. Run `bun run dev` and open the local address shown in your terminal.
2. Create or edit content in `src/content/`, then preview your changes.
3. When an article is ready, remove `draft: true` or set `draft: false`.
4. Run `bun run check`, `bun run build`, and `bun run preview`.
5. Commit and push to your own repository. Your configured deployment workflow publishes the update.

## What is included

- Responsive desktop sidebars and mobile drawers.
- Five dark color palettes.
- Markdown and MDX posts, automatic reading time, article outlines, and draft previews.
- Post copyright cards with site defaults and per-post Creative Commons 4.0 licenses.
- Lazy-loaded images, theme-colored loading placeholders, and a keyboard/touch image viewer with zoom and original-image access.
- Post and tag archives, pagination, RSS, and a sitemap.
- Pagefind full-text article search with highlighted excerpts and paginated results, in local development and on the published site.
- Custom pages, a friend-links template, and configurable sidebar components.

<details>
<summary>Mobile homepage preview</summary>

<img src="https://raw.githubusercontent.com/yuanzui-cf/nayuta/v0.3.0/docs/assets/05-home-mobile-440x956.png" alt="Nayuta mobile homepage" width="280" />

</details>

Screenshots show demo content. Replace the sample profile, posts, friends, and social links when creating your own site. Some screenshots were captured in earlier releases and may not show the search field. Use the current code examples when copying settings.

## New in 0.3.0

- **Article search:** enter keywords in the sidebar and press Enter to open `/search?q=your+keywords`. Results show dates, reading times, and highlighted excerpts from article bodies.
- **Search pagination:** `postsPerPage` also controls search results. Result-page links support refresh and browser back/forward navigation.
- **Per-post search visibility:** set `exclude_in_search: true` to leave a published post out of the index while keeping its page and archive links.
- **Automatic indexing:** `bun run dev` provides a development index, and `bun run build` generates the production index in `dist/pagefind/`. No separate indexing command is needed.

Follow [Search](Search) for examples and see the [0.3.0 release notes](https://github.com/yuanzui-cf/nayuta/releases/tag/v0.3.0) for the published release.

## More resources

- [Repository and README](https://github.com/yuanzui-cf/nayuta)
- [Development guide for 0.3.0](https://github.com/yuanzui-cf/nayuta/blob/v0.3.0/docs/develop/index.md)
- [Contributing](https://github.com/yuanzui-cf/nayuta/blob/v0.3.0/CONTRIBUTING.md)
- [Report an issue](https://github.com/yuanzui-cf/nayuta/issues)

This guide covers **Nayuta 0.3.0**, checked against the [`v0.3.0` tag](https://github.com/yuanzui-cf/nayuta/tree/v0.3.0) on October 4, 2026. The template button uses the current default branch, which may contain changes newer than this guide.
