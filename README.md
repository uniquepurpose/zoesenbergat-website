# zoesenbergat-website

Static one-page website for www.zoesenberg.at.

## Site

- `index.html` contains the HTML, CSS, fonts, and optimized JPG background.
- No build step or external assets are required.
- The visible page copy is German.
- The waste calendar (`#muellkalender-2027`) is static HTML with all 2027 collection dates for Weinitzen; its sources are linked in the section footer.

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

## Legal and privacy

The footer contains the Impressum/Offenlegung and a Datenschutzerklärung dated 2027-01-01. The privacy notice assumes the default Cloudflare setup without optionally enabled Web Analytics, Bot Fight Mode, Logpush, Load Balancing, Waiting Room, or custom rate-limiting products. Update it before enabling additional services or adding forms, tracking, or external assets.

The Impressum is limited to the name and Wohnort for a private, noncommercial small website. The privacy notice includes christoph@holas.net as the contact required by Art. 13 GDPR; no street address or phone number is published. Recheck the disclosure requirements if the site becomes commercial or editorial. Ensure the Cloudflare Data Processing Addendum is accepted in the Cloudflare account. The page intentionally contains no invented restaurant or event data. The waste collection dates are static content taken from the CITIES calendar for Weinitzen (https://citiesapps.com/cities/weinitzen/waste-calendars/69c654096067ea856789da37) and the official Umweltkalender 2027 of the Gemeinde Weinitzen (https://www.weinitzen.gv.at/fileadmin/user_upload/Umweltkalender_2027.pdf). Replace them when the municipality publishes a new calendar.

## Fonts

Lato and DM Serif Display are embedded under the SIL Open Font License 1.1. Copyright notices and the full license are in `FONT-LICENSES.txt`.
