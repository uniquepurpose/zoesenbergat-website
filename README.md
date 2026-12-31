# zoesenbergat-website

Static one-page website for www.zoesenberg.at.

## Site

- `index.html` contains the HTML, CSS, fonts, and optimized JPG background.
- No build step or external assets are required.
- The visible page copy is German.

## Publish with Cloudflare

Publish the repository root as static assets. Cloudflare currently recommends Workers Static Assets for new static HTML sites. Cloudflare Pages also works.

For Cloudflare Pages, use:

- Production branch: `main`
- Framework preset: None
- Build command: `exit 0`, or leave it blank
- Build output directory: repository root (`/`)

Documentation:

- [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/)
- [Cloudflare Pages build configuration](https://developers.cloudflare.com/pages/configuration/build-configuration/)
- [Cloudflare Pages static HTML guide](https://developers.cloudflare.com/pages/framework-guides/deploy-anything/)

## Before going live

Add the Datenschutz content required for the chosen Cloudflare setup. The Impressum is limited to the name and Wohnort for a private, noncommercial small website; no email address, phone number, or street address is published. Recheck the disclosure requirements if the site becomes commercial or editorial. The page intentionally contains no invented weather, restaurant, or event data.

## Fonts

Lato and DM Serif Display are embedded under the SIL Open Font License 1.1. Copyright notices and the full license are in `FONT-LICENSES.txt`.
