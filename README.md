# Locus — Nested Rectangle Diagrammer

A single self-contained static page (`public/index.html`) — no build step, no server,
no dependencies at runtime. That makes it a perfect fit for Cloudflare Pages.

## Deploy it — pick whichever is easiest for you

### Option A — Dashboard drag-and-drop (no CLI, no git, ~1 minute)
1. Go to the Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → **Upload assets**.
2. Give the project a name (e.g. `locus-diagrammer`).
3. Drag the `public` folder (or just `index.html`) onto the upload area.
4. Click **Deploy**. You'll get a `https://locus-diagrammer.pages.dev` URL immediately.

This is the fastest option and requires nothing installed locally.

### Option B — Wrangler CLI (repeatable, scriptable)
```bash
cd locus-diagrammer
npm install          # installs wrangler as a dev dependency
npx wrangler login   # one-time browser auth against your Cloudflare account
npm run deploy        # runs: wrangler pages deploy public --project-name=locus-diagrammer
```
Re-run `npm run deploy` any time you edit `public/index.html` to publish a new version.
Wrangler will also pick up `pages_build_output_dir` from `wrangler.toml` automatically,
so a plain `npx wrangler pages deploy` works too once the project exists.

### Option C — Git integration (auto-deploy on every push)
1. Push this folder to a GitHub or GitLab repo.
2. Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Select the repo. Framework preset: **None**. Build command: *(leave empty)*. Build output directory: `public`.
4. Deploy. Every future push to your production branch redeploys automatically; other branches get preview URLs.

## Notes specific to this app
- **HTTPS is required** for the "connect folder" / versioned-save features (the File System
  Access API only works in a secure context). Cloudflare Pages serves everything over HTTPS
  by default, so this works out of the box — it will *not* work if you just double-click
  `index.html` from disk (`file://` origin).
- The "connect folder" feature only works in Chromium browsers (Chrome, Edge). Other browsers
  fall back to a normal file download.
- The page loads one external script from a CDN (`html2canvas`, used only for the "save image"
  button) — no other network calls, no backend, no environment variables, nothing to configure.
- Custom domain: once deployed, add one under your Pages project → **Custom domains**.

## Local preview without deploying
```bash
npm install
npm run dev   # wrangler pages dev public — serves at http://localhost:8788
```
