# Nayuta User Guide

Nayuta is a responsive, reading-first Astro theme for personal homepages, blogs, and notes. Write in Markdown or MDX, preview locally, and publish a static website.

![Nayuta desktop homepage](https://raw.githubusercontent.com/yuanzui-cf/nayuta/main/docs/assets/01-home-desktop-1920x1080.png)

## Start here

Follow the illustrated walkthrough from **Use this template** to your own repository, local editing in Zed, Chrome previews, and a production build. Learn the recommended folder-based post format, then publish with GitHub Pages, Vercel, or Cloudflare Pages. The screenshots use a private repository named `test-nayuta` for demonstration; choose Public or Private for your own project. All commands use Bun; a separate Node.js installation is not required.

1. [Quick Start](Quick-Start) — install the project and preview your site.
2. [Configuration](Configuration) — set your name, avatar, navigation, and colors.
3. [Writing Posts](Writing-Posts) — organize each article and its images in a folder, with tags and drafts.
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
- Post and tag archives, pagination, RSS, and a sitemap.
- Custom pages, a friend-links template, and configurable sidebar components.

<details>
<summary>Mobile homepage preview</summary>

<img src="https://raw.githubusercontent.com/yuanzui-cf/nayuta/main/docs/assets/05-home-mobile-440x956.png" alt="Nayuta mobile homepage" width="280" />

</details>

Screenshots show the bundled demo content. Replace the sample profile, posts, friends, and social links when creating your own site.

## More resources

- [Repository and README](https://github.com/yuanzui-cf/nayuta)
- [Development guide](https://github.com/yuanzui-cf/nayuta/blob/main/docs/develop/index.md)
- [Contributing](https://github.com/yuanzui-cf/nayuta/blob/main/CONTRIBUTING.md)
- [Report an issue](https://github.com/yuanzui-cf/nayuta/issues)

This guide covers version `0.1.0`, checked against `main` on September 21, 2026.
