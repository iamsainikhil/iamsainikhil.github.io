# iamsainikhil.github.io
New updated version of my portfolio website built with ❤ using Angular, Google Firebase, Cloud Firestore, and hosted on Github Pages.

## Archive status (v1, frozen)

This repo is the **frozen Angular v1 portfolio**, kept live at
<https://iamsainikhil.github.io/> purely as an archive. The current
portfolio lives in the `iamsainikhil.com` repo (Next.js on Vercel).

> **Do not rename or delete this repo** — the repo name is the URL.
> **Do not rebuild casually.** The files served by GitHub Pages are the
> built artifacts committed at the repo root, and they carry hand-applied
> archive fixes:
>
> - `index.html`: `<base href="/">` (was `https://iamsainikhil.com/`, which
>   broke asset loading once the apex domain moved to Vercel) plus
>   `<meta name="robots" content="noindex" />`.
> - `404.html`: SPA redirect target changed to `/` (same reason).
> - `main.<hash>.js`: the privacy-policy link changed from the absolute
>   apex URL to the relative `/privacy-policy`.
> - `package.json`: `build-github` now uses `--base-href "/"`.
>
> `src/index.html` already used `<base href="/" />`, so any future rebuild
> must use the plain production build (or `build-github`) — never an
> absolute apex base-href — and re-check `404.html` afterwards.
