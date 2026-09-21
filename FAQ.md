[← Deployment](Deployment) · [Home](Home)

## Why does cloning fail?

If you chose Private, cloning needs authentication; choosing Private is optional. Confirm you are cloning your own newly created repository, and use a configured SSH key, credential manager, or authenticated GitHub CLI. GitHub account passwords are not accepted as Git passwords. Never paste a token into screenshots or the clone URL.

## Why is `bun` not found?

Follow the [Bun installation guide](https://bun.sh/docs/installation), reopen your terminal, and check `bun --version`. Run project commands in the folder containing `package.json`.

## Why do changes not appear?

For live updates, use `bun run dev`. `bun run preview` serves the previous production build; run `bun run build` again after editing. Homepage content lives in `src/content/index.mdx`. Keep only one root homepage file when switching between Markdown, MDX, and Astro.

## Why is a post visible locally but missing after deployment?

Check for `draft: true`. Development includes drafts, while production excludes them. If the post is ready, set `draft: false`, commit the article and images, push to the deployment branch, and confirm the deployment succeeded.

`publishDate` controls display and sorting, not scheduled publishing. Future dates do not hide a post.

## Why is a page missing or a route duplicated?

We recommend `src/content/posts/2026-09-21-this-is-a-post/index.md` (or `index.mdx`) with article images in its `assets/` folder. See [Writing Posts](Writing-Posts) for the complete example. Posts must be `.md` or `.mdx` under `src/content/posts/`. Standalone pages go under `src/content/pages/` and also support `.astro`. Both need a title; posts additionally need a date string.

`assets/` directories and underscore-prefixed files or directories do not become routes. Other ordinary files directly under `src/content/` do not become pages.

For example, `pages/about.md` and `pages/about/index.mdx` both produce `/about`. Keep only one source for that URL. Existing generated system routes, including `/posts`, take precedence.

## Why are images broken?

| Image location                          | Reference                  |
| --------------------------------------- | -------------------------- |
| `public/assets/images/photo.jpg`        | `/assets/images/photo.jpg` |
| `photo.jpg` beside the post             | `./photo.jpg`              |
| `assets/photo.jpg` inside a post folder | `./assets/photo.jpg`       |

Check capitalization, extensions, and whether the file was committed. Do not include `/public` in URLs. Content assets are not automatically copied to matching public URLs; use `public/` for stable downloads.

If many links break only after deployment under `/test-nayuta/`, read the [domain-root deployment guidance](Deployment).

## Why does `site_url` fail validation?

Use a complete HTTP(S) address such as `https://example.com`, not `example.com` or a relative path. Replace the placeholder with the real domain before publishing.

## Why is the right sidebar missing?

Ordinary pages need a `_right.astro` component and must not have `withRightSidebar: false`. Sidebars are selected beside the content file, then from `src/content/`; intermediate parent directories are not searched. Local components replace root defaults.

Articles always keep their outline, even when optional right widgets are hidden. On smaller screens, sidebars move into drawers. Legacy `rightWidgets` metadata must be replaced with a `_right.astro` component.

## Why are tags or pagination different from what I expected?

Tags are nonempty, case-sensitive strings. On a case-insensitive filesystem, names that differ only by case can collide in static output; use consistent capitalization. `Astro` and `astro` are separate tags. Production drafts do not contribute tag archives. `postsPerPage` must be a positive integer. A list with one page has no pagination controls, and out-of-range page URLs are not generated.

## Are search, visit counts, and light mode included?

`SearchWidget.astro` provides an input, but no complete search index or query implementation. The optional post `views` field is manually authored metadata, not automatic analytics. The five bundled palettes are dark and are selected in site configuration.

Reading time is automatic. RSS is available at `/rss.xml`, and the sitemap entry point is `/sitemap-index.xml`.

## How do I update a site created from the template?

A template-created repository has its own history. It does not automatically receive theme updates, and an ordinary merge from the theme repository may fail because the histories are unrelated.

Commit and back up your work first. Compare newer theme changes in a separate branch or checkout, then apply the changes you need while preserving `src/config.ts`, your authored content, and public assets. Install updated dependencies and run the checks below before publishing. For contributing changes back to Nayuta, use the [fork-based contribution workflow](https://github.com/yuanzui-cf/nayuta/blob/main/CONTRIBUTING.md).

```sh
bun install
bun run format:check
bun run check
bun run test
bun run build
```

## How do I ask for help?

Open an [issue](https://github.com/yuanzui-cf/nayuta/issues) with your operating system, Bun version, project commit or version, the command you ran, and the full relevant error. Include a small reproducible example and the page URL. Remove credentials and private content from logs before sharing them.
