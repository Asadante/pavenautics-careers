# Pavenautics careers page

A single static "We're hiring" page. Plain HTML, CSS and JavaScript with no build step, so GitHub Pages can serve it as is.

## Files

- `index.html` is the whole page: markup, styles and scripts.
- `assets/` holds the Pavenautics logo (colour and white), the favicon and the home-screen icon.
- `share.png` is the picture shown when the link is shared.

## Before it goes live

Set the careers portal address. In `index.html`, near the bottom, change this one line:

```js
const PORTAL_URL = 'https://example.com/careers';
```

Every "See open roles" button and the footer link pick it up.

## Hosting

Live at https://asadante.github.io/pavenautics-careers/

GitHub Pages serves this site from the `gh-pages` branch. After changing `main`, push the same commit to `gh-pages` (`git push origin main:gh-pages`), or switch the source to `main` in Settings, then Pages.
