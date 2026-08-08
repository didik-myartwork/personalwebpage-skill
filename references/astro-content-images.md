# Astro Content and Images

Use this reference when creating profile data, portfolio projects, articles, or image-based posts.

## Content model

Use Astro Content Collections for repeated, structured content such as projects and posts. Define a schema so missing titles, dates, slugs, or image metadata fail during development/build instead of silently producing broken pages.

Official references:

- [Astro: Content Collections](https://docs.astro.build/en/guides/content-collections/)
- [Astro: Markdown](https://docs.astro.build/en/guides/markdown-content/)
- [Astro: Images](https://docs.astro.build/en/guides/images/)
- [Astro: Image and Assets API](https://docs.astro.build/en/reference/modules/astro-assets/)

Prefer this content layout:

```text
src/content/
├── profile/
│   └── main.json
├── projects/
│   └── project-slug.md
└── posts/
    └── post-slug/
        ├── index.md
        └── cover.webp
```

## Image posts

Store a post's cover beside its content entry and reference it with a relative path in frontmatter:

```md
---
title: "Sample visual project"
description: "Fictional project description. Edit before publishing."
cover: "./cover.webp"
coverAlt: "A sample composition showing the project's visual direction."
pubDate: 2026-08-06
draft: true
---

Post body goes here.
```

Validate image fields in `src/content.config.ts` using Astro's content schema image helper, then pass the resolved image to `astro:assets`'s `<Image />` component. Require meaningful alt text; use an empty alt only when the image is purely decorative.

For local images in `src/`, Astro can infer metadata and process them during the build. Images in `public/` are served as-is, so use explicit dimensions when rendering them. Use `public/` for files that must keep a stable public path, such as favicons or unprocessed downloads.

## Image safety and quality

- Do not use unlicensed stock images or imply that placeholder images belong to the user.
- Use local placeholder artwork, simple CSS compositions, or clearly labeled sample media for dummy pages.
- Keep `alt`, aspect ratio, width, and height intentional to reduce layout shift and improve accessibility.
- If using remote images, restrict allowed domains/patterns and verify licensing; do not allow arbitrary user-provided URLs.
- When using a Cloudflare adapter or runtime that does not support Astro's default Sharp processing, follow Astro's image-service guidance and choose an appropriate passthrough or external image service. Do not claim image transformations occurred unless the build/runtime confirms them.

## CMS boundary

Astro content files are the default lightweight CMS for this skill. They are edited through the repository and deployed by GitHub-connected Cloudflare Pages. Add Sveltia CMS or another editor only when a browser-based editing UI is explicitly required; keep the same content schema so the CMS remains an authoring layer rather than becoming the page's rendering architecture.
