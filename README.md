# placeproto

## Specs and plans

Do not add or maintain specs or plans in this repository. Open or update a PR in [iriai-spec](https://github.com/danielATiriai/iriai-spec) for product decisions, design, or implementation plans, and link the spec PR from the implementation PR. [Imported decisions and plans](https://github.com/danielATiriai/iriai-spec/blob/main/placeproto/legacy-specs/README.md)

The PlaceProto landing page at https://placeproto.org introduces the protocol, identifies Iriai as its sponsor, and lets visitors contact the team. The build bundles the fonts and their licenses in `dist/fonts/`.

## The contact form

`site/index.html` holds the form and `site/site.js` the submit flow, the same as the useiriai.com waitlist (`landing-page/landing.js`): it posts to the Iriai Apps Script with `form=placeproto`, `ajax=1`, a time-to-submit field `t` and a hidden `website` honeypot, then shows a thanks state. Fields: `name` and `email` (required), `segment` (one of `company`, `developer`, `community-organization`, `neighborhood-organization`, `other`; required), `organization` and `message` (optional). The Apps Script needs a `placeproto` branch that writes a `PlaceProto` tab before it accepts these submissions; until Daniel redeploys it, the script rejects them and the form shows its error state.

## How the page is made

`build.mjs` copies `site/` into `dist/` and adds `fonts.css` plus the font files from the `@fontsource` packages. Nothing is templated.

## Commands

```bash
npm ci
npm run build        # dist/ from site/ and the font packages
npm run check        # Playwright + axe: the copy, type, icon, the contact form (open, validate, submit, close), layout at 390 and 1440, light and dark
npm run check-links  # every https link on the page answers 200
```

## Deploy

Railway service `placeproto-site` in project `placeproto`, built from `Dockerfile` (Node builds the page, Caddy serves it) and deployed from `main`. `placeproto.org` is a Cloudflare CNAME to the service; `www.placeproto.org` redirects to the apex, and `placeproto.com` redirects at Cloudflare. `/healthz` answers `ok`. A PR labelled `staging` is served at https://staging.placeproto.org. The **CI** workflow runs daily and fails if any outbound link stops resolving.
