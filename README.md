# RentoOwn Blog

Astro static website with a product homepage embed and a Pages CMS editorial dashboard.

## Routes
- `/` embeds https://rentoown.win/mie in an iframe.
- `/blog/` lists published articles.
- `/blog/[slug]/` renders individual articles.

## Deploy to Cloudflare Pages
- Framework preset: Astro
- Build command: `npm run build`
- Build output directory: `dist`

## Editorial dashboard
Open https://app.pagescms.org and sign in with GitHub. Select this repository. The `.pages.yml` file configures the article collection. Article Markdown files live in `src/content/blog`; changes committed to the default branch trigger a Cloudflare Pages build.

## Important iframe limitation
The homepage iframe works only if rentoown.win permits embedding from this site's domain. If blocked by Content-Security-Policy `frame-ancestors` or `X-Frame-Options`, the owner of rentoown.win must allow the new domain. This project does not bypass those restrictions.

## Content note
The starter article is generic guidance. Verify all product fees, eligibility requirements, terms and ownership details against the provider's current official terms before publishing factual claims.