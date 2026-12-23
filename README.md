# Misskey 9000 introduction

Japanese introduction website for Misskey 9000 (9k), built with Astro and served by Cloudflare Workers Static Assets at https://mk9k.a9z.dev/.

## Development

Use Node.js 24+ and pnpm 11.17.0.

```sh
pnpm install --frozen-lockfile
pnpm dev
pnpm build
pnpm preview
```

The production output is `dist/`. The source is a purely static site with no runtime JavaScript, backend, database, analytics code or external font requests. Cloudflare may inject its account-configured Insights beacon into public browser responses; validation records that platform script separately.

## Deployment

`wrangler.jsonc` is the source of truth. The Worker name is `misskey-9k-site`; its only custom domain is `mk9k.a9z.dev`. Authenticate with an already authorized Cloudflare account, then run `pnpm deploy`. No credentials belong in this repository. Do not change other Workers, DNS records or Misskey production worktrees.

Git-based automatic deployment: Cloudflare Workers Builds is configured for this Worker (production branch `main`, build `pnpm run build`, deploy `npx wrangler deploy`; Previews are enabled with `npx wrangler preview`). Pushing to `main` deploys; pushes to other branches create Previews. These settings live in Cloudflare (Settings → Builds), not in `wrangler.jsonc`.

## Content and evidence

Content checked on 2026-12-23 against the public `tamaina/misskey-a` repository and public release metadata:

- Latest public release: [9000.0.1](https://github.com/tamaina/misskey-a/releases/tag/9000.0.1), tag commit `e93e70574432e5ae5e985043c53ce606501112c3`. The first stable release 9000.0.0 was published on 2026-12-23 from beta.28.
- Released feature claims: [9000.0.1 CHANGELOG](https://github.com/tamaina/misskey-a/blob/9000.0.1/CHANGELOG.md) (9000.0.0 stable plus the 9000.0.1 MCP `tools/list` cacheScope/ttlMs fix). Covers MCP/OAuth・CIMD (including per-permission tool splitting #246, token-usage reduction #252, notification/chat subscriptions #222, self-event exclusion #215, subscription limit fix #239), ActivityPub Ed25519 signing (#16/#18/#19/#197) and IPv6 HTTP proxy, reauthentication & session/token-expiry redesign (#188) and recovery-code fix (#146), remote avatar decorations (#191), PWA share & deck clip column (#17/#162), sensitive media auto-rehide (#377), default Mi9k branding (#231), upstream 2026.10.0–develop follow-ups (#363), lightweight startup (`node scripts/start.mjs`), and foundation architecture (feature structure, oRPC/Valibot, VVI with legacy LocaleInliner/frontend-builder removal #258).
- Runtime requirements in 9000.0.1: Node.js v22 support ended; minimum Node.js 24.24.0 / 26.15.1; dev environment Node.js 26.15.1 / pnpm 12.28.0; Docker base `26.15.1-trixie`.
- Unmerged functionality is described separately; Mahjong (#318), Fukushu (#313), channel federation (#136), and billing/wallet/P2P (#64/#81/#126) are not advertised as shipped in 9000.0.1. OIDC login remains unhooked foundation (#109/#121/#131/#135), and Conditional Mediation is opt-in experimental and off by default (#99). MCP is disabled by default; the page states its configuration, proxy and permission requirements.
- `public/images/oauth-permission-selection.png` is copied from the tagged public repository's `docs/screenshots/`. It is a synthetic UI sample, explicitly labeled on the site. It contains no account or private-note data. It is not presented as a production screenshot.
- The Mi9k mark and Misskey 9000 wordmark are author-provided vectors; orbital artwork is site presentation graphics.

When updating, recheck both the release tag and open PRs. A CHANGELOG heading of `9000.0.0` does not establish a stable release. The README/installation links refer to upstream and fork documentation; package and Docker distribution availability must not be assumed.

## Validation

```sh
pnpm exec playwright install chromium
pnpm build
pnpm preview --host 127.0.0.1
SITE_URL=http://127.0.0.1:4321 node scripts/validate.mjs
node scripts/brand-review.mjs
```

The script captures desktop and two mobile sizes, checks overflow, broken images, anchors, navigation, browser errors and axe WCAG A/AA findings. Output is ignored under `.tmp/test-results/` (`VALIDATION_OUTPUT` can override it). Use `SITE_URL=https://mk9k.a9z.dev` for public verification. Run `pnpm build && pnpm brand && pnpm build` serially to regenerate and include the brand assets. `scripts/og.mjs` remains a compatibility entry point.

## License

AGPL-3.0, matching the fork's licensing. The public UI sample retains its provenance described above.

## Initial validation (2026-10-20)

- Production build and Wrangler dry run passed.
- Desktop 1440×1000, mobile 390×844 and small mobile 320×780: no horizontal overflow, broken images, invalid anchors, page errors, or axe WCAG A/AA violations; start-section navigation passed.
- All eight distinct external/canonical links returned HTTP 200. Public OG, favicon, UI sample, robots and sitemap returned 200 with correct content types. Unknown path returned 404.
- HTTPS custom domain returned 200 and Cloudflare deployment reported 100% traffic to the published version.
- Visual checks cover typography, contrast, mobile stacking, visible focus styling and reduced-motion behavior. Automated checks do not establish complete accessibility conformance.
- On this shared host Chromium needed `ignoreDefaultArgs: ['--disable-dev-shm-usage']` so rendering uses `/dev/shm` instead of quota-limited temporary files. `BROWSER_EXECUTABLE` can point at an installed browser; ordinary setups can use the Playwright-installed default.

## SVG branding and icons

The author-provided vectors are `src/assets/mi9k-mark.svg` and `src/assets/misskey9000-wordmark.svg`. Their original path data, viewBoxes and transforms are preserved. Inline logos inherit `currentColor` and are decorative; home links retain the accessible name “Misskey 9000 ホーム”.

`pnpm brand` runs `scripts/brand-assets.mjs` using the existing Playwright Chromium installation (or `BROWSER_EXECUTABLE`). Build first so the generator can reuse the hero arrow from `dist/index.html`. It writes `public/og.png` (1200 × 630), SVG/ICO favicons, Apple/192/512/maskable icons and `site.webmanifest`; rebuild afterwards to copy them into `dist/`. Review captures from `node scripts/brand-review.mjs` go to `.tmp/shots/` (1440×900 desktop, 390×844 mobile, full pages and dark favicon). Path SHA-256 checks guard against shape changes; if the original exports are present in `.tmp/logo-src/`, paths, viewBoxes and transforms are also compared directly.

The transparent SVG favicon has 10% vertical padding and switches from black to cream in dark mode. PNG icons use opaque blue (`#253bd3`) with cream (`#f6f4eb`) marks, 12% vertical padding, and no baked-in corner rounding. ICO contains 16/32/48 px PNGs on the same blue background for contrast in both tab themes. The maskable mark is 56% of the square's height, fitting inside the central 80%-diameter safe circle. The static site's manifest uses `display: browser`.

Icons use the official [`@lucide/astro`](https://lucide.dev/guide/astro/getting-started) package (ISC license). Named imports render inline SVG at build time without browser JavaScript. Link icons supplement visible labels and are hidden from assistive technology. Feature cards use Plug, Network, ShieldCheck and Sparkles; external links use ArrowUpRight consistently.

## Unreleased PR section

Section 05 separates current public development work from 9000.0.1; Get Started is section 06. Mahjong (#318), Fukushu (#313), and billing/wallet/P2P (#64/#81/#126) are Draft and unmerged. Channel federation #136 is open and unmerged (`draft: false`); its scope is remote subscription, receiving posts and author deletion, not remote posting or owner deletion of others' posts. Reauthentication/session redesign (#188) and recovery-code fix (#146) shipped in beta.25 and were moved to the published feature section. Each summary links directly to current PR evidence and makes no availability or release-date promise.
