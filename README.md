# Coastal Crawlspaces website

Static site for coastalcrawlspaces.net, hosted on Cloudflare Workers.

- `site/` is what goes live. Edit `site/index.html` and `site/css/style.css` directly; there is no build step.
- `photos/` holds the original job photos. The web-sized versions are in `site/img/`.
- `wrangler.jsonc` tells Cloudflare what to serve and on which domains.

Every push to `main` deploys the live site. A push to any other branch makes a preview.

If you change a price, phone number or FAQ answer, change it in the page text and in the JSON-LD block at the top of `site/index.html`, so Google and AI assistants see the same thing.
