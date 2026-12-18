---
name: exact
description: Build, run and test an app with Exact 3 (github.com/expo/exact), the all-platform runtime where the UI is written in Contract, app logic in TypeScript (app.ts) and hot paths in Rust. Use when the user asks to make an Exact app or website, write an app.contract or app.ts for Exact, run the `exact` CLI (exact dev, exact check, exact test, exact verify), or mentions Contract or expo/exact.
---

# Exact

Exact has no releases, tags or npm package. You build its `exact` CLI from a git
checkout of `expo/exact`, and that checkout stays on disk because `exact` builds
apps from its sources. This plugin pins that checkout to one reviewed commit and
defers to the docs inside it. Not affiliated with Expo.

## Pinned upstream

| Repository | Commit (version and checksum) |
|---|---|
| `https://github.com/expo/exact.git` | `c57cc41a1f673c865cc600f17365050ef3ea244b` |

This commit is Exact 3. Never fetch, pull or check out any other commit. A
newer Exact comes only with a new version of this plugin.

## 1. Check the checkout (every time this skill is used)

1. Find the checkout: `$EXACT`, else `~/exact`, else a parent of the current
   directory containing `cli/REFERENCE.md` and `contract/`.
2. Verify it: `git -C <exact> rev-parse HEAD` must equal the pinned commit
   above. If there is no checkout, or it is at another commit, stop and go to
   the one-time setup below.
3. Verify the CLI: `exact version` must run. If `exact` is missing, go to the
   one-time setup.

## One-time setup (the user does it)

The skill never downloads or installs Exact. If the checkout or the `exact`
command is missing, or the checkout is at another commit, tell the user to
follow the **Install** section of
[expo/exact's README](https://github.com/expo/exact#install) with the checkout
at the pinned commit, and to say when it is done. That needs
[Git](https://git-scm.com), Rust through [rustup](https://rustup.rs) and
[Bun](https://bun.com/docs/installation). On Windows, the README's extra
`cargo install` lines for `contract/cli` and `host/windows` are needed too.
Platform SDKs (Xcode, Android SDK, JDK, Visual Studio C++ tools) are
report-only. Never discard local changes in an existing checkout.

When the user says setup is done, repeat step 1 and run `exact setup --check`,
which only reports which platforms this machine can build for.

An app made with Exact 2 (it has an `exact.mjs` or pins an `exact2` checkout)
does not run on this pin. `exact migrate --from-exact2 <app>` prints its
migration checklist; show it to the user before changing anything.

Call the checkout `<exact>` below.

## 2. Read the guide for the job

Read only what the job needs. Do not read `<exact>/AGENTS.md` or `TESTING.md`;
they are for work on Exact itself.

- Website: `<exact>/web/AUTHORING.md`.
- App data and logic: `<exact>/web/DATA.md` ("Data layers and `app.ts`").
- A specific feature (lists, forms, sign-in, timers, tests, mobile builds…):
  the matching file in `<exact>/contract/reference/docs/recipes/`.
- Contract syntax: `<exact>/contract/reference/docs/contract-grammar.md`.
- CLI verbs: `exact help <verb>`, or `<exact>/cli/REFERENCE.md`. A refusal
  id: `exact explain <id>`.

## 3. Pick the language for each piece

Exact's rule is the `Contract → TypeScript → Rust` ladder: use the lowest rung
that can do the job.

- **Contract** (`app.contract`): views, state, routes, `source` HTTP reads and
  writes, `collection` rows. Most apps need nothing else.
- **TypeScript** (`app.ts`): one named, pure export per declared Contract
  source, for logic Contract cannot express. Relative `.ts` imports are fine.
- **Rust**: compute-heavy work, codecs, native bindings or deterministic games,
  only when TypeScript cannot do it well. `<exact>/apps/caltrain` shows a Rust
  data source (`data/`), and `exact module new <name>` makes an app-owned
  native module.

Rust in an app builds with the compiler `<exact>/rust-toolchain.toml` pins,
never a newer or older one: copy that file beside the app's `Cargo.toml` and
never change its `channel`. Follow Exact's own crates: the workspace edition
in `<exact>/Cargo.toml`, `#![forbid(unsafe_code)]` unless a native binding
needs `unsafe`, and `cargo clippy` with no warnings.

## 4. Make and verify the app

Start from Hello, or from the nearest pattern in
`<exact>/contract/reference/docs/patterns/` (`one-screen`, `list-detail`,
`tabs`, `dashboard`, `chat`, `rest`, `site`):

```sh
cp -R <exact>/apps/hello <path>
cd <path>
exact check app.contract
```

Change `name`, `short_name`, `id` and `app` in `app.json` before the first
build. Hello has no tests: write `app.test.contract` following
`recipes/tests.md`. Then, in the app's directory:

```sh
exact check web          # parse, types and web admission, with fixes
exact test               # runs app.test.contract
exact verify             # bounded walk of states, URLs and controls
exact dev web            # live-reload web build
```

`exact test` and `exact verify` are the gate: both must pass before saying
the app works. Other hosts: `exact dev ios`, `exact dev macos`,
`exact build android --profile app-drop`; Windows and the terminal follow the
README's table. Drive a running app with `exact open`, `exact press`,
`exact type`, `exact show` and `exact clock` instead of sleeping or guessing.
Add `--json` to any verb for a machine-readable result.

## 5. Feedback

The skill sends nothing off this machine. Never run `exact feedback send` (it
submits to Expo without asking) and never open issues or post anywhere. If
Exact has a bug or lacks a capability, tell the user, draft the report as text
in the chat, and leave filing it at `github.com/expo/exact/issues` to them.
