# Ijlal Hackathon

Umbrella landing page for two crypto-tooling hackathon projects.

## What's here

A single static `index.html` (TailwindCSS via CDN, no build step) that introduces the two projects and links to their repos.

- **[Crypto Agility Copilot](https://github.com/unchuchu/CRYPTOAGILITY)** — finds hardcoded crypto decisions in your code and opens a real draft PR with a provider-based migration plan.
- **[Research-to-Scan Crypto](https://github.com/unchuchu/research-to-scan-crypto)** — turns research papers and CVE advisories into executable scanner rules.

## Run locally

```bash
# No build step needed.
python3 -m http.server 8000
# or
npx serve .
```

Open http://localhost:8000.

## Deploy

Any static host works — GitHub Pages, Vercel, Netlify, Cloudflare Pages, even a raw S3 bucket.

**GitHub Pages quickstart:**

1. Push this repo to GitHub
2. Settings → Pages → Source: `main` branch, `/` (root)
3. Page is live at `https://unchuchu.github.io/ijlal-hackathon/`

The buttons on the page currently link to the GitHub repos. Once the two projects are deployed (Vercel/Netlify/etc.), update the `href` values in `index.html` to point to the live demo URLs instead.
