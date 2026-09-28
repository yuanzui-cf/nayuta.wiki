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

In 0.2.0, a red crossed-circle symbol means the browser could not load or decode the image. Open its URL directly and check the response. The placeholder retains space so the surrounding content stays usable. The bundled `/demo/images` page includes an intentionally invalid image to demonstrate this state.

Remote dimensions are detected on a best-effort basis during the build. A timeout or unavailable remote image does not fail the build, but it can still fail for readers. If dimensions are unknown, the image starts in a 16:9 placeholder and adopts its natural proportions once loaded. Supply accurate `width` and `height` through the [Image component](Writing-Posts#use-the-image-component-in-mdx-or-astro) when the initial reserved space must be exact. Missing imported local assets can still fail the build.

If many links break only after deployment under `/test-nayuta/`, read the [domain-root deployment guidance](Deployment).

## Why does an image not open the lightbox?

The viewer is new in 0.2.0 and requires browser JavaScript. Try the bundled `/demo/images` page first, then check the image:

- Images wrapped in a link keep their existing destination and are excluded from the viewer.
- Post-list covers navigate to the article; the article's detail cover can open in the viewer.
- `lightbox={false}` on the shared `Image` component or `data-lightbox="off"` on handwritten markup disables the viewer for that image.
- `data-image-native` opts handwritten images out of both loading and lightbox enhancements.
- Automatic enhancement of handwritten images applies inside the reading region. Use the shared `Image` component explicitly in custom Astro components.

If the viewer works locally but not after deployment, rebuild and publish the complete `dist/`, including `_astro/` assets. Check that browser or content-blocking rules are not preventing those scripts from loading. If **Original** opens a broken URL, check your `originalSrc` file or the source image URL.

## Why is the copyright card missing or showing the wrong license?

The card appears only on article detail pages, after the body and before tags. It is not a sidebar widget, standalone-page feature, or site-footer setting.

Each post's `copyright.enabled` overrides the site's `copyright.enabled`; if both are absent, the card is hidden. The license follows the same per-field inheritance rule. A post can therefore show a card even when the site's default is `enabled: false`. A license alone does not enable the card.

The 0.2.0 template enables cards with `CC BY-NC-SA 4.0`. An older site that keeps its original `src/config.ts` will not acquire that default automatically. See [Configuration](Configuration#post-copyright-defaults) and [the frontmatter examples](Writing-Posts#set-a-posts-copyright-and-license).

## Why does the build say a post enables the copyright card without a license?

The effective `enabled` value is `true`, but neither the site nor that post supplies a license. Set `copyright.license` to one of the [six supported CC 4.0 values](Configuration#post-copyright-defaults), or disable the card for that post. Use the exact spelling, including `4.0`; arbitrary license text, custom license URLs, and `MIT` are not supported card values.

The card always takes its author from `author` in `src/config.ts`. Its permalink combines the article path with `site_url`, so a local preview can correctly show the production domain. Change the site configuration if either value is wrong.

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

### Upgrading from 0.1.0 to 0.2.0

Start with the [release notes](https://github.com/yuanzui-cf/nayuta/releases/tag/v0.2.0) and [complete 0.1.0…0.2.0 comparison](https://github.com/yuanzui-cf/nayuta/compare/v0.1.0...v0.2.0). Apply the theme changes together on your update branch; copying only `Image.astro` or `CopyrightCard.astro` is not enough.

1. **Preserve your site.** Commit your work and keep your profile, `site_url`, authored content, images, and local sidebar components. Compare changes against the tagged release instead of replacing your customized site with the demo.
2. **Update dependencies and the image pipeline.** Bring across the matching `package.json` and `bun.lock` changes, including PhotoSwipe. Merge the Markdown image integration in `astro.config.ts`, the image utilities, shared component, layout controllers, post rendering, list rendering, and related styles. Retain any unrelated custom integrations. Run `bun install` and review/commit the resulting lockfile.
3. **Choose copyright defaults.** Apply the new config types, post schema, and card rendering. Add `copyright` settings to your own `src/config.ts` if wanted. Keeping your old configuration without those fields leaves cards off unless individual posts enable them. Existing Markdown images need no syntax changes; existing post frontmatter remains valid.
4. **Review custom images and fonts.** Use the shared `Image` component for custom MDX/Astro images and explicit options. Preserve `data-image-native` on content whose image behavior is controlled elsewhere. The interface font fallback needs no configuration change.
5. **Check and publish.** Run the commands above, then `bun run preview`. Verify a post's card, body images, detail cover, archive cover navigation, and the viewer at desktop and phone widths. Confirm **Original** URLs, RSS, the sitemap, and final-domain permalinks before deploying.

The new `/demo/images` page is optional demo content. If you copy it for reference, include its referenced assets; remove it and its navigation links together if you do not want it on your site.

## How do I ask for help?

Open an [issue](https://github.com/yuanzui-cf/nayuta/issues) with your operating system, Bun version, project commit or version, the command you ran, and the full relevant error. Include a small reproducible example and the page URL. Remove credentials and private content from logs before sharing them.
