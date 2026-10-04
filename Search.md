[← Pages and Sidebars](Pages-and-Sidebars) · [Home](Home) · [Deployment →](Deployment)

Nayuta 0.3.0 includes full-text article search powered by [Pagefind](https://pagefind.app/). It works during local development and on the generated static site, without an API key or a hosted search service.

## Find an article

1. Find **Search articles...** in the left sidebar. On a smaller screen, open the left navigation drawer.
2. Enter keywords, such as `typography` in the bundled demo, and press Enter.
3. The browser opens `/search?q=typography`. Select a result to read the article, or use the pagination controls to see more matches.

Search runs after you submit the form. The results page shows `Search: typography` as its heading, with breadcrumbs `Home > Posts > Search: typography`. Each result includes its title, publication date, reading time, and a body excerpt with matching text highlighted. Results use Pagefind's relevance order.

## What is searchable

Search covers the titles and rendered bodies of Markdown and MDX posts. The homepage, standalone pages, friend cards, sidebars, navigation, copyright cards, and tag controls are not indexed as article content.

| Post setting                         | During `bun run dev`         | In the production build |
| ------------------------------------ | ---------------------------- | ----------------------- |
| Published post with default settings | Included                     | Included                |
| `draft: true`                        | Included, with a draft badge | Excluded                |
| `exclude_in_search: true`            | Excluded                     | Excluded                |

To omit one article from search, add the following inside its existing frontmatter:

```yaml
exclude_in_search: true
```

The field defaults to `false`. It affects only Nayuta's search index: a published article still has its page, archive links, tags, RSS entry, and post counts. It does not make content private or prevent external search engines from finding it. See [Writing Posts](Writing-Posts#control-search-visibility).

## Result pages and links

`postsPerPage` in `src/config.ts` controls search results as well as post and tag archives. Use a positive integer; the default is 10.

| URL                           | Result                                           |
| ----------------------------- | ------------------------------------------------ |
| `/search?q=typography`        | First page of matches                            |
| `/search?q=typography&page=2` | Second page, if enough results exist             |
| `/search`                     | Empty first page with a link to the post archive |

Pagination preserves the query. You can share a result-page URL, refresh it, or use the browser's Back and Forward buttons. A missing or empty `page` value selects page 1. Invalid page values, such as `0`, `-1`, or `abc`, and pages beyond the result count open the site's 404 page.

A query with no matches has an empty first page and a **Browse all posts.** link. Search results require JavaScript; when it is disabled, the page explains this and links to the static post archive.

## Preview and publish search

For local writing, run:

```sh
bun run dev
```

The integration indexes rendered articles when the development server starts. Changes under `src/` invalidate that index; the next request for index files rebuilds it. Reload the search page after editing an article to search the updated content. No prior production build or separate indexing command is required.

For a production preview, run:

```sh
bun run build
bun run preview
```

The build generates the index in `dist/pagefind/`. Preview serves that saved index, so rebuild after content changes. Production drafts are excluded automatically.

Deploy **all of `dist/`**, including `pagefind/` and `_astro/`. Install development dependencies in the build environment: Pagefind is a build dependency. The published site serves static files and needs no running search server. Follow [Deployment](Deployment) for host-specific setup.

## Customize the search field

The bundled `src/content/_left.astro` renders `SearchWidget` before the other left widgets. Import `SearchWidget` from `@widgets/sidebar/SearchWidget.astro` in a custom `_left.astro` or `_right.astro` to place it elsewhere. A local sidebar replaces its root counterpart, so retain the widget explicitly where you want the field. The [sidebar example](Pages-and-Sidebars#4-customize-the-sidebars) shows the import and markup.

The search page uses the root sidebar components. Hiding or removing a search field changes the entry point; it does not disable the `/search` route or remove posts from the index.

If results are missing or the page says **Search is unavailable.**, follow [search troubleshooting](FAQ#why-is-search-empty-or-unavailable).

Continue with [Deployment →](Deployment).
