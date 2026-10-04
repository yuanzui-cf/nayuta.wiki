[← Configuration](Configuration) · [Home](Home) · [Pages and Sidebars →](Pages-and-Sidebars)

Articles live in `src/content/posts/`. **We recommend one folder per post**, with the article body in `index.md` or `index.mdx` and its images in `assets/`. This keeps each article self-contained: you can move, copy, or maintain its text and images together.

## 1. Create an article folder

Start with this structure in Zed:

```text
src/content/posts/
└── 2026-09-21-this-is-a-post/
    ├── index.md          # Or index.mdx; choose one
    └── assets/           # Images for this article
        └── cover.png
```

Use `index.md` for ordinary Markdown, or `index.mdx` when you want to import components. Keep only one body file in the folder. The date prefix is a useful naming convention, not a requirement. With this folder name, the article URL is `/posts/2026-09-21-this-is-a-post`; the terminal `index` is omitted.

The folder name determines the URL, `title` determines the displayed title, and `publishDate` determines the displayed date and sorting. A date in the folder name does not fill in `publishDate` for you. Renaming a published folder changes its URL, so update any links to it.

For this walkthrough, copy the template's `public/assets/images/banner.png` into the new `assets/` folder and name the copy `cover.png`. You can replace it with your own image later.

## 2. Write and preview the post

Create `src/content/posts/2026-09-21-this-is-a-post/index.md`:

```markdown
---
title: 'Hello, Nayuta'
publishDate: '2026-09-21'
description: 'My first post, from a fresh template to a working notebook.'
cover: './assets/cover.png'
tags: ['Nayuta', 'Notes']
draft: false
---

This is my first post on my own Nayuta site.

## Why I am starting

I want a place to keep the things I learn and the books I read.

## My first image

![Nayuta banner stored with this article](./assets/cover.png)

## What comes next

- Personalize the homepage.
- Write a reading note.
- Share the finished site with a friend.
```

![A folder-based post with its local cover image in Zed](https://raw.githubusercontent.com/wiki/yuanzui-cf/nayuta/images/18-zed-bundled-post.png)

Save the file, keep `bun run dev` running, and visit `/posts/2026-09-21-this-is-a-post` in Chrome. The article also appears in `/posts`.

![The folder-based article rendered with Nayuta 0.2.0](https://raw.githubusercontent.com/wiki/yuanzui-cf/nayuta/images/23-article-preview-v020.png)

The section between the two `---` lines is **frontmatter**, which describes the article. The theme renders the title, so start body sections with `##` instead of repeating the title as `#`.

## 3. Understand the fields

| Field               | Required? | Meaning                                                                  |
| ------------------- | --------- | ------------------------------------------------------------------------ |
| `title`             | Yes       | Article title                                                            |
| `publishDate`       | Yes       | Date string, such as `'2026-09-21'`                                      |
| `description`       | No        | Summary and page description                                             |
| `cover`             | No        | Relative image path, public URL, or HTTP(S) URL                          |
| `tags`              | No        | An array of nonempty strings                                             |
| `draft`             | No        | Defaults to `false`; set to `true` while writing                         |
| `exclude_in_search` | No        | Defaults to `false`; set to `true` to omit this post from article search |
| `copyright`         | No        | Override the site's card visibility and/or Creative Commons 4.0 license  |

Use spaces for YAML indentation and quote dates. Reading time is calculated automatically. Posts sort newest first; a future `publishDate` does not schedule publication.

### Set a post's copyright and license

The [site configuration](Configuration#post-copyright-defaults) supplies the default visibility and license. The walkthrough post inherits both without adding any frontmatter. Its card appears after the body, before the tags, and uses the site author and canonical site URL.

To hide the card for one post, add this inside its existing frontmatter, between the `---` lines:

```yaml
copyright:
  enabled: false
```

To change only this post's license while retaining the site's visibility setting:

```yaml
copyright:
  license: CC BY 4.0
```

To enable a card for this post even if cards are disabled by default, and supply its license explicitly:

```yaml
copyright:
  enabled: true
  license: CC BY-SA 4.0
```

The two fields inherit independently. You can omit the post's `license` if the site already supplies one. A license by itself does not turn a card on; an enabled card without a license fails the build. Use an exact value from the [supported license list](Configuration#post-copyright-defaults).

Keep only one `copyright` block per post. Preview the result at the bottom of the article. The card is added automatically; you do not need to import a component or repeat the notice in the body.

## 4. Keep images with their article

Put images used only by this article in its `assets/` folder. Paths are relative to `index.md` or `index.mdx`:

```text
2026-09-21-this-is-a-post/
├── index.md
└── assets/
    ├── cover.jpg
    └── lake.jpg
```

After adding those actual files, set the cover in frontmatter and use Markdown for body images:

```markdown
---
title: 'A Weekend Away'
publishDate: '2026-09-21'
cover: './assets/cover.jpg'
tags: ['Travel']
---

## By the lake

![The lake at sunset](./assets/lake.jpg)
```

The same relative image syntax works in Markdown and MDX. `assets/` is excluded from article discovery, so its files do not become posts. Images referenced by the article are processed during the build; the folder is not automatically published at `/posts/.../assets/`.

For shared images or files that need stable download URLs, use `public/`. For example, `public/assets/images/banner.png` is referenced as:

```markdown
![Nayuta banner](/assets/images/banner.png)
```

You can also place `_left.astro` or `_right.astro` beside the article's `index.md` to give that article its own sidebar. See [Pages and Sidebars](Pages-and-Sidebars).

### Image loading and the lightbox

Ordinary Markdown images automatically use lazy loading and a theme-colored placeholder. After decoding, the image fades in. Known dimensions reserve the image's proportions; unknown dimensions initially reserve a 16:9 area and adjust to the natural ratio after loading. Failed images retain their space and show a red crossed-circle symbol.

Open the walkthrough article and select its cover or a body image:

1. The image opens in the lightbox. Images in the same reading region are grouped together, including the article's detail cover.
2. Use the previous/next buttons, keyboard arrow keys, or swipe gestures to move between images. Use the zoom control or pinch gesture to inspect details.
3. Select **Original** to open the current image source in a new tab.
4. Select **Close** or press `Escape` to return to the page. Keyboard focus returns to the image's opening control.

![Nayuta 0.2.0 image viewer with navigation, zoom, original-image access, and a caption](https://raw.githubusercontent.com/wiki/yuanzui-cf/nayuta/images/22-image-lightbox-v020.png)

Captions use a surrounding `figcaption`, falling back to the image's `alt` text. Write useful alt text even when you provide a caption. The viewer follows the selected palette and respects reduced-motion preferences. Ordinary images remain visible without JavaScript; the interactive viewer requires it.

Post-list covers use the loading treatment but keep their article navigation. Images already wrapped in a link keep that destination and do not open the lightbox. For example, this image remains a link to `/about`:

```markdown
[![About this site](./assets/cover.png)](/about)
```

Open `/demo/images` for more examples of captions, crops, excluded portraits, and a deliberately broken image.

### Use the Image component in MDX or Astro

For per-image options, import `Image` from `@layouts/components/Image.astro`. Create `src/content/posts/2026-09-21-image-notes/index.mdx` and copy `public/assets/images/banner.png` to its `assets/cover.png`:

```mdx
---
title: 'Image Notes'
publishDate: '2026-09-21'
tags: ['Images']
---

import Image from '@layouts/components/Image.astro';
import cover from './assets/cover.png';

## A closer look

<figure>
  <Image src={cover} alt="Nayuta theme banner" loading="eager" />
  <figcaption>A little space between one chapter and the next.</figcaption>
</figure>
```

Visit `/posts/2026-09-21-image-notes`. Use `loading="eager"` for an important image near the top of the page; other images default to `lazy`. Imported local images supply dimensions during the build. For a public or remote image, pass its URL as `src` instead.

| Option              | Example                                      | Effect                                                                                                                                 |
| ------------------- | -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Fixed crop          | `ratio="16 / 9"`                             | Crop the page image to this ratio; the viewer can still show the full image.                                                           |
| Exclude from viewer | `lightbox={false}`                           | Keep loading feedback without opening the lightbox.                                                                                    |
| Larger original     | `originalSrc="/assets/images/full-size.jpg"` | Use that file in the viewer and for **Original**; add the actual file under `public/assets/images/`.                                   |
| Reserve exact size  | `width={1200} height={800}`                  | Reserve these proportions, useful when a remote image's dimensions cannot be read during the build. Use the image's actual dimensions. |

In `.astro` content, put the imports in its `---` script block and the `<figure>` in its body. See [Pages and Sidebars](Pages-and-Sidebars#images-on-pages-and-in-sidebars) for a complete example.

Handwritten `<img>` and `<picture>` in article or page prose also receive runtime enhancement. Set `loading="lazy"` yourself if their requests should be deferred. Add `data-lightbox="off"` to a handwritten image to skip the viewer, or `data-image-native` to opt out of both enhancements when another component owns the image behavior:

```html
<img
  src="/assets/images/avatar.png"
  alt="Alex"
  loading="lazy"
  data-lightbox="off"
/>
```

Remote dimension detection is best effort: an unavailable remote image does not fail the build. A missing imported local file can still fail it. See [image troubleshooting](FAQ#why-are-images-broken) and the [0.3.0 component reference](https://github.com/yuanzui-cf/nayuta/blob/v0.3.0/docs/develop/components.md#images-and-lightbox).

### Are single-file posts supported?

Yes. `src/content/posts/short-note.md` produces `/posts/short-note`. Folder-based posts are our recommended default because text, images, and optional sidebar components stay together, even as an article grows.

To convert a single-file post without changing its URL, move `short-note.md` to `short-note/index.md`, move its images into `short-note/assets/`, and update the relative paths. Remove the old body file; keep only one source for each post URL.

## 5. Preview a draft

Change the field to:

```yaml
draft: true
```

Development mode (`bun run dev`) displays drafts with a draft badge and includes them in search unless they opt out. Production builds exclude them from article routes, archives, tags, sidebar lists, RSS, post counts, and the search index. `bun run preview` shows the production build, so drafts are absent there too.

Set `draft: false` when ready, then rebuild and deploy. A draft stored in a public source repository is still readable through GitHub even though it is excluded from the generated website.

### Control search visibility

Published posts are searchable by default. To keep a post published while excluding it from Nayuta's search, add this inside its frontmatter:

```yaml
exclude_in_search: true
```

This removes the article from the Pagefind index in both development and production. Its URL, archive entries, tags, RSS entry, and post counts remain available. This setting does not make an article private or control external search engines. Remove it or set it to `false` to include the post again.

Search covers titles and rendered article bodies. Results show matching excerpts from the body rather than the frontmatter `description`. After editing, reload the development search page, or rebuild and redeploy for production. See [Search](Search) for the complete workflow.

## 6. Tags and article navigation

Tags automatically link to archives such as `/tag/Nayuta`. They are case-sensitive: `Astro` and `astro` are different tags. Duplicate tags within one post are removed; empty tags are rejected.

The all-posts archive starts at `/posts`; later pages use `/posts/page/2`. `postsPerPage` in `src/config.ts` controls the page size. Pagination is hidden when there is only one page.

Markdown headings generate the article outline. On desktop it appears on the right; on narrower screens it is available through a drawer.

## 7. Use an MDX component

Use the same folder-based format for MDX. Create `src/content/posts/2026-09-21-writing-tips/index.mdx`:

```mdx
---
title: 'A Small Writing Tip'
publishDate: '2026-09-21'
tags: ['Writing']
---

import Callout from '@widgets/article/Callout.astro';

## Start small

<Callout type="tip" title="Keep a draft">

You can save an unfinished post and return to it later.

</Callout>
```

Visit `/posts/2026-09-21-writing-tips`. Add an `assets/` folder when the article needs images. Callout types are `note`, `tip`, `important`, `warning`, and `caution`. Keep blank lines around Markdown inside component tags.

See the bundled `/posts/typography-test` page for more examples.

Continue with [Pages and Sidebars →](Pages-and-Sidebars).
