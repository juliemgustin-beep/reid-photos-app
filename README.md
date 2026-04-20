# Reid's Photos

A tiny personal photo launcher for Reid's Google Photos destinations. The public frontend intentionally contains only safe route keys like `/go/gallery` and `/img/layla-lucy`; private Google Photos links and personal thumbnail files belong in Cloudflare Worker secrets and a private R2 bucket.

## What changed and why

The old static version had private Google Photos share URLs, album IDs, partner links, document/photo URLs, and local personal thumbnails directly in frontend files. If those files are pushed to a public GitHub repo, anyone can read the private links and download the image files from the repository.

The new structure keeps GitHub-safe code in the repo:

- `index.html` uses only Worker redirect paths such as `/go/gallery`, `/go/reids-license`, and `/go/layla-lucy`.
- `index.html` loads thumbnails from Worker image paths such as `/img/layla-lucy` and `/img/important-things`.
- `worker/src/index.js` maps public keys to environment variable names and private R2 object names, but does not contain real Google Photos URLs or image URLs.
- Private Google Photos URLs are stored as Cloudflare Worker secrets or local-only `.dev.vars` values.
- Personal thumbnail image files are stored in a private Cloudflare R2 bucket, not in Git.

Important: if private links or personal images were already committed and pushed to GitHub, deleting them in a later commit does not remove them from Git history. Rotate or regenerate exposed Google Photos share links if they were ever public.

## Safe to commit

These files are designed to be safe for a public repo:

- `index.html`
- `styles.css`
- `worker/src/index.js`
- `worker/wrangler.toml.example`
- `worker/.dev.vars.example`
- `.gitignore`
- `README.md`

## Do not commit

Never commit these files or data:

- `worker/wrangler.toml`
- `worker/.dev.vars`
- Real Google Photos share links, album links, partner links, photo IDs, or document links
- Personal images or documents such as `.jpg`, `.jpeg`, `.JPG`, `.png`, `.heic`, `.HEIC`
- Files with sensitive names such as license, passport, or insurance images

## Redirect routes

The frontend links to safe routes. The Worker translates those keys into secret environment variables and redirects only if the destination is an allowed `https://photos.google.com` URL.

Expected redirect secrets:

- `GO_GALLERY_URL` for `/go/gallery`
- `GO_ALL_ALBUMS_URL` for `/go/all-albums`
- `GO_INSURANCE_URL` for `/go/insurance`
- `GO_REIDS_LICENSE_URL` for `/go/reids-license`
- `GO_LIBRARY_CARD_URL` for `/go/library-card`
- `GO_LAYLA_LUCY_URL` for `/go/layla-lucy`
- `GO_IMPORTANT_THINGS_URL` for `/go/important-things`
- `GO_PIERSMAS_URL` for `/go/piersmas`
- `GO_DOOFUSES_URL` for `/go/doofuses`
- `GO_JULIES_PHOTOS_URL` for `/go/julies-photos`

Set production secrets with Wrangler:

```bash
cd worker
wrangler secret put GO_GALLERY_URL
wrangler secret put GO_ALL_ALBUMS_URL
wrangler secret put GO_INSURANCE_URL
wrangler secret put GO_REIDS_LICENSE_URL
wrangler secret put GO_LIBRARY_CARD_URL
wrangler secret put GO_LAYLA_LUCY_URL
wrangler secret put GO_IMPORTANT_THINGS_URL
wrangler secret put GO_PIERSMAS_URL
wrangler secret put GO_DOOFUSES_URL
wrangler secret put GO_JULIES_PHOTOS_URL
```

For local development only, copy `worker/.dev.vars.example` to `worker/.dev.vars` and put real values there. `worker/.dev.vars` is ignored by Git.

## Image routes and R2

The frontend loads thumbnails through Worker routes. The Worker fetches the matching object from the private R2 bucket bound as `PHOTOS_BUCKET` and serves it with `content-type`, `cache-control`, and `x-content-type-options: nosniff` headers.

Expected R2 bucket name:

- `reid-photos-private`

Expected R2 object names:

- `thumbnails/layla-lucy.jpg` for `/img/layla-lucy`
- `thumbnails/important-things.jpeg` for `/img/important-things`
- `thumbnails/piersmas.jpg` for `/img/piersmas`
- `thumbnails/doofuses.jpg` for `/img/doofuses`
- `thumbnails/julies-photos.jpg` for `/img/julies-photos`

Create the bucket and upload thumbnails:

```bash
wrangler r2 bucket create reid-photos-private
wrangler r2 object put reid-photos-private/thumbnails/layla-lucy.jpg --file /path/to/local/layla-lucy.jpg
wrangler r2 object put reid-photos-private/thumbnails/important-things.jpeg --file /path/to/local/important-things.jpeg
wrangler r2 object put reid-photos-private/thumbnails/piersmas.jpg --file /path/to/local/piersmas.jpg
wrangler r2 object put reid-photos-private/thumbnails/doofuses.jpg --file /path/to/local/doofuses.jpg
wrangler r2 object put reid-photos-private/thumbnails/julies-photos.jpg --file /path/to/local/julies-photos.jpg
```

## Local setup

```bash
cd worker
cp wrangler.toml.example wrangler.toml
cp .dev.vars.example .dev.vars
wrangler dev
```

Open `http://localhost:8787/health` to confirm the Worker is running. Test redirect routes by status code only so private URLs are not printed in terminal history.

## Add a new link or image

1. Add a safe key in `index.html`, for example `/go/family` or `/img/family`.
2. Add the redirect key to `REDIRECT_ENV_BY_KEY` in `worker/src/index.js` with a new env name such as `GO_FAMILY_URL`.
3. Add the image key to `IMAGE_OBJECT_BY_KEY` with a safe R2 object name such as `thumbnails/family.jpg`.
4. Add the real Google Photos URL as a Worker secret with `wrangler secret put GO_FAMILY_URL`.
5. Upload the thumbnail to R2 with `wrangler r2 object put`.

## Privacy caveat

This protects the public GitHub repo and client-side source from exposing private links and files. Anyone who knows the live site URL can still open the launcher, follow working redirects, and view or save images that the app displays.
