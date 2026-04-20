# CLAUDE.md

Guidance for AI assistants (e.g. Claude Code) working in this repository.

## Project overview

`lotto-gener` is a Vue 3 single-page application scaffolded with Vue CLI 4.5. It is in an early-stage / skeleton state — the lottery number generator logic has not been implemented yet. The project is configured to deploy as a static site to Firebase Hosting.

The footer links to the author's Korean-language tech blog, and Korean comments/strings may appear in the UI.

## Tech stack

- **Framework:** Vue 3 (`vue ^3.0.0`) with Single-File Components (`.vue`)
- **Build tooling:** `@vue/cli-service ~4.5.0` (webpack-based)
- **Transpile:** Babel via `@vue/cli-plugin-babel/preset` (see `babel.config.js`)
- **Lint:** ESLint 6 with `plugin:vue/vue3-essential` + `eslint:recommended`, parser `babel-eslint` (config inline in `package.json`)
- **Polyfills:** `core-js ^3.6.5`
- **Hosting:** Firebase Hosting (see `firebase.json`), serves `dist/` with SPA rewrite `**` → `/index.html`

There is no router, no state store (Vuex/Pinia), and no test framework configured.

## Commands

```bash
npm install        # install dependencies
npm run serve      # vue-cli-service serve — dev server with HMR
npm run build      # vue-cli-service build — production build into dist/
npm run lint       # vue-cli-service lint — ESLint with --fix semantics
```

Deployment is expected via the Firebase CLI (not wired into npm scripts); `npm run build` must be run first to produce `dist/`.

## Repository layout

```
.
├── babel.config.js          # Babel preset config
├── firebase.json            # Firebase Hosting: public=dist, SPA rewrite
├── package.json             # scripts + inline eslintConfig + browserslist
├── public/
│   ├── favicon.ico
│   └── index.html           # HTML template; mounts #app
└── src/
    ├── main.js              # createApp(App).mount('#app') — router import commented out
    ├── App.vue              # Root layout: Header / Container / Footer
    ├── assets/
    │   ├── logo.png
    │   └── style.css        # Global styles (imported from App.vue)
    └── components/
        ├── HelloWorld.vue   # Scaffolded sample, not currently used
        └── layout/
            ├── Header.vue   # Top nav (uses <router-link> — see "Known issues")
            ├── Container.vue# Middle/body placeholder
            ├── Body.vue     # Unused placeholder
            └── Footer.vue   # Blog credit link
```

## Conventions

- **Components:** PascalCase filenames (`Header.vue`, `Container.vue`), kebab/lowercase `name:` values (`"app"`, `"container"`).
- **Imports:** Prefer the `@/` alias (= `src/`) for component/asset imports, as in `App.vue`. Relative imports also exist (e.g. `./components/layout/Footer.vue`); align with the surrounding file.
- **Styles:** Global styles live in `src/assets/style.css` and are imported once from `App.vue`. Per-component styles use `<style scoped>` (see `Header.vue`). Keep this split — don't duplicate global rules inside components.
- **Layout structure:** `App.vue` composes three siblings (`Header` / `Container` / `Footer`) wrapped in `.lottogene-top|middle|bottom` divs. New feature UI should slot into `Container.vue` rather than `App.vue`.
- **Single root element:** Vue 3 allows multiple root nodes in `<template>` (as `App.vue` uses); keep this idiom or wrap in a single element — either is fine, just be consistent within a file.
- **Lint before committing:** Run `npm run lint` — ESLint is configured but there is no pre-commit hook.

## Known issues / gotchas

- **Router not installed.** `src/main.js` has the `import router from './router'` line commented out, and there is no `src/router/` directory, but `Header.vue` still uses `<router-link :to="{name:'home'}">`. This will emit a Vue warning at runtime. If you add navigation, either install `vue-router` and wire it into `createApp(App).use(router)` in `main.js`, or replace `<router-link>` with an `<a>` tag.
- **Vue CLI 4.5 is EOL-era tooling.** Don't reach for Vue CLI plugins assuming modern defaults; if migrating, Vite is the usual successor, but that's a larger change — don't do it unless asked.
- **`npm` is listed as a runtime dependency** in `package.json`. That's unusual and almost certainly unintentional — leave it alone unless the user asks you to clean it up.
- **No tests.** Don't claim "tests pass" as a correctness signal; there are none. For UI changes, verify in the dev server (`npm run serve`) where possible.
- **`HelloWorld.vue` and `Body.vue` are unused.** Safe to ignore; don't delete without asking.

## Deployment notes

- `firebase.json` serves `dist/` with a catch-all SPA rewrite to `index.html`. Any new route would be client-side only.
- Build output path is the Vue CLI default (`dist/`). Don't change `outputDir` without also updating `firebase.json`.

## Workflow expectations

- All development should happen on the feature branch the harness instructs (e.g. `claude/...`), not on `main`.
- Do not create a pull request unless explicitly asked.
- Prefer editing existing files; don't add documentation, config, or abstractions that the task didn't ask for.
