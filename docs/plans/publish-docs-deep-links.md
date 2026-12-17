# Plan: Publish docs deep links as real GitHub Pages routes

Tracking issue: https://github.com/joshuavandaalen/joshuavandaalen.github.io/issues/2

## Context and evidence
- Failed deploy job: https://github.com/joshuavandaalen/joshuavandaalen.github.io/actions/runs/44697542341/job/136167697771
- The live smoke test expected HTTP 200 from `/components/marquee` but got HTTP 404.
- The HAR shows GitHub Pages returned the docs `index.html` app shell, including `<div id="root">`; the referenced JS and CSS both returned HTTP 200.
- Therefore the client-side app shell and assets are healthy. The failure is that this route is absent as a real file in the Pages artifact, so GitHub Pages uses `404.html` and retains 404 status.
- `packages/retro-ui/src/components/Marquee/Marquee.tsx` is the component implementation, not a published URL. Do not change component behavior or weaken the HTTP-status check.

## Prerequisite
0. Fix `scripts/serve-static.mjs` so the fallback path returns HTTP 404 when it serves `404.html` (today it sends 200 at line 55). Without this, the local Pages-style check can pass for an unknown path or a missing route file. Keep serving the SPA shell body so the browser suite still exercises the fallback.

## Implementation plan
1. In `scripts/build-pages.mjs`, after copying docs output to `dist/`, generate directory index pages by copying the docs `index.html` app shell:
   - `/components/`
   - `/components/<slug>/` for every component slug, read from `apps/docs/src/content/catalog.tsx` so the route list is not duplicated by hand.
   - `/docs/installation/`, `/docs/theming/`, `/docs/accessibility/`, and `/docs/without-react/`.
2. Make `/docs/` a valid docs landing URL that redirects to the canonical `/docs/installation/` route. In `apps/docs/src/App.tsx`, normalize trailing slashes before the guide lookup (`guides[path]` currently matches only paths without a trailing slash, so `/docs/installation/` would render not-found) and handle both `/docs` and `/docs/` for the redirect. Implement the redirect as client-side navigation (replace, not an extra not-found page), and ensure the static `/docs/index.html` route is generated so the direct request itself returns 200.
3. Keep `dist/404.html` as the fallback for genuinely unknown paths and preserve `.nojekyll`.
4. Add artifact assertions for `/components/marquee/index.html`, the docs landing route, and a guide route. Keep the existing live verification status expectation strict and add smoke checks for the intended `/docs` and representative component/guide paths.
5. Verify the assembled artifact with the Pages-style static server and browser suite: direct requests for `/components/marquee` and `/docs` return 200; browser navigation renders Marquee and reaches the installation guide from `/docs`; unknown paths still use the existing fallback; quiz, retro, and Storybook remain unchanged.

## Acceptance criteria
- `/components/marquee` is served from a real static route file with HTTP 200, and the SPA renders the Marquee documentation.
- Every catalog component route and all four guide routes have static app-shell route files and work on direct navigation.
- `/docs` returns HTTP 200 and redirects within the app to `/docs/installation/`.
- Truly unknown paths still use `404.html`; the verifier does not accept a 404 as success.
- Existing non-docs deploy targets and their checks are unchanged.

## Scope note
This is a plan only. Implementation is deferred until the user asks for it.
