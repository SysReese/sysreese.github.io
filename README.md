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
