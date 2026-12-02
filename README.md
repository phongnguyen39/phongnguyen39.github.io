# phongnguyendev.com

Personal site and project/blog notes, built with [Astro](https://astro.build) and deployed to [Netlify](https://netlify.com).

## Structure

```text
/
├── public/               static assets served as-is (images, favicon, CNAME)
├── src/
│   ├── components/       SiteHeader, etc.
│   ├── content/blog/     blog posts (Markdown + frontmatter)
│   ├── layouts/          BaseLayout
│   ├── pages/            index, projects, blog/index, blog/[...slug]
│   └── styles/           global.css
└── legacy/                archived pre-rebuild static site (not deployed)
```

## Commands

| Command           | Action                                      |
| :----------------- | :------------------------------------------- |
| `npm install`      | Install dependencies                          |
| `npm run dev`       | Start local dev server at `localhost:4321`    |
| `npm run build`     | Build the production site to `./dist/`        |
| `npm run preview`   | Preview the build locally                     |

## Deploying

Netlify is connected to this repo and auto-deploys on every push to `master`. Build settings (`npm run build`, publish `dist`, Node 22) are pinned in [`netlify.toml`](./netlify.toml) so they don't depend on the dashboard config.
