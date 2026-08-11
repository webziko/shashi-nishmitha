# Shashi & Nishmitha — Digital Wedding Invitation

A mobile-only invitation page. Tap the envelope, the animation plays, and at ~7s the
golden light grows out of the video and becomes the invitation.

## Files

```
index.html                    the whole site (HTML + CSS + JS in one file)
assets/envelope.mp4           the envelope opening animation
assets/envelope-poster.jpg    first frame, shown before the video plays
assets/share.jpg              1200x630 WhatsApp / social link preview
```

## Deploy on Vercel

1. Push this folder to `github.com/webziko/shashi-nishmitha`
2. On vercel.com → **Add New… → Project** → import the repo
3. Framework preset: **Other**. Leave build command and output directory empty —
   it is a static site, Vercel serves `index.html` from the root.
4. Deploy.

## After deploying — set the real domain

The link preview URLs must be absolute, so the domain is written into the file.
If your Vercel domain is **not** `shashi-nishmitha.vercel.app`, search `index.html`
for that string and replace every occurrence. It appears in:

- the `<link rel="canonical">` and `og:` / `twitter:` tags in `<head>`
- `CONFIG.siteUrl` in the script at the bottom

## Things still to fill in

`CONFIG` at the bottom of `index.html`:

| Key | Status |
|---|---|
| `countdownTo` | placeholder 9:00 AM — set the real muhurtham time |
| `weddingTime` | empty (row stays hidden) — fill in when known |
| `mapWedding` | name search — replace with the link behind the Wedding QR code |
| `mapReception` | ✅ done |
| `siteUrl` | set to `shashi-nishmitha.vercel.app` — change if the domain differs |

## Note on WhatsApp previews

WhatsApp caches link previews hard. If you share the link before the site is live,
or before the domain in the `og:` tags is correct, it will keep showing the wrong
preview for a long time. Get the domain right **first**, then share.

## Run locally

```
npx serve -l 4321 .
```
