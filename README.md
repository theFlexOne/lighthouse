# Lighthouse

Lighthouse is a browser extension built with [WXT](https://wxt.dev/), React,
TypeScript, and Tailwind CSS.

## Development

Install the project dependencies:

```bash
npm install
```

Start a development build for Chrome or Chromium:

```bash
npm run dev
```

Then open `chrome://extensions`, enable **Developer mode**, select **Load
unpacked**, and choose `.output/chrome-mv3-dev`. WXT watches the source files
and rebuilds the extension as you make changes. Reload the extension from the
extensions page when the browser does not refresh it automatically.

For Firefox development, run:

```bash
npm run dev:firefox
```

## Project structure

- `entrypoints/popup/` contains the extension popup React app.
- `entrypoints/background.ts` contains the background service worker.
- `entrypoints/content.ts` contains the content script injected into matching
  pages.
- `public/` contains extension icons and static assets.
- `wxt.config.ts` contains WXT configuration.

## Checks and production builds

```bash
npm run compile        # Type-check without emitting files
npm run build          # Create a production Chrome/Chromium build
npm run build:firefox  # Create a production Firefox build
npm run zip            # Package the Chrome/Chromium build
npm run zip:firefox    # Package the Firefox build
```

This project does not currently define automated test or lint scripts.
