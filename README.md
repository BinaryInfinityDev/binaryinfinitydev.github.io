# binaryinfinity.dev

Website for Binary Infinity Development, built with [Astro](https://astro.build) and deployed to GitHub Pages.

## Develop

```sh
npm install
npm run dev      # http://localhost:4321
npm run build    # output in dist/
```

## Content

- Projects: add one Markdown file per project in `src/content/projects/` (see `example-project.md` for the fields).
- Business details (name, tagline, public email, GitHub link): `src/site.ts`. Use business addresses only.
- Logo and icons: `public/brand/` (wordmarks, marks, social image) and `public/` (favicons, app icons). Source kit and brand colors live with the logo files.

## Deploy

Pushes to `master` build and deploy via `.github/workflows/deploy.yml`.

One-time setup:
1. Repo **Settings → Pages → Source**: choose **GitHub Actions**.
2. **Settings → Pages → Custom domain**: `binaryinfinity.dev` (also in `public/CNAME`), then tick **Enforce HTTPS**.
3. DNS at the registrar: apex `A` records to GitHub Pages (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`), optional `AAAA` records, and `www` as a `CNAME` to `binaryinfinitydev.github.io`. If the domain already serves the old page, DNS is likely set up already.
4. Recommended: verify the domain for the org (**Org settings → Pages → Add a domain**) to prevent takeover.
