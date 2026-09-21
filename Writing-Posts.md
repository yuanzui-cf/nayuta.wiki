# Writing Posts

[← Configuration](Configuration) · [Home](Home) · [Pages and Sidebars →](Pages-and-Sidebars)

Articles live in `src/content/posts/`. Use `.md` for ordinary Markdown, or `.mdx` when you want to import components.

## 1. Write your first post

Create `src/content/posts/hello-world.md` in Zed:

```markdown
---
title: 'Hello, Nayuta'
publishDate: '2026-09-21'
description: 'My first post, from a fresh template to a working notebook.'
tags: ['Nayuta', 'Notes']
draft: false
---

This is my first post on my own Nayuta site.

## Why I am starting

I want a place to keep the things I learn and the books I read.

## What comes next

- Personalize the homepage.
- Write a reading note.
- Share the finished site with a friend.
```

![Write the first post in Zed](https://raw.githubusercontent.com/wiki/yuanzui-cf/nayuta/images/09-zed-first-post.png)

Save the file and visit `/posts/hello-world` in Chrome. It also appears in `/posts`.

![The first post rendered in Chrome](https://raw.githubusercontent.com/wiki/yuanzui-cf/nayuta/images/10-first-post-preview.png)

The section between the two `---` lines is **frontmatter**, which describes the article. The theme renders the title, so start body sections with `##` instead of repeating the title as `#`.

## 2. Understand the fields

| Field         | Required? | Meaning                                          |
| ------------- | --------- | ------------------------------------------------ |
| `title`       | Yes       | Article title                                    |
| `publishDate` | Yes       | Date string, such as `'2026-09-21'`              |
| `description` | No        | Summary and page description                     |
| `cover`       | No        | Public URL, HTTP(S) URL, or relative image path  |
| `tags`        | No        | An array of nonempty strings                     |
| `draft`       | No        | Defaults to `false`; set to `true` while writing |

Use spaces for YAML indentation and quote dates. Reading time is calculated automatically. Posts sort newest first; a future `publishDate` does not schedule publication.

## 3. Preview a draft

Change the field to:

```yaml
draft: true
```

Development mode (`bun run dev`) displays drafts with a draft badge. Production builds exclude them from article routes, archives, tags, sidebar lists, RSS, and post counts. `bun run preview` shows the production build, so drafts are absent there too.

Set `draft: false` when ready, then rebuild and deploy. A draft stored in a public source repository is still readable through GitHub even though it is excluded from the generated website.

## 4. Add an image

For a shared image, place it in `public/assets/images/` and reference it without the `public` prefix. The template already includes a banner you can try:

```markdown
![Nayuta banner](/assets/images/banner.png)
```

For an article with its own images, use a folder bundle:

```text
src/content/posts/my-trip/
├── index.md
├── cover.jpg
└── lake.jpg
```

Then write:

```markdown
---
title: 'A Weekend Away'
publishDate: '2026-09-21'
cover: './cover.jpg'
tags: ['Travel']
---

## By the lake

![The lake at sunset](./lake.jpg)
```

Add the actual image files before using these paths. The resulting article URL is `/posts/my-trip`. Use either `my-trip.md` or `my-trip/index.md`, not both. For stable download URLs, put attachments in `public/`.

## 5. Tags and article navigation

Tags automatically link to archives such as `/tag/Nayuta`. They are case-sensitive: `Astro` and `astro` are different tags. Duplicate tags within one post are removed; empty tags are rejected.

The all-posts archive starts at `/posts`; later pages use `/posts/page/2`. `postsPerPage` in `src/config.ts` controls the page size. Pagination is hidden when there is only one page.

Markdown headings generate the article outline. On desktop it appears on the right; on narrower screens it is available through a drawer.

## 6. Use an MDX component

Create `src/content/posts/writing-tips.mdx`:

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

Callout types are `note`, `tip`, `important`, `warning`, and `caution`. Keep blank lines around Markdown inside component tags.

See the bundled `/posts/typography-test` page for more examples.

Continue with [Pages and Sidebars →](Pages-and-Sidebars).
