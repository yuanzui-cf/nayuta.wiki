[← Search](Search) · [Home](Home) · [FAQ →](FAQ)

Nayuta builds a static website. Publish the contents of `dist/`; the development server does not need to run on your host. GitHub Pages, Vercel, and Cloudflare Pages can all host this output. No server-rendering adapter is needed for these static deployments.

| Host                                             | A good fit when…                                                                    | How updates are published                                                   |
| ------------------------------------------------ | ----------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| [GitHub Pages](#3-github-pages-at-a-domain-root) | You want to keep the site and deployment workflow on GitHub.                        | A GitHub Actions workflow builds and uploads `dist/`.                       |
| [Vercel](#4-vercel)                              | You prefer importing a Git repository and configuring the build in a dashboard.     | Vercel builds production pushes and can create branch previews.             |
| [Cloudflare Pages](#5-cloudflare-pages)          | You want a static site on Cloudflare, with Git integration and preview deployments. | Pages builds the selected production branch and can preview other branches. |

Pick one host; you do not need to set up all three.

## 1. Check the production build

Before publishing, set `site_url` in `src/config.ts` to the real website address, including `https://`. Run these commands from the project root:

```sh
bun run check
bun run build
bun run preview
```

Open the preview address printed in your terminal. Check the homepage, article, About page, friend links, and images. Inspect the article's copyright card and open a body image in the lightbox. Check its caption, previous/next controls, zoom, **Original**, and closing with `Escape`. Submit a search for a word from a published article, open a result, and check pagination if there are enough matches. After changing files, build again before using preview: it serves the last generated `dist/`.

![The walkthrough article in the Nayuta 0.2.0 production preview](https://raw.githubusercontent.com/wiki/yuanzui-cf/nayuta/images/23-article-preview-v020.png)

Production builds omit drafts, including from search. Posts marked `exclude_in_search: true` remain published but do not appear in the index. Check `/rss.xml` and `/sitemap-index.xml` to confirm that generated links use your final domain.

`bun run build` automatically generates the Pagefind index in `dist/pagefind/`; no separate indexing command is needed. Publish the entire `dist/`, including `pagefind/` and `_astro/`, so search results and their scripts can load. Install all build dependencies with `bun install --frozen-lockfile`; do not omit development dependencies with `--production`, because Pagefind is declared there. Search runs in the reader's browser against these static files and needs no hosted search service.

Copyright-card permalinks also use `site_url`, including in local and branch previews. Keep it set to the stable production domain. An enabled card without a license fails the build; configure a [site default or post override](Configuration#post-copyright-defaults) before deploying.

The lightbox is included in the static output and needs no separate service. Keep all generated `_astro/` files when uploading `dist/`, including the viewer's JavaScript loaded when an image is first opened. A successful build cannot guarantee a remote image remains available to readers: check remote images and custom `originalSrc` URLs in the deployed site as well.

## 2. Save your work to your own repository

Inspect the changed files before committing. For the examples in this guide:

```sh
git status --short
git add src/config.ts src/content/
git commit -m "feat(content): Personalize the tutorial site"
git push origin main
```

Add any new public images as well. Keep `bun.lock` committed when dependencies change. Do not commit `node_modules/`, `dist/`, or local secrets.

![The demonstration project saved on GitHub](https://raw.githubusercontent.com/wiki/yuanzui-cf/nayuta/images/16-walkthrough-saved.png)

Choose Public or Private for your source repository according to your needs and hosting plan. Repository visibility and website access are separate: a private source repository can produce a public website. The screenshots use a private repository for demonstration and show local previews; the deployment instructions below explain how to publish your own site.

## 3. GitHub Pages at a domain root

For the most straightforward GitHub Pages setup, use a repository named **YOUR_USERNAME.github.io**, published at `https://YOUR_USERNAME.github.io/`, or configure a custom domain.

> The theme currently uses root-relative navigation and asset links such as `/posts`, `/search`, `/pagefind/`, and `/assets/...`. A project URL like `https://YOUR_USERNAME.github.io/test-nayuta/` needs additional adaptation. Changing only `site_url`, or assuming Astro's `base` setting rewrites every theme link, is not enough.

GitHub Pages availability for private repositories depends on your account plan. See [GitHub Pages availability](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages). Public repositories are supported on GitHub Free; publishing from a private repository requires a supported paid plan. Choose the repository visibility and host that suit your project.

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

## 4. Vercel

Vercel can deploy Nayuta directly from your GitHub repository. A public or private personal repository works when your Vercel account has access; check your plan's repository and team restrictions if you use an organization.

1. In the Vercel dashboard, create a **New Project** and import your Nayuta repository from GitHub. If it is missing, allow the GitHub integration to access that repository.
2. Select **Astro** as the framework preset and leave the root directory at the repository root (the folder containing `package.json`).
3. Review the build settings:

   | Setting          | Value                           |
   | ---------------- | ------------------------------- |
   | Install command  | `bun install --frozen-lockfile` |
   | Build command    | `bun run --bun build`           |
   | Output directory | `dist`                          |

   Keep `bun.lock` committed so Vercel recognizes Bun. Check the build log for the Bun version used and keep it compatible with your local Bun 1.x installation. See [Vercel's package manager documentation](https://vercel.com/docs/package-managers) if your build environment needs a version adjustment.

4. Deploy and wait for the build to finish. Vercel gives the project a `vercel.app` address. Open it and check an article directly, including its images.
5. Set `site_url` in `src/config.ts` to the project's stable production address, such as `https://YOUR_PROJECT.vercel.app`, or your custom domain. Commit and push this change to rebuild canonical URLs, RSS, and the sitemap with the final address.

Pushes to the configured production branch (usually `main`) update the live site. Other branches and pull requests can receive separate preview URLs. Keep `site_url` pointed at the stable production domain rather than a temporary preview URL.

To use your own domain, add it in the project's **Domains** settings and follow the displayed DNS instructions. Update `site_url` to that domain and redeploy.

See [Astro on Vercel](https://vercel.com/docs/frameworks/frontend/astro) for the host's current setup guide. Nayuta's static output does not need the optional Vercel adapter.

## 5. Cloudflare Pages

Cloudflare **Pages** can build Nayuta from GitHub and serve its static output at a `pages.dev` address or your own domain.

1. Open **Workers & Pages** in the Cloudflare dashboard and choose the option to create a **Pages** project connected to Git. Select your GitHub account and Nayuta repository. A private repository works when the integration has permission to read it.
2. Choose the production branch, usually `main`, and select the **Astro** framework preset. Keep the root directory at the repository root.
3. Use these build settings. The combined command explicitly installs from the committed lockfile before building:

   | Setting                | Value                                                               |
   | ---------------------- | ------------------------------------------------------------------- |
   | Build command          | `bun install --frozen-lockfile && bun run --bun build`              |
   | Build output directory | `dist`                                                              |
   | Environment variable   | `BUN_VERSION` = `1.4.2` (example; match your local Bun 1.x version) |
   | Environment variable   | `SKIP_DEPENDENCY_INSTALL` = `1`                                     |

   `SKIP_DEPENDENCY_INSTALL` disables Cloudflare's automatic install step because the build command already handles it. Set the same variables for preview deployments if you enable them. When you upgrade Bun locally, update the build version as well.

4. Save and deploy. Open the successful deployment's `https://YOUR_PROJECT.pages.dev` address and check the homepage, article URLs, and images.
5. Set `site_url` in `src/config.ts` to that stable production address or your custom domain. Commit and push to rebuild with the correct RSS, sitemap, and canonical URLs.

Future pushes to the production branch rebuild the site automatically. Pages can also create preview deployments for other branches. To add your own domain, open the Pages project's **Custom domains**, add the domain, and follow Cloudflare's DNS instructions; then update `site_url` and rebuild.

Use the **Pages** flow for this tutorial. Nayuta does not require a Worker, Pages Functions, or an Astro Cloudflare adapter to serve its static pages.

See [Cloudflare's Astro guide](https://developers.cloudflare.com/pages/framework-guides/deploy-an-astro-site/) and [Pages build environment settings](https://developers.cloudflare.com/pages/configuration/build-image/) for current dashboard and runtime details.

## 6. Other hosts and manual uploads

Other static hosts, including Netlify, can serve Nayuta too. Use the repository root, a compatible Bun runtime, `bun install --frozen-lockfile` to install, `bun run --bun build` to build, and `dist` as the output directory. Follow the provider's instructions for selecting the runtime and connecting your repository.

For manual hosting, build locally and upload the **contents** of `dist/` to the web root, including the complete `pagefind/` directory. Serve directory indexes so article URLs work when opened directly; a single-page-app rewrite to the homepage is unnecessary.

For a custom domain, configure DNS and HTTPS using the host's instructions, then set `site_url` to that HTTPS address and rebuild. See [GitHub Pages custom domains](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site) when using GitHub Pages.

## Before you share the site

- Replace the example profile, avatar, social links, friend links, and site URL.
- Remove unwanted demo posts and pages, including homepage links to removed demos.
- Confirm draft states, image paths, and links.
- Choose the default post license deliberately; check individual overrides and the card's author and permalink.
- Open the image viewer and verify captions, navigation, closing, and original-image URLs.
- Search for a published article, check result links and pagination, and confirm drafts and opted-out posts are absent from results.
- Preview at desktop and phone widths.
- Check RSS and sitemap URLs.
- Confirm the most recent deployment succeeded.

Your routine is now: **write → preview → build → commit and push → check deployment**.
