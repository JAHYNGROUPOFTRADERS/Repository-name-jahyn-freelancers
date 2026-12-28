# JAHYN FREELANCERS Website

Official website of JAHYN FREELANCERS — websites, AI automation and connected lead systems for local businesses and startups.

Live: https://jahyn-freelancers.techtitans105.workers.dev/

## Structure

- `public/index.html` — complete standalone website (HTML, CSS, JS in one file, no build step)
- `public/robots.txt`, `public/sitemap.xml` — SEO basics
- `wrangler.toml` — Cloudflare Workers static assets config

## Deploy

```bash
npx wrangler deploy
```

Requires Cloudflare login (`npx wrangler login`) with access to the `jahyn-freelancers` Worker.

## Contact

- Email: yathartha105@gmail.com
- Book a free 30-min consultation: https://calendly.com/yathartha105/30min
- GitHub: https://github.com/JAHYNGROUPOFTRADERS

Deployed via Cloudflare Workers Builds from this repository (branch: main).
