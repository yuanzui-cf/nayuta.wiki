# Deployment

[← Pages and Sidebars](Pages-and-Sidebars) · [Home](Home) · [FAQ →](FAQ)

Nayuta builds a static website. Publish the contents of `dist/`; the development server does not need to run on your host.

## 1. Check the production build

Before publishing, set `site_url` in `src/config.ts` to the real website address, including `https://`. Run these commands from the project root:

```sh
bun run check
bun run build
bun run preview
```

Open the preview address printed in your terminal. Check the homepage, article, About page, friend links, and images. After changing files, build again before using preview: it serves the last generated `dist/`.

![The walkthrough article in the production preview](https://raw.githubusercontent.com/wiki/yuanzui-cf/nayuta/images/15-production-preview.png)

Production builds omit drafts. Check `/rss.xml` and `/sitemap-index.xml` to confirm that generated links use your final domain.

## 2. Save your work to your own repository

Inspect the changed files before committing. For the examples in this guide:

```sh
git status --short
git add src/config.ts src/content/
git commit -m "feat(content): Personalize the tutorial site"
git push origin main
```

Add any new public images as well. Keep `bun.lock` committed when dependencies change. Do not commit `node_modules/`, `dist/`, or local secrets.

![The completed walkthrough saved in the private repository](https://raw.githubusercontent.com/wiki/yuanzui-cf/nayuta/images/16-walkthrough-saved.png)

The walkthrough repository remains private and is used for local testing. A private source repository and a private deployed website are different settings. The deployment options below describe publishing your own site; the local screenshots do not indicate that the example site was deployed publicly.

## 3. GitHub Pages at a domain root

For the most straightforward GitHub Pages setup, use a repository named **YOUR_USERNAME.github.io**, published at `https://YOUR_USERNAME.github.io/`, or configure a custom domain.

> The theme currently uses root-relative navigation and asset links such as `/posts` and `/assets/...`. A project URL like `https://YOUR_USERNAME.github.io/test-nayuta/` needs additional adaptation. Changing only `site_url`, or assuming Astro's `base` setting rewrites every theme link, is not enough.

GitHub Pages availability for private repositories depends on your account plan. See [GitHub Pages availability](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages). You do not need to change a private repository's visibility just to follow the local tutorial; choose a supported host when you are ready to publish.

### Prepare the repository

Create or rename your own site repository to `YOUR_USERNAME.github.io`. If you rename the repository, update its local remote:

```sh
git remote set-url origin git@github.com:YOUR_USERNAME/YOUR_USERNAME.github.io.git
```

Set `site_url` to `https://YOUR_USERNAME.github.io`. In the repository's **Settings → Pages → Build and deployment**, choose **GitHub Actions** as the source.

### Add a deployment workflow

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy site to GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - name: Install Bun
        uses: oven-sh/setup-bun@v2
        with:
          bun-version: latest
      - name: Configure Pages
        uses: actions/configure-pages@v5
      - name: Install dependencies
        run: bun install --frozen-lockfile
      - name: Check site
        run: bun run --bun check
      - name: Build site
        run: bun run --bun build
      - name: Upload site
        uses: actions/upload-pages-artifact@v3
        with:
          path: dist

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Deploy
        id: deployment
        uses: actions/deploy-pages@v4
```

The theme does not ship this workflow; add it to your site repository. Change `main` if you publish from another branch. Commit the workflow and configuration, then push. Open **Actions** and wait for both jobs to succeed. Open the website URL shown in the deployment result.

Subsequent pushes to the configured branch publish your changes automatically.

## 4. Another static host

For a host that builds from a Git repository, use:

| Setting           | Value                           |
| ----------------- | ------------------------------- |
| Project directory | Repository root                 |
| Install command   | `bun install --frozen-lockfile` |
| Build command     | `bun run --bun build`           |
| Output directory  | `dist`                          |
| Runtime           | A compatible Bun 1.x version    |

Follow the host's instructions to make Bun available. Update `site_url` once you know the final domain and rebuild.

For manual hosting, upload the contents of `dist/` to the web root. Serve directory indexes so article URLs work when opened directly; a single-page-app rewrite to the homepage is unnecessary.

For a custom domain, configure DNS and HTTPS using the host's instructions, then set `site_url` to that HTTPS address. See [GitHub Pages custom domains](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site) when using Pages.

## Before you share the site

- Replace the example profile, avatar, social links, friend links, and site URL.
- Remove unwanted demo posts and pages, including homepage links to removed demos.
- Confirm draft states, image paths, and links.
- Preview at desktop and phone widths.
- Check RSS and sitemap URLs.
- Confirm the most recent deployment succeeded.

Your routine is now: **write → preview → build → commit and push → check deployment**.
