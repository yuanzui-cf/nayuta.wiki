# Configuration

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
  links: [
    { text: 'Posts', url: '/posts' },
    { text: 'About', url: '/about' },
    { text: 'Friends', url: '/friend' },
  ],
};

export default config;
```

![Edit the site configuration in Zed](https://raw.githubusercontent.com/wiki/yuanzui-cf/nayuta/images/08-zed-configuration.png)

`example.com` is a placeholder. Before deployment, change `site_url` to your real, absolute HTTP(S) site address. It configures generated URLs, RSS, and the sitemap; it does not register a domain or publish a website. The About link starts working after you create the page in [Pages and Sidebars](Pages-and-Sidebars).

## Profile and metadata

| Field          | Purpose                                                    |
| -------------- | ---------------------------------------------------------- |
| `title`        | Site name and browser title                                |
| `author`       | Name shown in the profile                                  |
| `avatar`       | Profile image and site icon                                |
| `description`  | Profile description and default page description           |
| `site_url`     | Final website URL, including `https://`                    |
| `since`        | Start date used by the website-status widget               |
| `postsPerPage` | Positive integer for post and tag archives; defaults to 10 |
| `links`        | Profile navigation and social links                        |

The homepage heading is set separately in `src/content/index.mdx`.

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
