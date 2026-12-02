# AGENT.md — Working context for AI agents

This file is the entry point for any AI agent working on **TMX Venus**. Read it before
editing code. It describes what the project is, how it is wired, the conventions to follow,
and the traps that are easy to fall into.

---

## 1. What this project is

**TMX Venus** is a small, dependency-light **CRUD shopping-list SPA** built with **vanilla
JavaScript** (no React/Vue/Angular, no state library). Users can:

- add an item to the list,
- edit an item inline,
- delete a single item (with confirmation),
- select items with checkboxes and delete them in bulk.

There is **no backend in this repository**. Data is persisted through a public
[MockAPI](https://mockapi.io) REST endpoint. The front end is a static bundle deployed to
Netlify, published as an npm package (used as a micro-frontend), and shipped as a Docker image.

> The README says "Aggregated micro frontend": the app boots by mounting itself into the
> hosting page, so the bundle is also consumed as an npm package (`@tjmelo/tmx-venus`).

### Quick facts

| Item | Value |
| --- | --- |
| Package | `@tjmelo/tmx-venus` (v3.2.3) |
| Language | JavaScript (ES modules, Babel-transpiled) |
| UI | Hand-written DOM + Bootstrap 5 + Font Awesome |
| Styling | SCSS compiled by the `sass` CLI (not by webpack) |
| Bundler | Webpack 5 (dev server on port `9000`) |
| Tests | Jest + jsdom, snapshot-heavy |
| Lint/format | ESLint (`airbnb-base`) + Prettier |
| Runtime | Node `>=24` (Docker image `node:24-alpine`) |
| Deploy | Netlify (static), GitHub Container Registry, npm, GitHub Packages |

---

## 2. Repository layout

```
.
├── src/
│   ├── index.js                 # Entry point: `new App()`
│   ├── app/
│   │   ├── app.js               # App class: wires list rendering + add-item handler
│   │   ├── constants.js         # KEYS.API + ELEM DOM cache
│   │   ├── modules/             # One responsibility per file
│   │   │   ├── AddListItems.js  # POST new item
│   │   │   ├── ListItems.js     # GET list + render <li> nodes
│   │   │   ├── EditItems.js     # inline contentEditable + PUT
│   │   │   ├── RemoveItems.js   # DELETE single + DELETE checked (batch)
│   │   │   ├── CheckboxItems.js # creates a checkbox for an item
│   │   │   ├── ActionsItems.js  # creates per-item action buttons + batch bar
│   │   │   ├── ActionIcon.js    # generic button/factory helper
│   │   │   └── fetchAPI.js      # thin fetch wrapper returning parsed JSON
│   │   └── __tests__/           # Jest specs + __snapshots__
│   ├── css/
│   │   ├── style.scss           # Real styles (imports Bootstrap + Font Awesome)
│   │   └── all.scss             # 10k-line vendored Font Awesome dump — UNUSED
│   └── images/                  # favicon + README screenshots
├── public/index.html            # Webpack HTML template (single page)
├── config/                      # webpack.common / webpack.dev / webpack.prod
├── dist/                        # Committed build output (index.js, style.min.css, ...)
├── .github/workflows/           # CI: lint/checkout, Docker image, npm + GH Packages
├── compose.yml / Dockerfile
└── package.json
```

---

## 3. How the app works (data + DOM flow)

1. `src/index.js` imports `App` and instantiates it.
2. Importing `constants.js` **immediately** runs `document.querySelector(...)` for
   `.add-item`, `.all-items`, `.bat-actions-items` and caches them in `ELEM`.
   → These elements **must exist in the DOM before the module is evaluated**. The webpack
   `<script defer>` in `public/index.html` guarantees this in the browser; in jsdom tests the
   selectors usually return `null`, which is expected.
3. `App` constructor calls `toListItems()` (fetch + render) and attaches the add-item click
   handler via `toAddList()`.
4. `toListItems()`:
   - `GET`s all items,
   - clears `.all-items` and `.bat-actions-items`,
   - renders the batch-action bar, then one `<li>` per item (description span, checkbox,
     action buttons),
   - re-binds edit/remove handlers.
5. Mutations call the API and then either refresh the whole list (`POST`) or mutate the DOM
   directly (`PUT`, `DELETE`).

### API contract

Base URL is hardcoded in `src/app/constants.js` → `KEYS.API`:

```
https://63f239144f17278c9a22d1cd.mockapi.io/api/v1/item
```

| Action | Method | Path | Body |
| --- | --- | --- | --- |
| List | `GET` | `KEYS.API` | — |
| Add | `POST` | `KEYS.API` | `{ description }` |
| Edit | `PUT` | `KEYS.API/:id` | `{ description }` |
| Delete one | `DELETE` | `KEYS.API/:id` | — |

Items are shaped `{ id, description, ... }`. `id` is also used as the checkbox `id` and the
`id` attribute of action icons, so DOM lookups rely on it staying stable.

### DOM structure produced per item

```html
<li class="border-list list-group-item">
  <span class="item">description</span>
  <input class="check" type="checkbox" value="..." id="<item.id>" />
  <span class="box-actions">
    <button><i id="<id>" title="Save"  class="d-none fas fa-cart-arrow-down"></i></button>
    <button><i id="<id>" title="Edit"  class="fas fa-pen-square"></i></button>
    <button><i id="<id>" title="Delete" class="fas fa-trash"></i></button>
  </span>
</li>
```

Handlers navigate the tree with `parentNode` chains (e.g. `el.parentNode.parentNode.parentNode`).
If you change this markup, **update the DOM traversal in `EditItems.js` / `RemoveItems.js`**.

---

## 4. Commands

```bash
npm install          # install deps (Node >= 24)
npm start            # webpack dev server, opens http://localhost:9000 (hot reload)
npm run css          # compile/watch src/css/style.scss -> dist/style.min.css
npm run build        # production bundle -> dist/
npm test             # jest (jsdom)
npm run lint         # eslint src/
npm run prettier     # prettier . --write
npm run check        # test + lint + prettier (note: `&`, not `&&`, so it runs in parallel)
docker compose up -d # run via Docker, http://localhost:9000
```

**Important:** webpack does **not** compile SCSS. `npm start` does not rebuild CSS. When
changing `src/css/style.scss`, run `npm run css` (in a second terminal) or the browser will
keep the old `dist/style.min.css`. `dist/style.min.css` is a committed build artifact.

---

## 5. Conventions to match

- **Vanilla ES modules.** Default-export a factory function per file; named exports when a
  file provides multiple helpers (`ActionsItems`, `RemoveItems`).
- **Naming:** factory functions are named `toXxx` (`toListItems`, `toCheckbox`, `toActions`,
  `toEditingItems`) and return DOM nodes or attach listeners. Keep that style.
- **No framework, no classes for UI state.** A single `App` class only bootstraps.
- **DOM is the source of truth** for rendered items. There is no store; a refresh re-fetches.
- **No TypeScript in `src/`** (the `typescript` dependency is unused here; `.eslintrc` allows
  `.ts` resolution but the project is JS).
- **Formatting:** 2-space indent, single quotes, semicolons, trailing commas, print width 100,
  LF line endings (`.prettierrc`). Run `npm run prettier` before finishing.
- **Linting:** `eslint-config-airbnb-base`. Avoid new `eslint-disable` lines unless necessary;
  the codebase uses `//eslint-disable-line` sparingly.
- **Comments:** minimal; the code uses none. Don't add narrative comments to trivial helpers.
- **Images/icons:** Bootstrap utility classes + Font Awesome (`fas`/`far`). Reuse existing
  `--color-icon*` CSS variables in `style.scss` instead of hardcoding colors.

---

## 6. Testing notes

- `jest.config.json` only sets `testEnvironment: "jsdom"`.
- Tests live in `src/app/__tests__/` with snapshots in `__snapshots__/`.
- Most specs `jest.mock(...)` the very module under test and assert on `jest.fn()` wrappers,
  so they verify wiring/snapshots rather than real behavior. **When adding tests, prefer
  exercising the real implementation** (mock `fetch` / `toFetchAPI`, not the module itself).
- Snapshots are committed. If you intentionally change rendered markup, update snapshots with
  `npm test -- -u` and review the diff.
- `constants.js` caches DOM nodes at import time, which makes isolated tests fragile. Set
  `document.body.innerHTML` and isolate modules (`jest.isolateModules`) if you need real
  selectors.

### Known-failing baseline (as of v3.2.3)

Do not assume these are regressions you introduced:

- `npm test` → **3 of 8 suites fail** (all snapshots still pass):
  - `ActionsItems.spec.js` and `RemoveItems.spec.js` import a **default export from modules
    that only expose named exports**, so the call under test is `undefined`.
  - `CheckboxItems.spec.js` expects a checkbox with no `id`, but `toCheckbox(value)` (called
    without an id) produces `id="undefined"`.
- `npm run lint` → **~20 errors** already present in `ActionBat.js`, `ActionsItems.js`,
  `AddListItems.js`, `EditItems.js`, and `RemoveItems.js` (indentation, `quotes`,
  `arrow-body-style`, `no-unused-expressions`, `eol-last`, …).
- `npx prettier --check "src/**/*.{js,scss}"` → flags `ActionBat.js`, `ActionsItems.js`,
  `RemoveItems.js`, `all.scss`.

Use the individual suites/files you touched as your signal, and don't "fix" unrelated legacy
failures unless the task calls for it (fixing the import/export mismatches is generally safe
and welcome).

---

## 7. Build, CI, and release

- **Webpack:** `config/webpack.common.js` defines entry `src/index.js`, output
  `dist/index.js`, and injects `public/index.html`. Dev adds the server on `9000`; prod adds
  source maps.
- **Entry HTML:** `public/index.html` is the template. It links `./style.min.css` and the
  Font Awesome CDN, and its `<body>` is nested inside `<head>` (invalid but tolerated;
  `HtmlWebpackPlugin` appends the deferred script). Fix the nesting only if you also verify
  the built output still works.
- **CI workflows:**
  - `checkout-ci.yml` — on push, installs deps and runs `npx eslint ./src/index.js --fix`
    (only that one file; it does **not** run the test suite).
  - `ghpckg-image-ci.yml` — on release, builds/pushes the Docker image to GHCR.
  - `ghpckg-npm-ci.yml` / `npm-registry.yml` — on release, publish to GitHub Packages / npm.
- **Version is duplicated** in `package.json` (`version`), `.env` (`PROJECT_VERSION`), and git
  tags. Keep them in sync on release; CI publishes use the package version.
- **`dist/` is committed** (it is not in `.gitignore`). Treat build output as a deliberate
  artifact: don't commit casual `dist/` churn unless the change is meant to ship. Check
  `git status` before staging.

---

## 8. Known pitfalls and latent bugs

Read these before "fixing" something adjacent — some are intentional/legacy, others are real
bugs you may be asked to address.

1. **Duplicate batch-delete listeners.** `toListItems()` clears `innerHTML` of
   `.bat-actions-items` but reuses the same container node, and `toRemoveBat()` attaches a new
   `click` listener every refresh → handlers accumulate and one click can fire multiple
   `DELETE` requests. Fix by assigning `onclick` or removing the previous listener.
2. **Edit re-binds save handlers.** `toEditItems()` adds a new `toEditeditem` save listener on
   every edit click, so repeated edit sessions stack `PUT` calls. Same class of bug as above.
3. **Unescaped `innerHTML`.** `ListItems.js` interpolates `item.description` directly into
   `innerHTML` → XSS/HTML-injection risk from API data. Prefer `textContent` when touching it.
4. **`ELEM` is resolved at import time** (see §3). Don't move those queries into functions
   carelessly, and don't import `constants.js` before the DOM exists.
5. **Batch delete reads `.check` only at bind time.** Newly added items after binding rely on
   the full refresh from `POST`, which is fine, but a manual DOM insertion would be missed.
6. **Dead/duplicate code:** `src/app/modules/ActionBat.js` is an unused duplicate of
   `toActionBat` in `ActionsItems.js`; `src/css/all.scss` is an unused vendored Font Awesome
   dump. Safe to remove only after confirming nothing imports them (nothing does today).
7. **SCSS is compiled out-of-band** by `npm run css`; forgetting it is the most common
   "my styles didn't change" cause.
8. **`.env` uses `KEY:VALUE` syntax** (`PROJECT_NAME:tmx-venus`). Compose interpolation
   conventionally expects `KEY=VALUE`; verify before relying on these variables in
   `compose.yml` (the file has `:-` fallbacks, so defaults still apply).
9. **Hardcoded MockAPI URL.** Changing it means editing `constants.js`; there is no env-based
   config. The public demo endpoint may rate-limit or disappear.
10. **`npm run check`** uses `&`, so a failure in one step does not stop the others and the
    exit code reflects only the last job. Run `npm test`, `npm run lint`, and Prettier
    separately when you need a reliable signal.

---

## 9. Guidance for AI agents making changes

**Before editing**

- Read the module you're touching plus `constants.js`, `app.js`, and the relevant tests.
- Run `npm test` to establish a baseline — expect the 3 pre-existing failures documented in §6.
- Check `git status` — `dist/index.js` is frequently dirty from local builds.

**While editing**

- Keep the `toXxx` factory pattern and one-concern-per-file structure.
- Prefer `textContent` over `innerHTML` for user/API data.
- When adding a new interaction, bind listeners in a way that survives re-renders (use
  `onclick`, or remove the prior handler on refresh) rather than stacking `addEventListener`.
- Update `src/css/style.scss` for visuals, then run `npm run css`.
- If markup changes, update the `parentNode` traversal in `EditItems.js` / `RemoveItems.js`
  and the snapshots.

**Before finishing**

- `npm test` (update snapshots only if the change is intentional: `npm test -- -u`).
- `npm run lint` and `npm run prettier` — compare against the known-failing baseline in §6;
  make sure *your* files are clean even if legacy files still report errors.
- `npm run build` if you touched entry points/config, and confirm `dist/` is in the intended
  state before committing.
- Keep version bumps synchronized (`package.json` + `.env`) and do not add new hardcoded
  secrets or API keys.

**Out of scope unless asked**

- Migrating to a framework/TypeScript, introducing a state manager, or replacing MockAPI.
- Rewriting the test suite or reformatting files unrelated to your change.
- Deleting committed artifacts (`dist/`, snapshots) or vendored files.
