# Moyi Web

> The website for **Moyi**, a private daily gratitude journal for two people. A fast, accessible static site built with Astro.

🌐 **Live:** [getmoyi.app](https://getmoyi.app)

<!-- TODO (Daniel): record a short GIF scrolling the home page (the scroll-driven "evening" scene) and save it as docs/demo.gif -->
<!-- ![Home page](docs/demo.gif) -->

## Highlights

- **Scroll-driven story:** the home page plays as one pinned scene, and falls back to still frames for reduced motion or no JavaScript.
- **Performance budget:** the build fails if the home page goes over 150 KB.
- **Security headers** checked on every route in CI.
- **App links:** email verification, password reset and invite links that open the app (`.well-known` files included).

## Tech stack

Astro · TypeScript · Vitest · Cloudflare Pages

## Develop

Requires Node 22 (see `.node-version`).

```bash
npm ci
npm run dev       # local dev server
npm test          # build + tests
```

Checks, motion, design tokens and store setup: [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md). App links: [docs/link-pages.md](docs/link-pages.md).

## Related

[moyi-app](https://github.com/Ayodeji97/moyi-app) (Android + iOS) · [moyi-backend](https://github.com/Ayodeji97/moyi-backend) (API)

Built by [Daniel Ogunleye](https://www.linkedin.com/in/daniel-ayodeji/).
