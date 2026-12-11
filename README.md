# iamsainikhil.github.io

My old portfolio site. Built with Angular and Firebase, hosted on GitHub Pages.

## This repo is frozen

This is v1. It is still live at https://iamsainikhil.github.io/ as an archive. My current site is in the `portfolio` repo (Next.js, on Vercel) at iamsainikhil.com.

A couple of things not to do:

- Don't rename or delete this repo. The name is the URL.
- Don't rebuild this casually. GitHub Pages serves the built files committed at the repo root, and I patched them by hand when the apex domain moved to Vercel:
  - `index.html`: base href is `/` now (it used to point at iamsainikhil.com, which broke asset loading) and there is a `noindex` meta tag
  - `404.html`: redirects to `/` instead of iamsainikhil.com
  - `main.<hash>.js`: privacy policy link is relative (`/privacy-policy`)
  - `package.json`: `build-github` uses `--base-href "/"`

`src/index.html` already has `<base href="/" />`, so if I ever rebuild, I should use the normal prod build or `build-github` as set above. Never an absolute apex base href. And check `404.html` still redirects to `/` afterwards.
