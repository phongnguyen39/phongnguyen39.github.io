# phongnguyendev.com

Personal site and project/blog notes, built with [Astro](https://astro.build) and deployed to GitHub Pages via GitHub Actions.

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

Pushing to `master` runs `.github/workflows/deploy.yml`, which builds the site and publishes it to GitHub Pages. The repo's **Settings → Pages → Build and deployment → Source** must be set to **GitHub Actions**.
