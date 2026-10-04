[← Writing Posts](Writing-Posts) · [Home](Home) · [Search →](Search)

Standalone pages are separate from blog posts and do not automatically appear in the post archive.

## 1. Replace the homepage

Edit the existing `src/content/index.mdx`:

```mdx
---
title: 'Welcome to My Notebook'
description: 'A small place for things worth remembering.'
---

Hi, I am Alex. I write about reading, building, and everyday life.

## Explore

- [Read my posts](/posts)
- [About this site](/about)
- [Visit my friends](/friend)
```

![The customized homepage](https://raw.githubusercontent.com/wiki/yuanzui-cf/nayuta/images/11-custom-homepage.png)

You can use `index.md`, `index.mdx`, or `index.astro`; keep exactly one homepage file. Edit authored content in `src/content/`; `src/pages/index.astro` is the theme's homepage dispatcher.

## 2. Create an About page

Create `src/content/pages/about.md`:

```markdown
---
title: 'About This Site'
description: 'What I am writing about and why.'
template: default
---

This notebook is where I keep reading notes and small discoveries.

## What you will find

- Notes from books I enjoy.
- Things I learn while building software.
- Occasional updates from everyday life.
```

![Edit the About page in Zed](https://raw.githubusercontent.com/wiki/yuanzui-cf/nayuta/images/12-zed-about-page.png)

Save and visit `/about`. Add `{ text: 'About', url: '/about' }` to the `links` array in `src/config.ts` if it is not there already.

| Source                               | URL              |
| ------------------------------------ | ---------------- |
| `src/content/index.mdx`              | `/`              |
| `src/content/pages/about.md`         | `/about`         |
| `src/content/pages/notes/index.mdx`  | `/notes`         |
| `src/content/pages/notes/reading.md` | `/notes/reading` |

Page paths preserve filename case. Use lowercase names and hyphens for predictable URLs. `about.md` and `about/index.mdx` resolve to the same URL, so choose one. A page can override its URL with `slug: notes/reading-list` without a leading slash; this does not change relative assets or sidebar lookup.

Directories named `assets/` and underscore-prefixed files or directories are excluded from route discovery. Generated system routes, such as the `/posts` archive and `/search`, take precedence over matching authored page URLs.

## 3. Make a friends page

Edit the existing `src/content/pages/friend.mdx` and keep `template: friend`:

```mdx
---
title: 'Friends and Reading'
template: friend
withRightSidebar: false
categories:
  - id: blogs
    title: 'Worth a Visit'
friends:
  - name: 'Example Journal'
    href: 'https://example.org'
    desc: 'A place for thoughtful notes.'
    faviconText: 'E'
    tags: ['Writing']
    category: blogs
mySite:
  name: 'My Nayuta Notebook'
  url: 'https://example.com'
  avatar: '/assets/images/avatar.png'
  desc: 'Notes on reading, building, and everyday life.'
---

A few places I enjoy visiting. Replace this example with your own friends.
```

![The friends page in the walkthrough project](https://raw.githubusercontent.com/wiki/yuanzui-cf/nayuta/images/13-friends-preview.png)

Each friend needs a `name` and `href`. Match `category` to a category `id`. Use `favicon` for an image URL or `faviconText` for a text icon. Fill in `mySite` yourself; it is not automatically synchronized with `src/config.ts`. Friend-card tags do not create article-tag archives.

## 4. Customize the sidebars

`src/content/_left.astro` contains the default left widgets: Search, Recent Posts, Tag Cloud, and Website Status, in that order. The search field submits to `/search` when the reader presses Enter. It also appears in the left drawer on smaller screens.

To include search in a custom sidebar, import and render `SearchWidget` inside that component:

```astro
---
import SearchWidget from '@widgets/sidebar/SearchWidget.astro';
import RecentPosts from '@widgets/sidebar/RecentPosts.astro';
---

<SearchWidget />
<RecentPosts />
```

A local `_left.astro` replaces the default left widgets, so include `<SearchWidget />` there if that page should retain its search field. The `/search` page itself uses the root sidebar defaults. See [Search](Search) for indexing and result behavior.

Create `src/content/_right.astro` to add optional right content:

```astro
---
import RecentPosts from '@widgets/sidebar/RecentPosts.astro';
import WebsiteStatus from '@widgets/sidebar/WebsiteStatus.astro';
---

<RecentPosts />
<WebsiteStatus />
```

![The default right sidebar component in Zed](https://raw.githubusercontent.com/wiki/yuanzui-cf/nayuta/images/14b-zed-sidebar.png)

Widgets render in source order. Ordinary pages have no right column or right drawer unless a right component exists. Article details always show the outline first, followed by optional right content.

For one page's own sidebar, move its body into a folder and put the component beside it:

```text
src/content/pages/about/
├── index.md
└── _right.astro
```

Move the existing `about.md` to `about/index.md`; do not keep both. Each side independently uses the component beside the body, falling back to the matching component in `src/content/`. Intermediate parent directories are not searched. A local component replaces the root component; it does not append to it. Pages in the same directory share that directory's sidebar.

![A page with optional right-side widgets](https://raw.githubusercontent.com/wiki/yuanzui-cf/nayuta/images/14-sidebar-preview.png)

Use these frontmatter switches when needed:

| Field                     | Effect                                                 |
| ------------------------- | ------------------------------------------------------ |
| `withLeftSidebar: false`  | Hide the entire left region                            |
| `withProfileCard: false`  | Hide only the profile card                             |
| `withRightSidebar: false` | Hide optional right content; keep an article's outline |

Setting `withRightSidebar: true` does not create a column without a component. Use the switch to hide the region; an empty local component still counts as present.

## 5. Optional: author an Astro page

For a page composed of Astro components, create `src/content/pages/projects.astro`:

```astro
---
export const page = {
  title: 'My Projects',
  description: 'Things I am building.',
};
---

<p>Here are a few projects I am working on.</p>
```

This becomes `/projects`. Supply body content only; the theme provides the document, title, and frame. Astro-authored pages do not have automatic Markdown heading extraction. Blog articles remain Markdown or MDX.

### Images on pages and in sidebars

Markdown images on the homepage and standalone pages get the same loading feedback and lightbox as article images. For MDX or Astro, use the shared `Image` component when you need explicit options. To add a project image to the Astro example above, replace its contents with:

```astro
---
import Image from '@layouts/components/Image.astro';

export const page = {
  title: 'My Projects',
  description: 'Things I am building.',
};
---

<p>Here are a few projects I am working on.</p>

<figure>
  <Image
    src="/assets/images/banner.png"
    alt="Nayuta theme banner"
    loading="eager"
  />
  <figcaption>A preview of my notebook.</figcaption>
</figure>
```

The banner already exists in the template. Replace it with your own asset when ready. Add `lightbox={false}` to keep the image on the page without opening the viewer. Each reading region has its own image group; linked images keep their destination. See [Writing Posts](Writing-Posts#use-the-image-component-in-mdx-or-astro) for fixed crops, larger originals, and handwritten-image opt-outs.

Inside custom sidebar components, use the shared `Image` component explicitly for loading behavior; automatic enhancement of handwritten images is limited to the reading region. For a sidebar portrait, use `lightbox={false}` and import `Image` inside that sidebar's own Astro script block.

Copyright cards are specific to blog posts. Adding `copyright` to a standalone page or homepage does not create a card there, and these settings do not change the site footer.

Continue with [Search →](Search).
