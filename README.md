# Pavenautics careers page

A single static "We're hiring" page. Plain HTML, CSS and JavaScript with no build step, so GitHub Pages can serve it as is.

## Files

- `index.html` is the whole page: markup, styles and scripts.
- `assets/` holds the Pavenautics logo (colour and white), the favicon and the home-screen icon.
- `share.png` is the picture shown when the link is shared.

## Before it goes live

Set the real addresses. In `index.html`, near the bottom, change these lines:

```js
const PORTAL_URL = 'https://example.com/careers';    // every "See open roles" button and the footer link
const ABOUT_URL = 'https://example.com/about';        // "About" in the top bar, the phone menu and the footer
const CONTACT_URL = 'https://example.com/contact';    // "Contact" in the same three places
```

## Hosting

Live at https://asadante.github.io/pavenautics-careers/

GitHub Pages serves this site from the `gh-pages` branch. After changing `main`, push the same commit to `gh-pages` (`git push origin main:gh-pages`), or switch the source to `main` in Settings, then Pages.
