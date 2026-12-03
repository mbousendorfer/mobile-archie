# CLAUDE.md

Interactive prototype of **Archie**, Agorapulse's AI content assistant (sources → ideas → drafts → schedule). This repo is `mobile-archie`, the **mobile-only fork** of `rebel-racoon` (the desktop proto): every surface targets a phone (≤ 480px). Vanilla JS, static ES modules, no build step, no framework. Code and UI copy in English, some comments in French.

Archie speaks in the first person ("I", "Let's") in user-facing copy, never "Archie" in the third person.

## Before you build a feature, read the docs

`docs/` records decisions that were argued, shipped, and often reverted. Re-proposing something already removed is the most common failure on this repo.

When a request adds, moves or changes a feature (a screen, section, field, control or flow), read these before proposing:

1. [`docs/reference/CONCEPTS.md`](docs/reference/CONCEPTS.md): what each object is and where its boundary sits.
2. [`docs/reference/FEATURES.md`](docs/reference/FEATURES.md): the § for the surface you touch, so you extend it instead of building a parallel one.
3. The doc for the dimension in play:

| You're touching…                    | Read                                                                                                      |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------- |
| a Playbook field or section         | [`CONCEPTS.md`](docs/reference/CONCEPTS.md) §1 + [`FEATURES.md`](docs/reference/FEATURES.md) §9           |
| anything in the Topic Feed          | [`FEATURES.md`](docs/reference/FEATURES.md) §17 + [`specs/AC-TOPIC-FEED.md`](docs/specs/AC-TOPIC-FEED.md) |
| any HTML/CSS                        | [`DESIGN-SYSTEM.md`](docs/reference/DESIGN-SYSTEM.md) + [`UI-PATTERNS.md`](docs/reference/UI-PATTERNS.md) |
| a new route, screen or handoff      | [`ROUTES.md`](docs/reference/ROUTES.md) + [`ARCHITECTURE.md`](docs/reference/ARCHITECTURE.md)             |
| state that has to live somewhere    | [`STORES.md`](docs/reference/STORES.md) (every store and every storage key)                               |
| a feature flag                      | [`FEATURES.md`](docs/reference/FEATURES.md) §14                                                           |
| user-facing copy                    | [`copy-principles.md`](docs/copy/copy-principles.md) + [`GLOSSARY.md`](docs/reference/GLOSSARY.md)        |
| the drawer / the panel sheet        | [`PANEL-SIDEBAR-RULES.md`](docs/reference/PANEL-SIDEBAR-RULES.md) + § Mobile below                        |
| Insights / objectives               | [`FEATURES.md`](docs/reference/FEATURES.md) §19                                                           |
| any surface with a past arbitration | its section in [`DECISIONS.md`](docs/reference/DECISIONS.md)                                              |

In the proposal, say which object the feature attaches to and why it belongs there rather than on a neighbour. A doc wins over your plan until the user overrules it; when they do, update the doc in the same commit. Docs in `docs/audits/` are dated snapshots: check the date before trusting a detail.

The three arbitrations that keep coming back, each already paid for with a revert:

- A settings surface must not aggregate: config lives on the entity that owns it, or on a route scoped to one feature. No global settings page.
- A Playbook is an identity sheet, not a container: no produced content, no metrics, no operational config.
- Never invent a component, token or icon the DS already ships.

Vocabulary: a Playbook in the UI is a **Context** in code (`contexts-store`, `contextId`). A **Topic** is its own object; never use "topic" as a synonym for Idea.

## Mobile: the rules of the fork

The plan behind the fork: [`docs/plans/mobile-fork.md`](docs/plans/mobile-fork.md). Standing rules:

- **Mobile-only.** No desktop layout, no breakpoint above 480px. Don't add one.
- **No desktop frame.** The app is served as itself (the PWA) on every screen; a desktop just gets it wider. A phone-frame `frame.html` was removed at the user's request: don't bring a frame back, in an iframe or in CSS.
- **Shell = one column.** Topbar (56px + safe-top) over the content, `height: 100dvh`. The sidebar is a drawer (`is-sidebar-open` on `#appShell`, closed on `hashchange`, backdrop tap, Escape); the right panel is a full-height bottom sheet with `.ap-tabs` Drafts · Ideas · Sources. `?panel=` stays the source of truth, so Back closes the sheet. No collapsed rail, no panel resize, no sidebar↔panel coupling, no keyboard shortcut.
- **Modals are sheets** (generic rule in `ds-patches.css`): bottom-anchored, full width, top corners only, footer pinned above the bottom safe area. Big modals add `app-dialog--full`. CTAs stay auto-width, right-grouped.
- **Deeper levels are pushed**, not split: a Topic article, an Insights detail, the video-clips edit pane take the whole screen with a Back button. Long menus become a bottom action sheet.
- **Units and touch.** `100dvh`, never `100vh`. `env(safe-area-inset-*)` on the topbar, composer, sheets and drawer. Inputs are 16px (no iOS zoom on focus). Nothing is revealed on hover only: make it always visible or move it into a ⋯ menu. `tooltip.js` and `ref-preview.js` are off under `(hover: none)`.
- **It is a PWA.** `manifest.webmanifest` + `sw.js` at the root: navigations network-first, `?v=N` assets cache-first (old versions purged), everything else (the DS on jsDelivr included) stale-while-revalidate. So `npm run bump` is also what ships a change to installed apps. Bump `SHELL` in `sw.js` only when its strategy changes. The SW needs https or localhost.
- **Verify at 375×812** (`resize_window` preset `mobile`): `document.documentElement.scrollWidth <= innerWidth` on every screen you touched, plus a real phone for the virtual keyboard and the safe areas.

## Running and checking

```bash
npm install   # tooling only (prettier / husky / lint-staged)
npm start     # npx serve -p 8000
```

Under Claude Code the server launches from `.claude/launch.json` (name `archie`). On a real phone against your local server, `scripts/dev-server.py` listens on `0.0.0.0`: open `http://<mac-ip>:<port>` on the same Wi-Fi. Live PWA: https://mbousendorfer.github.io/mobile-archie/.

There is no test suite: verify in the running app, plus `npm run check:ds`, `check:dead`, `check:versions`, `check:templates`.

## Pitfalls

- **One `?v=N` for the whole app.** Every module specifier and app stylesheet carries the same cache-busting number. Run `npm run bump` after any JS or CSS change; never edit a `?v=` by hand. Two versions of one URL become two module instances with split state.
- **A cached entry point pins the old import graph.** After a JS change, verify a visible effect in the browser; a CSS-only confirmation proves nothing about the JS.
- **A wrong DS name fails silently** (dropped declaration, empty icon mask). `npm run check:ds` is the only thing that catches it.
- **A handoff key needs both ends** (`setHandoff` and `consumeHandoff`). A key consumed but never set is dead code that looks like an entry point.
- The `html` tagged template escapes interpolations: wrap trusted fragments in `raw()`, and don't call `escapeHtml()` on a value already interpolated.

## Design system

All DS work goes through the `/design-guidelines` skill (`mode: html-prototype`); it carries the house visual rules. Never the `ds-css` MCP. The DS (`@agorapulse/ui-theme`, `@agorapulse/ui-symbol`) loads from jsDelivr `@latest`; nothing is vendored.

- Prefer `--sys-*` over `--ref-*`; never use `--comp-*` in app CSS.
- Custom CSS only when nothing in the DS fits. `styles/ds-patches.css` is the only place to touch a `.ap-*` selector; redeclaring one elsewhere flips the cascade silently. The one exception is `styles/components/archie-loader.css`, which claims `.ap-loader` on purpose (brand decision, noted at the top of the file). Otherwise `styles/screens/<screen>.css` or `styles/components/<component>.css`.
- Orange = AI / spotlight actions; blue = routine list-page CTAs.

## Conventions

- `index.html` is markup only; all UI is rendered by JS.
- No CDN or `esm.sh` import in app code: the DS on jsDelivr is the only remote dependency.
- Seed data lives in `src/mocks/`, one file per domain, re-exported by `src/mocks.js`. Import from `mocks.js` only; a domain file never reads another.
- Events use delegation with `data-*` attributes on the screen, modal or panel root. No inline `onclick`, no per-child `addEventListener`.
- A confirm inside the Image Studio uses the module's `confirmDialog`, never `confirm-modal.js`.

## Git

One ask = one commit, pushed to `main` on `origin` (GitHub Pages deploys it). Never create branches. `upstream` (rebel-racoon) is fetch-only, to merge desktop changes in later: never push to it.
