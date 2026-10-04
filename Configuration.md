[← Quick Start](Quick-Start) · [Home](Home) · [Writing Posts →](Writing-Posts)

Open `src/config.ts` in Zed. Replace the bundled profile with your own details. This is the configuration used in the walkthrough:

```typescript
import type { Config } from '@type/config';

const config: Config = {
  title: 'My Nayuta Notebook',
  author: 'Alex',
  avatar: '/assets/images/avatar.png',
  description: 'Notes on reading, building, and everyday life.',
  site_url: 'https://example.com',
  theme: 'nayuta',
  since: '2026-09-21',
  postsPerPage: 10,
  copyright: { enabled: true, license: 'CC BY-NC-SA 4.0' },
  links: [
    { text: 'Posts', url: '/posts' },
    { text: 'About', url: '/about' },
    { text: 'Friends', url: '/friend' },
  ],
};

export default config;
```

`example.com` is a placeholder. Before deployment, change `site_url` to your real, absolute HTTP(S) site address. It configures generated URLs, RSS, and the sitemap; it does not register a domain or publish a website. The About link starts working after you create the page in [Pages and Sidebars](Pages-and-Sidebars).

## Profile and metadata

| Field          | Purpose                                                                              |
| -------------- | ------------------------------------------------------------------------------------ |
| `title`        | Site name and browser title                                                          |
| `author`       | Name shown in the profile and post copyright cards                                   |
| `avatar`       | Profile image and site icon                                                          |
| `description`  | Profile description and default page description                                     |
| `site_url`     | Final website URL, including `https://`; also used by copyright-card permalinks      |
| `since`        | Start date used by the website-status widget                                         |
| `postsPerPage` | Positive integer for post archives, tag archives, and search results; defaults to 10 |
| `copyright`    | Default post-card visibility and Creative Commons 4.0 license                        |
| `links`        | Profile navigation and social links                                                  |

The homepage heading is set separately in `src/content/index.mdx`.

Article search is included without an API key or a separate service. `postsPerPage` sets its result-page size as well as archive sizes. To omit an individual article from the index, use the post's `exclude_in_search` frontmatter field. See [Search](Search).

## Post copyright defaults

A copyright card appears after the article body and before its tags. It shows the article title, `author` from `src/config.ts`, the article URL built from `site_url`, and a link to the selected license. It applies to blog posts only; standalone pages and the site footer are separate.

The 0.3.0 template and the walkthrough configuration above enable cards with this setting inside the `config` object:

```typescript
copyright: {
  enabled: true,
  license: 'CC BY-NC-SA 4.0',
},
```

![A Nayuta 0.2.0 copyright card after the article body and before tags](https://raw.githubusercontent.com/wiki/yuanzui-cf/nayuta/images/21-copyright-card-v020.png)

Choose the license you want to apply to your posts. Use one of these exact values; the links lead to the official license summaries:

| Configuration value | License summary                                                                               |
| ------------------- | --------------------------------------------------------------------------------------------- |
| `CC BY 4.0`         | [Attribution](https://creativecommons.org/licenses/by/4.0/)                                   |
| `CC BY-SA 4.0`      | [Attribution-ShareAlike](https://creativecommons.org/licenses/by-sa/4.0/)                     |
| `CC BY-ND 4.0`      | [Attribution-NoDerivatives](https://creativecommons.org/licenses/by-nd/4.0/)                  |
| `CC BY-NC 4.0`      | [Attribution-NonCommercial](https://creativecommons.org/licenses/by-nc/4.0/)                  |
| `CC BY-NC-SA 4.0`   | [Attribution-NonCommercial-ShareAlike](https://creativecommons.org/licenses/by-nc-sa/4.0/)    |
| `CC BY-NC-ND 4.0`   | [Attribution-NonCommercial-NoDerivatives](https://creativecommons.org/licenses/by-nc-nd/4.0/) |

To hide cards by default while retaining a license for posts that opt in, set:

```typescript
copyright: {
  enabled: false,
  license: 'CC BY-NC-SA 4.0',
},
```

Each post can override `enabled` and `license` independently. This is a default, not a master switch: a post with `copyright.enabled: true` can still show its card. See [per-post examples](Writing-Posts#set-a-posts-copyright-and-license).

If neither the site nor the post specifies `enabled`, the card is hidden. Merely selecting a license does not enable it. An enabled post must obtain a supported license from either the site or its own frontmatter; otherwise its build fails.

The theme's MIT code license and your posts' selected content license are separate.

## Replace the avatar

Replace `public/assets/images/avatar.png`, or add another image and update the path:

```typescript
avatar: '/assets/images/my-avatar.jpg',
```

A file at `public/assets/images/my-avatar.jpg` is served at `/assets/images/my-avatar.jpg`. Do not include `/public` in the URL.

## Choose a palette

Set `theme` to one of the following values, save, and check Chrome:

| Palette         | Appearance                                                 |
| --------------- | ---------------------------------------------------------- |
| `nayuta`        | Charcoal surfaces and blue accents; the checked-in default |
| `nayuta-aqua`   | Deep blue surfaces and cyan accents                        |
| `midnight-blue` | Near-black navy with blue accents                          |
| `oled-dark`     | Black and grayscale                                        |
| `sakura-pink`   | Dark plum surfaces and pink accents                        |

All five bundled palettes are dark. Selection is configured by the author; there is no built-in visitor palette picker. Further color customization lives in `src/assets/styles/themes/`.

## Add a social link

Add an entry to `links`, replacing the username:

```typescript
{
  text: 'GitHub',
  url: 'https://github.com/YOUR_USERNAME',
  target: '_blank',
  icon: { type: 'icon', name: 'fa-brands fa-github' },
}
```

For an icon-only link, add `iconOnly: true` and `ariaLabel: 'GitHub'`. Adding a navigation link does not create its target page.

Continue with [Writing Posts →](Writing-Posts).
