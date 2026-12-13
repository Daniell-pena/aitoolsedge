# AIToolsEdge

Hands-on AI reviewer. Specific use cases. Cost per task. Honest about limits.

Site: https://aitoolsedge.com

Built with [Astro](https://astro.build/) and Tailwind CSS, starting from the [AstroWind](https://github.com/arthelokyo/astrowind) template (MIT).

## Run it

```bash
npm install
npm run dev
```

`npm run build` writes the static site to `dist/`.

## What is where

- `src/data/post/`: the articles, in Markdown
- `src/config.yaml`: site name, description and URLs
- `scripts/`: Python scripts for keyword research, article drafts, images and publishing. They read their keys from a local `.env` that is not in this repo.

## License

MIT. See [LICENSE.md](LICENSE.md).
