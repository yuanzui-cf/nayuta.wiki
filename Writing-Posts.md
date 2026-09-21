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

![The folder-based article rendered in Chrome](https://raw.githubusercontent.com/wiki/yuanzui-cf/nayuta/images/19-bundled-post-preview.png)

The section between the two `---` lines is **frontmatter**, which describes the article. The theme renders the title, so start body sections with `##` instead of repeating the title as `#`.

## 3. Understand the fields

| Field         | Required? | Meaning                                          |
| ------------- | --------- | ------------------------------------------------ |
| `title`       | Yes       | Article title                                    |
| `publishDate` | Yes       | Date string, such as `'2026-09-21'`              |
| `description` | No        | Summary and page description                     |
| `cover`       | No        | Relative image path, public URL, or HTTP(S) URL  |
| `tags`        | No        | An array of nonempty strings                     |
| `draft`       | No        | Defaults to `false`; set to `true` while writing |

Use spaces for YAML indentation and quote dates. Reading time is calculated automatically. Posts sort newest first; a future `publishDate` does not schedule publication.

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

### Are single-file posts supported?

Yes. `src/content/posts/short-note.md` produces `/posts/short-note`. Folder-based posts are our recommended default because text, images, and optional sidebar components stay together, even as an article grows.

To convert a single-file post without changing its URL, move `short-note.md` to `short-note/index.md`, move its images into `short-note/assets/`, and update the relative paths. Remove the old body file; keep only one source for each post URL.

## 5. Preview a draft

Change the field to:

```yaml
draft: true
```

Development mode (`bun run dev`) displays drafts with a draft badge. Production builds exclude them from article routes, archives, tags, sidebar lists, RSS, and post counts. `bun run preview` shows the production build, so drafts are absent there too.

Set `draft: false` when ready, then rebuild and deploy. A draft stored in a public source repository is still readable through GitHub even though it is excluded from the generated website.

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
