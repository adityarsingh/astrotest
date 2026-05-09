# ARS. Portfolio — Astro Site

Personal portfolio for **Aditya Raj Singh**, rebuilt with Astro for maximum performance, clean architecture, and full ownership of the stack.

## Stack

- **Framework**: [Astro](https://astro.build) 4.x — islands architecture, zero JS by default
- **Styling**: Scoped CSS + CSS custom properties — no CSS framework
- **Content**: Astro Content Collections (Markdown) — type-safe blog posts
- **Fonts**: Fraunces (display) + Plus Jakarta Sans (body) + DM Mono (labels) via Google Fonts
- **Deploy**: Any static host — Vercel, Netlify, Cloudflare Pages, GitHub Pages

## Getting Started

```bash
# 1. Install dependencies
npm install

# 2. Start dev server (localhost:4321)
npm run dev

# 3. Build for production
npm run build

# 4. Preview production build locally
npm run preview
```

## Project Structure

```
src/
├── content/
│   ├── config.ts          # Content collection schemas
│   └── blog/              # Blog post Markdown files
│       ├── paying-bills.md
│       ├── nologs.md
│       └── scalable-systems.md
├── layouts/
│   └── Layout.astro       # Base layout (nav + footer + meta)
├── pages/
│   ├── index.astro        # Homepage
│   ├── blog/
│   │   ├── index.astro    # Blog listing
│   │   └── [...slug].astro # Individual post
│   └── photo-book/
│       └── index.astro    # Photo book (coming soon)
└── styles/
    └── global.css         # Design tokens + global styles
```

## Adding Blog Posts

Create a new `.md` file in `src/content/blog/`:

```md
---
title: "Your Post Title"
date: 2026-05-09
description: "A one-line summary of the post."
tags: ["tag1", "tag2"]
---

Your post content here in Markdown.
```

The slug is automatically derived from the filename.

## Customization

All design tokens are in `src/styles/global.css` under `:root`. Key values:

| Token | Value | Purpose |
|---|---|---|
| `--bg` | `#09080B` | Page background |
| `--accent` | `#C8A96E` | Gold accent color |
| `--font-display` | Fraunces | Headings |
| `--font-body` | Plus Jakarta Sans | Body text |
| `--font-mono` | DM Mono | Labels, metadata |

## Deployment (Vercel)

```bash
npm i -g vercel
vercel --prod
```

For a custom domain, point your DNS to Vercel and configure `adityarsingh.in` in the Vercel dashboard.

## Deployment (Cloudflare Pages)

1. Push to GitHub
2. Connect repo in Cloudflare Pages
3. Build command: `npm run build`
4. Output directory: `dist`

---

Built with ♥ using [Astro](https://astro.build)
