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

Every "See open roles" button and team link picks it up.

## Publish on GitHub Pages

1. Put `index.html`, `assets/` and `share.png` at the root of the repository's `main` branch.
2. In the repository, open Settings, then Pages. Under "Build and deployment", choose "Deploy from a branch", branch `main`, folder `/ (root)`, and save.
3. After a minute the page is live at `https://<your-user>.github.io/<repository>/`.
