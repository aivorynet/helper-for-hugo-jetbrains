[![Version](https://img.shields.io/jetbrains/plugin/v/net.aivory.helper.hugo)](https://plugins.jetbrains.com/plugin/index?xmlId=net.aivory.helper.hugo) [![Downloads](https://img.shields.io/jetbrains/plugin/d/net.aivory.helper.hugo)](https://plugins.jetbrains.com/plugin/index?xmlId=net.aivory.helper.hugo) [![Rating](https://img.shields.io/jetbrains/plugin/r/stars/net.aivory.helper.hugo)](https://plugins.jetbrains.com/plugin/index?xmlId=net.aivory.helper.hugo)

# Helper for Hugo

Work on your Hugo site in the IDE: content, front matter, themes, images, and deploy setup. One-time purchase, no subscription. Also a media gallery, quality checks, live preview, and one-click theme install. No AI.

![Helper for Hugo](docs/images/01-overview.png)

Helper for Hugo has no AI and no subscription. It works offline. The addon list falls back to a built-in list, and addon install needs Hugo and Git.

This repository takes issues only. It holds no source code. The plugin is a paid plugin from [AIVory](https://aivory.net).

## Install

1. Open **Settings > Plugins > Marketplace** in your IDE.
2. Search for **Helper for Hugo**.
3. Click **Install**, then restart the IDE.

You can also install it from the [Marketplace page](https://plugins.jetbrains.com/plugin/index?xmlId=net.aivory.helper.hugo).

Open a project that has a Hugo site, then open the tool windows **Hugo Navigator** (left), **Hugo Workspace** (bottom), and **Hugo Content** (right). A welcome balloon shows at the first start. Reopen it from **Help > Helper for Hugo: Welcome**. The tour is in **Help > Helper for Hugo: Tour**.

## What it does

The Helper adds three tool windows and a Preview tab in the editor.

| Window | Tab | What you do there |
|---|---|---|
| Hugo Navigator (left) | Content tree | Browse all sections and pages of the site |
| Hugo Workspace (bottom) | Media | Search the media files, copy a path or a Markdown image link, delete files |
| Hugo Workspace (bottom) | Addons | Search, one-click install, and uninstall themes, plugins, integrations, and starters |
| Hugo Workspace (bottom) | Quality | Run a quality audit with scores for SEO, accessibility, and performance |
| Hugo Workspace (bottom) | Deploy | Add a deploy target and write its config file (Netlify, Vercel, Cloudflare Pages, Firebase Hosting, GitHub Actions, GitLab CI, Bitbucket Pipelines, CircleCI, SSH and rsync, AWS S3) |
| Hugo Workspace (bottom) | Images | Set resize, quality, WebP, and responsive sizes. Open the image editor from Media (crop, rotate, flip, resize) |
| Hugo Content (right) | Content | Create a page from a template |
| Hugo Content (right) | Page Layout | Build a page layout |
| Hugo Content (right) | Front Matter | Edit the front matter of the open file in a form (YAML, TOML, JSON) |
| Editor | Preview | Open a content file in the Preview tab of the editor, with the Hugo dev server started for you |

The plugin also adds a Hugo Server run configuration, a file type for `hugo.toml`, `hugo.yaml`, `hugo.yml`, and `hugo.json`, and these entries in the Tools menu: New Content, Refresh Content, Build Site, Start Dev Server, Stop Dev Server, and Addon Manager.

## Screenshots

**Front Matter form**

![Front Matter form](docs/images/02-front-matter.png)

**Page Layout**

![Page Layout](docs/images/03-page-layout.png)

**Addons**

![Addons](docs/images/04-addons.png)

**Deploy**

![Deploy](docs/images/05-deploy.png)

**Images**

![Images](docs/images/06-images.png)

**Quality audit**

![Quality audit](docs/images/07-quality.png)

**Welcome at the first start**

![Welcome at the first start](docs/images/08-welcome.png)

**Live preview**

![Live preview](docs/images/09-preview.png)

## Price

- \$14.90 for an individual license, \$19.90 for an organization license
- One-time purchase, no subscription
- 50% off for universities and educational organizations, startups, and non-profits
- 40% off for former student license holders

## Feedback

We are a young plugin. Bug reports and ideas are welcome.

- Open an [issue](https://github.com/aivorynet/helper-for-hugo-jetbrains/issues) in this repository.
- Leave a [review](https://plugins.jetbrains.com/plugin/index?xmlId=net.aivory.helper.hugo) on the Marketplace.
- Write to support@aivory.net.

## Documentation

- [Tutorials](https://plugins.jetbrains.com/plugin/index?xmlId=net.aivory.helper.hugo): open the Tutorials tab on the Marketplace page

## Videos

Videos are not published yet.

## Kronk CMS Manager

Need every static site generator and AI features? See [Kronk CMS Manager](https://plugins.jetbrains.com/plugin/29886-kronk-cms-manager).

## License

The plugin is proprietary. The license terms are shown at purchase on the JetBrains Marketplace.

Helper for Hugo is an independent plugin and is not affiliated with the Hugo authors or JetBrains.
