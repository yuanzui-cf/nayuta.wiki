[Home](Home) · Next: [Configuration](Configuration)

This walkthrough creates your own repository from the template, opens it in a new Zed window, and previews it in Chrome. The demonstration uses the name `test-nayuta` and Private visibility; neither is required. Replace `YOUR_USERNAME` and `test-nayuta` with your own account and repository name throughout.

This guide targets [Nayuta 0.3.0](https://github.com/yuanzui-cf/nayuta/releases/tag/v0.3.0). **Use this template** copies the current default branch, so future template copies may be newer. For the exact release source, use the [`v0.3.0` tag](https://github.com/yuanzui-cf/nayuta/tree/v0.3.0).

## 1. Install the tools

Install [Git](https://git-scm.com/downloads) and a current stable [Bun 1.x](https://bun.sh/docs/installation). Bun installs dependencies and runs Astro; no separate Node.js installation is required. Use your preferred editor and terminal; this walkthrough uses Zed for editing.

```sh
git --version
bun --version
```

## 2. Use the template

Open [yuanzui-cf/nayuta](https://github.com/yuanzui-cf/nayuta) in Chrome. Click **Use this template → Create a new repository**.

![Open the Nayuta template repository](https://raw.githubusercontent.com/wiki/yuanzui-cf/nayuta/images/01-template-repository.png)

The creation form should list **yuanzui-cf/nayuta** as the repository template. Leave **Include all branches** off to start with the default branch.

![Create a repository from the Nayuta template](https://raw.githubusercontent.com/wiki/yuanzui-cf/nayuta/images/02-template-form.png)

Choose your account as **Owner**, enter a repository name (for example, **test-nayuta**), and choose **Public** or **Private** according to your needs. Public makes your source readable by everyone; Private limits source access to people you authorize. Both work for this local tutorial. A template creates a separate repository with its own history.

The screenshot below selects **Private** only for this demonstration.

![Demonstration repository settings with Private selected](https://raw.githubusercontent.com/wiki/yuanzui-cf/nayuta/images/03-private-repository-settings.png)

Leave the optional Copilot prompt empty and click **Create repository**.

Confirm that the new repository has the name and visibility you selected and contains the Nayuta project files.

![The demonstration repository after creation](https://raw.githubusercontent.com/wiki/yuanzui-cf/nayuta/images/05-private-repository-created.png)

The account shown in these screenshots is the walkthrough account. Choose your own account when following along. A private source repository does not automatically make a deployed website private.

## 3. Clone your repository

In your repository, open **Code** and copy its clone URL. Clone your new repository, not the original theme repository.

![Copy the new repository's SSH clone URL](https://raw.githubusercontent.com/wiki/yuanzui-cf/nayuta/images/05b-clone-url.png)

Open a new Ghostty window (or your preferred terminal) and navigate to the folder where you keep projects. With an existing SSH setup, run:

```sh
git clone git@github.com:YOUR_USERNAME/test-nayuta.git
cd test-nayuta
bun install
```

Alternatively, with an authenticated [GitHub CLI](https://cli.github.com/):

```sh
gh repo clone YOUR_USERNAME/test-nayuta
cd test-nayuta
bun install
```

You can also clone over HTTPS using the URL from **Code**. Public repositories can be cloned over HTTPS without signing in; private repositories require authentication through SSH, a credential manager, or GitHub CLI. GitHub account passwords cannot be used as Git passwords.

## 4. Open the project and start previewing

In Zed, choose **File → New Window**, then **File → Open** and select the cloned `test-nayuta` folder. Keep this window separate from the theme source project.

![Open the walkthrough project in Zed](https://raw.githubusercontent.com/wiki/yuanzui-cf/nayuta/images/06-zed-project.png)

In a terminal opened in `test-nayuta`, run:

```sh
bun run dev
```

Open [http://localhost:4321](http://localhost:4321) in Chrome, or use the address printed in your terminal if that port is occupied. Keep the development server running while you edit. Stop it with `Ctrl+C` when finished.

![The initial local preview in Chrome](https://raw.githubusercontent.com/wiki/yuanzui-cf/nayuta/images/07-local-preview.png)

Try editing `src/content/index.mdx` and saving it. The development server updates the page automatically.

Try the **Search articles...** field in the left sidebar. Enter a word from a bundled article, such as `typography`, and press Enter. On a phone-sized screen, open the left navigation drawer to find the field. Development search is available without a prior production build; after editing an article, reload the search page to use the updated index. See [Search](Search) for details.

## Where things live

| Path                      | What you edit                                                          |
| ------------------------- | ---------------------------------------------------------------------- |
| `src/config.ts`           | Site name, profile, URL, palette, navigation, and default post license |
| `src/content/index.mdx`   | Homepage content                                                       |
| `src/content/posts/`      | Article folders with an `index.md` or `index.mdx` and local assets     |
| `src/content/pages/`      | About, friends, and other standalone pages                             |
| `src/content/_left.astro` | Default left sidebar widgets                                           |
| `public/`                 | Images and downloads with stable public URLs                           |

Visit `/posts`, `/friend`, `/demo`, and `/posts/typography-test` to explore the bundled examples. Open `/demo/images` to try the image viewer, captions, fixed crops, and loading/error states. Open `/search?q=typography` to try article search.

## Useful commands

| Command                | Purpose                                                     |
| ---------------------- | ----------------------------------------------------------- |
| `bun run dev`          | Live development preview and search index, including drafts |
| `bun run check`        | Astro and TypeScript checks                                 |
| `bun run build`        | Generate the production site and search index in `dist/`    |
| `bun run preview`      | Preview the most recent production build, including search  |
| `bun run format:check` | Check formatting without changing files                     |
| `bun run format`       | Format the repository; this changes files                   |
| `bun run test`         | Run the theme's tests                                       |

If you have multiple JavaScript runtimes installed, `bun run --bun dev` explicitly selects Bun.

Continue with [Configuration →](Configuration).
