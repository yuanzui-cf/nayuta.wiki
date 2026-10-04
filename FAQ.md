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

A red crossed-circle symbol means the browser could not load or decode the image. Open its URL directly and check the response. The placeholder retains space so the surrounding content stays usable. The bundled `/demo/images` page includes an intentionally invalid image to demonstrate this state.

Remote dimensions are detected on a best-effort basis during the build. A timeout or unavailable remote image does not fail the build, but it can still fail for readers. If dimensions are unknown, the image starts in a 16:9 placeholder and adopts its natural proportions once loaded. Supply accurate `width` and `height` through the [Image component](Writing-Posts#use-the-image-component-in-mdx-or-astro) when the initial reserved space must be exact. Missing imported local assets can still fail the build.

If many links break only after deployment under `/test-nayuta/`, read the [domain-root deployment guidance](Deployment).

## Why does an image not open the lightbox?

The viewer requires browser JavaScript. Try the bundled `/demo/images` page first, then check the image:

- Images wrapped in a link keep their existing destination and are excluded from the viewer.
- Post-list covers navigate to the article; the article's detail cover can open in the viewer.
- `lightbox={false}` on the shared `Image` component or `data-lightbox="off"` on handwritten markup disables the viewer for that image.
- `data-image-native` opts handwritten images out of both loading and lightbox enhancements.
- Automatic enhancement of handwritten images applies inside the reading region. Use the shared `Image` component explicitly in custom Astro components.

If the viewer works locally but not after deployment, rebuild and publish the complete `dist/`, including `_astro/` assets. Check that browser or content-blocking rules are not preventing those scripts from loading. If **Original** opens a broken URL, check your `originalSrc` file or the source image URL.

## Why is the copyright card missing or showing the wrong license?

The card appears only on article detail pages, after the body and before tags. It is not a sidebar widget, standalone-page feature, or site-footer setting.

Each post's `copyright.enabled` overrides the site's `copyright.enabled`; if both are absent, the card is hidden. The license follows the same per-field inheritance rule. A post can therefore show a card even when the site's default is `enabled: false`. A license alone does not enable the card.

The 0.3.0 template enables cards with `CC BY-NC-SA 4.0`. Check the settings in your own `src/config.ts` and the post frontmatter. See [Configuration](Configuration#post-copyright-defaults) and [the frontmatter examples](Writing-Posts#set-a-posts-copyright-and-license).

## Why does the build say a post enables the copyright card without a license?

The effective `enabled` value is `true`, but neither the site nor that post supplies a license. Set `copyright.license` to one of the [six supported CC 4.0 values](Configuration#post-copyright-defaults), or disable the card for that post. Use the exact spelling, including `4.0`; arbitrary license text, custom license URLs, and `MIT` are not supported card values.

The card always takes its author from `author` in `src/config.ts`. Its permalink combines the article path with `site_url`, so a local preview can correctly show the production domain. Change the site configuration if either value is wrong.

## Why does `site_url` fail validation?

Use a complete HTTP(S) address such as `https://example.com`, not `example.com` or a relative path. Replace the placeholder with the real domain before publishing.

## Why is the right sidebar missing?

Ordinary pages need a `_right.astro` component and must not have `withRightSidebar: false`. Sidebars are selected beside the content file, then from `src/content/`; intermediate parent directories are not searched. Local components replace root defaults.

Articles always keep their outline, even when optional right widgets are hidden. On smaller screens, sidebars move into drawers.

## Why are tags or pagination different from what I expected?

Tags are nonempty, case-sensitive strings. On a case-insensitive filesystem, names that differ only by case can collide in static output; use consistent capitalization. `Astro` and `astro` are separate tags. Production drafts do not contribute tag archives. `postsPerPage` must be a positive integer and controls post archives, tag archives, and search results. A list with one page has no pagination controls. Out-of-range archive URLs are not generated; invalid or out-of-range search pages open `/404.html`.

## Are search, visit counts, and light mode included?

Yes, Nayuta 0.3.0 includes Pagefind full-text article search. Enter keywords in the sidebar and press Enter to open the paginated `/search` results. See [Search](Search) for the full guide.

The optional post `views` field is manually authored metadata, not automatic analytics. The five bundled palettes are dark and are selected in site configuration.

Reading time is automatic. RSS is available at `/rss.xml`, and the sitemap entry point is `/sitemap-index.xml`.

## Why is search empty or unavailable?

- Enter keywords and press Enter; the field submits a search rather than displaying suggestions while typing. An empty query or a query with no matches shows a link to the post archive.
- Confirm the article is under `src/content/posts/`, is not marked `exclude_in_search: true`, and is not a draft in the production build. Standalone pages and friend cards are not included.
- Search for text in the article title or body. Frontmatter descriptions, copyright-card text, and sidebar text are not the searchable body.
- During `bun run dev`, allow the initial index to finish and reload the search page after article edits. Check the terminal if indexing fails.
- During `bun run preview`, rebuild after content changes. On the host, publish the complete `dist/`, including `pagefind/` and `_astro/`, and check that `/pagefind/pagefind.js` is accessible when searchable posts exist.
- If the build cannot load Pagefind, install development dependencies with `bun install --frozen-lockfile`; Pagefind is a build dependency.
- Enable browser JavaScript and check that content-blocking rules do not block the search scripts. Without JavaScript, use the page's **Browse all posts.** link.

For a site published under a subdirectory, also check the [domain-root deployment guidance](Deployment#3-github-pages-at-a-domain-root). Search uses root-relative `/search` and `/pagefind/` URLs.

## Why is the search field missing on one page?

The default left sidebar includes `SearchWidget`, but a local `_left.astro` replaces those widgets. Import and render the widget in the local component as shown in [Pages and Sidebars](Pages-and-Sidebars#4-customize-the-sidebars). `withLeftSidebar: false` hides the entire left region, including its search field. On smaller screens, look in the left navigation drawer.

## Why does a search link open the 404 page?

`page` must be a positive integer within the available results. Missing or empty values select page 1. A link such as `/search?q=typography&page=2` is valid only when that query has at least two pages of results. Content changes can reduce the result count; remove `page` from the URL or submit the query again to return to the first page.

## How do I ask for help?

Open an [issue](https://github.com/yuanzui-cf/nayuta/issues) with your operating system, Bun version, project commit or version, the command you ran, and the full relevant error. Include a small reproducible example and the page URL. Remove credentials and private content from logs before sharing them.
