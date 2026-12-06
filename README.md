# Lametayel Insurance

Responsive Hebrew insurance website built with React and Vite. The purchase page can embed the new hosted wizard or use the legacy same-origin integration.

The app also includes a local information center at `/info` with the guides, policy summaries, customer-service information, company pages, terms, and accessibility content migrated from the legacy site.

## Local development

```bash
npm install
npm run dev
```

In development, `/buy/step1` embeds `https://ins-wiz.lametayel.co.il/`. Set `VITE_HOSTED_PURCHASE_WIZARD=false` to test the legacy wizard, which Vite proxies to `https://insurance.lametayel.co.il`.

## Vercel deployment

1. Import this repository into Vercel.
2. Keep the project root as the Root Directory.
3. Vercel reads `vercel.json`, runs `npm run build:vercel`, and publishes `dist/client`.
4. The `api/legacy.js` serverless function proxies the legacy wizard, assets, cookies, POST bodies, and redirects through the deployment domain.

Vercel builds use the hosted wizard by default. To switch a deployment back to the legacy wizard, set `VITE_HOSTED_PURCHASE_WIZARD=false` for its environment and redeploy. The variable is read at build time.

The hosted wizard must report its content height for single-page scrolling. In the wizard app, observe the natural, unconstrained height of its content wrapper with `ResizeObserver` and send `{ type: "lametayel:wizard:height", height: Math.ceil(contentHeight) }` on mount, whenever the height changes, and in reply to `{ type: "lametayel:wizard:request-height" }`. The measured wrapper should include its own padding and avoid viewport-based minimum heights so the frame can shrink on shorter steps. Validate that requests come from `window.parent` and an approved site origin, then use that exact origin when posting the response. Send only the height. Until a valid report arrives, the frame uses its existing height and remains scrollable.

## Verification

```bash
npm run build:vercel
npm run test:sites
```
