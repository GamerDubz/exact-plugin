---
name: exact
description: Build, run and test an app with Exact (github.com/expo/exact), the all-platform runtime where the UI is written in Contract and data logic in TypeScript or Rust. Use when the user asks to make an Exact app or website, write an app.contract, run Exact's agent driver, or mentions Contract, exact.mjs, scripts/agent.mjs, expo/exact, or Exact templates.
---

# Exact

Exact has no releases, tags or npm package. An app uses a git checkout of
`expo/exact` by path. This plugin pins that checkout to one reviewed commit and
defers to the docs inside it. Not affiliated with Expo.

## Pinned upstream

| Repository | Commit (version and checksum) |
|---|---|
| `https://github.com/expo/exact.git` | `cf0ba5bb8e3e2bf7e134cc43b92b41222f8500f1` |
| `https://github.com/expo/exact-templates.git` | `b530e79849f79d7e461c4e2c6a1029cba0238296` |

Never fetch, pull or check out any other commit of these repositories. A newer
Exact comes only with a new version of this plugin.

## 1. Check the checkout (every time this skill is used)

1. Find the checkout: `$EXACT`, else `~/exact`, else a parent of the current
   directory containing `scripts/exact.mjs`.
2. Verify it: `git -C <exact> rev-parse HEAD` must equal the pinned Exact
   commit above. If there is no checkout, or it is at another commit, stop and
   tell the user to run the one-time setup below; do not run it yourself.

## One-time setup (only when the user starts it)

Run this only when the user asks to set up Exact. Tell them what it does first:
it downloads the pinned Exact commit and runs that commit's own `setup`.

1. Clone and pin, then verify:
   ```sh
   git clone https://github.com/expo/exact.git ~/exact
   git -C ~/exact checkout --detach cf0ba5bb8e3e2bf7e134cc43b92b41222f8500f1
   git -C ~/exact rev-parse HEAD   # must print the pinned commit
   ```
   If `<exact>` already exists, skip the clone and run
   `git -C <exact> fetch origin cf0ba5bb8e3e2bf7e134cc43b92b41222f8500f1`
   before the checkout. If it has local changes, never discard them: tell the
   user and stop.
2. Check prerequisites with `bun scripts/exact.mjs setup --check` from `<exact>`.
   Exact needs Rust through rustup and Bun at the version in `package.json`'s
   `packageManager` field. If either is missing, point the user to the official
   instructions ([rustup.rs](https://rustup.rs),
   [Bun installation](https://bun.com/docs/installation)); the user installs
   them. Platform SDKs (Xcode, Android SDK) are report-only.
3. Run `bun scripts/exact.mjs setup` from `<exact>`. It installs the
   toolchains and dependencies that the pinned commit locks.

Call the checkout `<exact>` below.

## 2. Read the one required guide

- Website: `<exact>/docs/start-here-site.md`
- Any other app: `<exact>/docs/start-here.md`

Read only that guide before starting. Do not read `AGENTS.md` (Exact's own work).

## 3. Make and verify the app

### Start from a template (new apps only, once)

Only when making a new app, check once whether a whole-app template from
[expo/exact-templates](https://github.com/expo/exact-templates) fits. Skip this
for existing apps and for any other Exact work; never re-check templates on
later uses.

1. Use `~/.exact/templates` only if `git -C ~/.exact/templates rev-parse HEAD`
   equals the pinned templates commit. Otherwise ask the user before
   downloading it, then clone and pin:
   ```sh
   git clone https://github.com/expo/exact-templates.git ~/.exact/templates
   git -C ~/.exact/templates checkout --detach b530e79849f79d7e461c4e2c6a1029cba0238296
   git -C ~/.exact/templates rev-parse HEAD   # must print the pinned commit
   ```
   Never pull it.
2. Read its `INDEX.md` (or grep the `Keywords:` lines) and pick the template
   whose kind of app matches the request. If none fits, skip to the plain
   `exact new` below.
3. Make the app from it with Bun:
   ```sh
   bun ~/.exact/templates/new.mjs <template> <path> --name <name> --bundle-id <id>
   cd <path> && bun exact.mjs test web
   ```
   Always pass `--exact2 <exact>` so the app uses the pinned checkout; never
   let `new.mjs` download another Exact commit. If the template's
   `exact.json` needs a different commit, say so and use the plain
   `exact new` below instead. Never copy a template's `app/` by hand.
4. Read the template's `TEMPLATE.md` (adapt, limits) and the new app's
   `AGENTS.md`, then adapt it. The template is a one-off starting point: the
   app does not track the template afterwards.

### Or start from a pattern

```sh
bun <exact>/scripts/exact.mjs new <path>
cd <path>
bun exact.mjs pattern        # list starters; `pattern site` for a website
bun exact.mjs verify         # build, run app.test.contract, check screens
```

After a new plugin version moves the pinned commit and the user has rerun the
setup, in an existing app: `bun exact.mjs update` rewrites generated Exact
paths/patches; if it reports lock drift, run `bun exact.mjs lock`.

Start from the nearest pattern, put the view in Contract and data logic in
`app.ts`. `verify` is the gate. Drive by hand with `bun exact.mjs agent web ...`.

## 4. Feedback

Exact does not take pull requests. Bugs and missing capabilities go to
`github.com/expo/exact` issues — ask the user before filing.
