# RIXI Website

Static website package for the RIXI platform.

## Files

- `index.html`: main website page.
- `.nojekyll`: tells GitHub Pages to serve files as-is.
- `netlify.toml`: optional Netlify configuration for static hosting.

## Languages

The site includes an `EN / ES` toggle in the top navigation. English is the
default source version; Spanish is applied in the browser from the translation
dictionary inside `index.html`.

## Deploy

This repository can be published with GitHub Pages or connected to Netlify.

For GitHub Pages, publish from the repository root on the `main` branch.

For Netlify, connect the repository and use:

- Build command: leave empty
- Publish directory: `.`

## Netlify Password Protection

This package includes a Netlify Edge Function that protects every page with
basic browser authentication.

Set these environment variables in Netlify before deploying:

- `RIXI_BASIC_AUTH_USER`
- `RIXI_BASIC_AUTH_PASSWORD`

Use an ASCII password. Do not commit real passwords to this repository.
