# Jim Maassen CV - Cloudflare Workers

Separate CV website intended for `cv.jimmaassen.com`. Existing website is untouched.

## Local preview
Install Node.js 22+, then run:
```bash
npm install
npm run dev
```

## Deploy manually
```bash
npx wrangler login
npm run deploy
```

## GitHub deployment
Create a new repository and push these files to `main`. In GitHub repository Settings > Secrets and variables > Actions, add `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`. The workflow deploys on push.

## Domain
After first deployment, open Cloudflare dashboard > Workers & Pages > jim-maassen-cv > Settings > Domains & Routes > Add > Custom Domain and enter `cv.jimmaassen.com`. The domain must be in a zone managed by your Cloudflare account. Do not modify the existing apex or www records.

## Content notes
Career summaries are based on the existing public website; dates and certifications are intentionally omitted until verified. Resume button links to existing resume.jimmaassen.nl. Project section is a personal homelab overview, not a claim of customer project delivery.
