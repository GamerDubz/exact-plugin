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
   go to the one-time setup below.

## One-time setup (the user does it)

The skill never downloads Exact. If the checkout is missing or at another
commit, tell the user to set it up themselves by following the setup
instructions in [expo/exact's README](https://github.com/expo/exact#readme),
checked out at the pinned commit above, and to say when it is done. Exact needs
Rust through [rustup](https://rustup.rs) and
[Bun](https://bun.com/docs/installation); point the user to those official
instructions too. Platform SDKs (Xcode, Android SDK) are report-only. Never
discard local changes in an existing checkout.

When the user says setup is done, verify the commit again (step 1.2) and run
`bun scripts/exact.mjs setup --check` from `<exact>`, which only reports.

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
   equals the pinned templates commit. The skill never downloads it: if it is
   missing or at another commit, tell the user they can get it themselves from
   [expo/exact-templates](https://github.com/expo/exact-templates) at the
   pinned commit, and use the plain `exact new` below meanwhile.
2. Read its `INDEX.md` (or grep the `Keywords:` lines) and pick the template
   whose kind of app matches the request. If none fits, skip to the plain
   `exact new` below.
3. Make the app from it with Bun:
   ```sh
   bun ~/.exact/templates/new.mjs <template> <path> --name <name> --bundle-id <id> --exact2 <exact>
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

After a new plugin version moves the pinned commit and the user has moved
their checkout to it, in an existing app: `bun exact.mjs update` rewrites generated Exact
paths/patches; if it reports lock drift, run `bun exact.mjs lock`.

Start from the nearest pattern, put the view in Contract and data logic in
`app.ts`. `verify` is the gate. Drive by hand with `bun exact.mjs agent web ...`.

## 4. Feedback

Exact does not take pull requests. Bugs and missing capabilities go to
`github.com/expo/exact` issues — ask the user before filing.
