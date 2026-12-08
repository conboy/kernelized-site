# kernelized.ai

Static marketing site for kernelized.ai, an AI and GPU compute consulting firm in Toronto.

- `index.html`: the whole site. Plain HTML and CSS, no build step.
- `404.html`: not-found page (GitHub Pages, Netlify and Cloudflare Pages pick it up automatically).
- `robots.txt`

## Run locally

    python3 -m http.server 8000

## Deploy

Deployed through Vercel's GitHub integration: pull requests get preview deploys, and merging to `main` publishes to production.

## Things to update by hand

- Deadline copy for the AI Compute Access Fund switches automatically on Dec 18 and Jan 5 (Toronto time) via `data-dec18` / `data-jan5` attributes and the script at the bottom of `index.html`. Hardcode the new copy once the call closes, or update it for the next call.
- Prices marked `<!-- GUESS -->` in the packages section were placeholders and need confirming.
