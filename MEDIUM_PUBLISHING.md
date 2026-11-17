# Publishing technical articles to Medium from GitHub Pages

This publishing source lives in **faheemkhaskheli9/faheemkhaskheli9** under `docs/`. The existing GitHub profile README remains unchanged.

## One-time activation (repository owner only)

1. Open **https://github.com/faheemkhaskheli9/faheemkhaskheli9/settings/pages** in Chrome on Android (enable **Desktop site** if needed).
2. In **Build and deployment**, set **Source: Deploy from a branch**.
3. Set **Branch: master**, **Folder: /docs**, then tap **Save**.
4. The site will be published at **https://faheemkhaskheli9.github.io/faheemkhaskheli9/** after GitHub builds it.

The connected GitHub integration cannot enable Pages itself. No additional server or scheduled job is required: GitHub automatically rebuilds the site when you commit new Markdown.

## Publish another article from Android

1. Open the GitHub repository and go to **docs/articles**.
2. Create a folder named for your article (lowercase-with-hyphens) with a file named **index.md**. Example: `docs/articles/why-agent-evaluation-matters/index.md`.
3. Begin with this YAML front matter:

```yaml
---
layout: default
title: "Why Agent Evaluation Matters"
description: "A concise description."
permalink: /articles/why-agent-evaluation-matters/
---
```

4. Add the full Markdown article: `# Title`, `## Section`, bold text, links, and fenced Python code.
5. Commit to **master**. GitHub Pages will rebuild the site. Add a link to the new article in `docs/index.md`.

The new article URL will be **https://faheemkhaskheli9.github.io/faheemkhaskheli9/articles/why-agent-evaluation-matters/**.

## Import the public article into Medium

1. Open **medium.com** in **Chrome**, not the Medium Android app; turn on **Desktop site** if necessary.
2. Select **Stories → Import a story**.
3. Paste the **GitHub Pages article URL** (not its Markdown GitHub URL).
4. Tap **Import**, open the created Medium draft, inspect code blocks and Sindhi/Urdu text, then publish.

**Important:** Medium import is best-effort. It may still alter `<pre><code>` formatting, so always inspect the preview. Imported Medium stories automatically link canonically to the source URL and are normally backdated to the original article date.

Importing creates a **new Medium story**, not an update to one already published. The existing AI-agent article is already on Medium, so **do not import this copy again** unless you intentionally want a duplicate. The Pages copy uses a canonical link to the already-published Medium article.

Official documentation:
- https://help.medium.com/hc/en-us/articles/214550207-Importing-a-post-to-Medium
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
