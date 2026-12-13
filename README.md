# RIAD CLOUD — Website Starter

This is a mobile-friendly static website prototype for RIAD CLOUD.

## Included
- English public homepage
- Services and pricing sections
- Customer portal preview
- Admin overview preview

## Important security note
The login fields are disabled. The customer and admin pages are UI previews only.
There is no real authentication, database, billing, VPS provisioning, or network control.
Do not add real passwords, customer data, API keys, or private information.

## Deploy from Android
1. Sign in to GitHub in Chrome and create a new repository named `riad-cloud`.
2. Upload `index.html` to the repository root.
3. In Cloudflare, open Workers & Pages and create a Pages project connected to that GitHub repository.
4. Choose the `main` branch. For this plain HTML site, leave the build command blank and set the output directory to `/` (or use the repository root if prompted).
5. Deploy. Cloudflare will provide a `*.pages.dev` preview address.

Cloudflare's current documentation recommends Workers for new static/full-stack projects, while Pages still supports Git-connected static deployments. Review the dashboard's current setup flow before confirming.
