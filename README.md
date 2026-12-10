# Noryx Technologies — noryx.io

The marketing site. One source file, built into Hebrew and English.

## How it is put together

    src/index.html      the single authoring source: English copy, plus a Hebrew
                        dictionary keyed by the data-i18n attributes in the markup
    src/legal.mjs       the privacy, terms and accessibility pages
    build.mjs           reads the sources and writes both language builds
    noryx/              the build output that gets deployed (do not edit by hand)
      index.html        Hebrew, served at noryx.io
      en/index.html     English, served at noryx.io/en/
      assets/           images and video used by the pages
      demo/             the 3D viewer, a build of the demo app (see below)

Everything in `noryx/*.html` is generated. Edit `src/index.html` (or
`src/legal.mjs`), never the output. Only `data-i18n` text is translated by the
build; attributes such as placeholders are set in the page's own script.

Until 10.12.2026 English was at the root and Hebrew at /he/. The old /he/
addresses now redirect to their new place (`noryx/_redirects`).

## Build

    node build.mjs

That regenerates both languages, the legal pages, the sitemap, the robots file
and the redirect rules. It takes under a second and needs no dependencies —
plain Node, no npm install.

## Deploy

The site is hosted on **Cloudflare Pages**, project `noryx` (domains noryx.io,
www.noryx.io and noryx-efg.pages.dev). It has no git connection: each version
is uploaded directly from `noryx/`. The production branch is `main`.

    npx --yes wrangler@4 login          (once per machine; approve in the browser)
    npx --yes wrangler@4 pages deploy noryx --project-name noryx --branch main --commit-dirty=true

Deploy to production only with David's approval.

To roll back, open the Cloudflare dashboard, Workers & Pages, `noryx`,
Deployments, and choose "Rollback to this deployment" on the version you want.
The last version of the old English-first site is deployment 7df59370.

The Cloudflare Pages project `noryx-assets` serves assets.noryx.io and is
separate from this site.

Cloudflare Pages reads `noryx/_headers` (security headers) and
`noryx/_redirects`. The build still writes `noryx/vercel.json` so the same
output could run on Vercel, but Vercel no longer serves noryx.io.

## DNS and mail

The domain is registered at Namecheap, and its nameservers point at Cloudflare,
so the DNS records are managed in Cloudflare. The MX and DKIM records point at
Google Workspace and must not be touched — they carry the @noryx.io mail.
`dns-cutover.txt` holds the record values. It was written for an earlier move
to Namecheap DNS and Vercel, so use it for the mail values only.

## The 3D viewer at /demo/

`noryx/demo/` is a build of the demo app (`noryx-poc/`, branch
`website-viewer`) in viewer-only mode: the model, the services and their
quality levels, with no pitch text, no scores and no export. The services shown
in it are illustrative, not survey data, and the page says so.

To rebuild it, from `noryx-poc/` on that branch:

    npm install
    copy node_modules/three/examples/jsm/libs/draco/gltf/* into public/draco/
    VITE_VIEWER=1 npx vite build --base=/demo/ --outDir dist-viewer

In Git Bash, prefix the build with MSYS_NO_PATHCONV=1. Then replace
`noryx/demo/` with `dist-viewer/`.

## Services the site talks to

    Formspree   form submissions, form id xppwzrnk, delivered to zak@noryx.io
    GA4         page views and the generate_lead / click_whatsapp events
    OpenAI      conversion pixel, id YQqCtYoui9TaA8JqTLo5Yy
    Leaflet     map for marking the site area in the quote form, loaded from
                cdnjs only when the visitor opens the map (tiles from OSM)

None of the first three loads until the visitor answers the cookie banner. The
banner calls window.__noryxLoadTrackers, which is the only place the scripts
are injected; choosing "Essential only" loads nothing at all.

## What is deliberately not in this repository

The raw RTK drone photography (about 1.8 GB) and the field-workflow diagrams.
The frames the site actually uses are already processed into `noryx/assets`.
Keep the originals backed up somewhere else — see `.gitignore`.
