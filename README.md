# The Root Den

<img src="public/sysreese-bear.png" alt="SysReese’s 8-bit bear avatar" width="112" />

Security write-ups from an 8-bit bear with root privileges. If it holds up, you built it right.

[Read The Root Den](https://sysreese.github.io/) · [RSS feed](https://sysreese.github.io/rss.xml)

## Write a post

Create a Markdown or MDX file in `src/content/blog/`. Its filename becomes the post’s address. Start with this front matter.

```yaml
---
title: "Your post title"
description: "A short summary for the blog index and RSS."
pubDate: 2026-12-07
---
```

Edit the homepage in `src/pages/index.astro` and the shared bio in `src/consts.ts`.

## Preview and publish

```sh
npm ci
npm run dev
```

Push to `main` to publish. GitHub Actions builds the site and deploys it to GitHub Pages.

## Visitor statistics

GoatCounter collects visit estimates on the live site when the GitHub Actions repository variable `GOATCOUNTER_SITE` contains the dashboard subdomain. For example, enter `your-account` for `https://your-account.goatcounter.com/`. A deployment applies changes to the variable.

Keep the dashboard restricted to signed-in users. Exclude your visits in GoatCounter under **Settings → Tracking → Ignore IPs**. The browser exclusion in the GoatCounter guide also works when your public IP changes. [GoatCounter exclusion guide](https://www.goatcounter.com/help/skip-dev)
