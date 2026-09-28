# Nayuta User Guide

Nayuta is a responsive, reading-first Astro theme for personal homepages, blogs, and notes. Write in Markdown or MDX, preview locally, and publish a static website.

![Nayuta desktop homepage](https://raw.githubusercontent.com/yuanzui-cf/nayuta/v0.2.0/docs/assets/01-home-desktop-1920x1080.png)

## Start here

Follow the illustrated walkthrough from **Use this template** to your own repository, local editing in Zed, Chrome previews, and a production build. Learn the recommended folder-based post format, then publish with GitHub Pages, Vercel, or Cloudflare Pages. The screenshots use a private repository named `test-nayuta` for demonstration; choose Public or Private for your own project. All commands use Bun; a separate Node.js installation is not required.

1. [Quick Start](Quick-Start) — install the project and preview your site.
2. [Configuration](Configuration) — set your name, avatar, navigation, colors, and default post license.
3. [Writing Posts](Writing-Posts) — organize articles and images, configure copyright cards, and use the image viewer.
4. [Pages and Sidebars](Pages-and-Sidebars) — customize your homepage, pages, friends, and widgets.
5. [Deployment](Deployment) — publish with GitHub Pages, Vercel, Cloudflare Pages, or another static host.
6. [FAQ](FAQ) — troubleshoot common problems and update the theme.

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
- Custom pages, a friend-links template, and configurable sidebar components.

<details>
<summary>Mobile homepage preview</summary>

<img src="https://raw.githubusercontent.com/yuanzui-cf/nayuta/v0.2.0/docs/assets/05-home-mobile-440x956.png" alt="Nayuta mobile homepage" width="280" />

</details>

Screenshots show demo content. Replace the sample profile, posts, friends, and social links when creating your own site. The repository-creation and editor screenshots illustrate the original setup workflow; the article, copyright-card, and lightbox previews have been refreshed for 0.2.0. Use the current code examples when copying settings.

## New in 0.2.0

- **Copyright cards:** show the article title, site author, permalink, and license after a post. Configure [site defaults](Configuration#post-copyright-defaults) or [individual posts](Writing-Posts#set-a-posts-copyright-and-license).
- **Images and lightbox:** Markdown images gain loading feedback and an image viewer automatically. Use the shared `Image` component for captions, fixed crops, and per-image options in MDX or Astro. Follow [the image tutorial](Writing-Posts#image-loading-and-the-lightbox) and open `/demo/images` locally for working examples.
- **Font fallback:** interface text now includes a sans-serif fallback when the preferred fonts are unavailable. No configuration change is needed.

Already have a site? Follow [Upgrading from 0.1.0 to 0.2.0](FAQ#upgrading-from-010-to-020) before publishing. See the [release notes](https://github.com/yuanzui-cf/nayuta/releases/tag/v0.2.0) for the complete release.

## More resources

- [Repository and README](https://github.com/yuanzui-cf/nayuta)
- [Development guide for 0.2.0](https://github.com/yuanzui-cf/nayuta/blob/v0.2.0/docs/develop/index.md)
- [Contributing](https://github.com/yuanzui-cf/nayuta/blob/main/CONTRIBUTING.md)
- [Report an issue](https://github.com/yuanzui-cf/nayuta/issues)

This guide covers **Nayuta 0.2.0**, checked against the [`v0.2.0` tag](https://github.com/yuanzui-cf/nayuta/tree/v0.2.0) on September 29, 2026. The template button uses the current default branch, which may contain changes newer than this guide.
