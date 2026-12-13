# xchtip.app (GitHub Pages deploy)

Static build of the xchtip.app tip-widget builder, served by GitHub Pages.

- Source: `C:\Users\micha\workspace\dig_network\dig_ecosystem\modules\dapps\xchtip.app`
  (Vite + React SPA; originally deployed to S3/CloudFront by `.github/workflows/deploy.yml`).
- `404.html` is a copy of `index.html` so client-side routes (`/jar/...`, `/embed-preview`) load the SPA.

## Not available on this host

The AWS-only pieces are gone: the CloudFront function (`/embed.txt`), the `/og` image Lambda,
the `/jar/*` meta-injection Lambda, and the link shortener API. Earlier builds were made without
`XCHTIP_WC_PROJECT_ID`, so `embed/xch-tip.js` still contains the projectId placeholder and the
embed needs `data-wc-project-id` on the host page.

## Update

```
cd <source>
npm ci && XCHTIP_WC_PROJECT_ID=<id> npm run build
# copy dist/* here (keep CNAME, .nojekyll, README.md), cp index.html 404.html
git add -A && git commit -m "Update build" && git push
```
