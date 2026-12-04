# Exact agent skills marketplace

An agent skills marketplace with one skill, `exact`, by GamerDubz. The skill
works with an [expo/exact](https://github.com/expo/exact) checkout pinned to one
reviewed commit and follows that checkout's start-here guide. For a new app it
can start from a pinned commit of
[expo/exact-templates](https://github.com/expo/exact-templates). It vendors
none of Exact, ships no scripts or hooks, and never updates Exact on its own.
Not affiliated with Expo.

Primary entry: [`.agents/plugins/marketplace.json`](.agents/plugins/marketplace.json).
Claude Code and Codex manifests are included for those agents.

## Install

Agents marketplace (any agent that reads `.agents/plugins/marketplace.json`):

```sh
# clone or point at GamerDubz/exact-plugin, add the marketplace, then install
# exact@exact-agent-marketplace
```

Codex:

```sh
codex plugin marketplace add GamerDubz/exact-plugin
codex plugin add exact@exact-agent-marketplace
```

Claude Code:

```sh
claude plugin marketplace add GamerDubz/exact-plugin
claude plugin install exact@exact-agent-marketplace
```

Manual: copy [`skills/exact/SKILL.md`](skills/exact/SKILL.md) into your agent's
skills directory.

## Pinned versions

| Repository | Commit (version and checksum) |
|---|---|
| `expo/exact` | `cf0ba5bb8e3e2bf7e134cc43b92b41222f8500f1` |
| `expo/exact-templates` | `b530e79849f79d7e461c4e2c6a1029cba0238296` |

A newer Exact arrives only as a new plugin version with a new pin.

## One-time setup

Setup is a step you start: ask your agent to "set up Exact". It then

1. clones `https://github.com/expo/exact.git` to `~/exact` (or `$EXACT`),
   checks out the pinned commit and verifies `git rev-parse HEAD` matches it;
2. runs `bun scripts/exact.mjs setup --check` and points you to the official
   [rustup](https://rustup.rs) and [Bun](https://bun.com/docs/installation)
   instructions if either is missing;
3. runs that commit's own `bun scripts/exact.mjs setup`, which installs the
   toolchains and dependencies the pinned commit locks.

On later uses the skill only checks that the checkout is at the pinned commit.
If it is not, it asks you to rerun setup and does nothing else.

## Templates

Only when you ask for a new app, and after you agree to the download, the
agent clones `expo/exact-templates` to `~/.exact/templates` at the pinned
commit, reads its `INDEX.md`, and runs
`bun new.mjs <template> <path> --name <name> --bundle-id <id> --exact2 <exact>`
so the app uses your pinned Exact checkout. The templates copy is never pulled.

## Privacy

See [docs/privacy.md](docs/privacy.md). Terms: [LICENSE](LICENSE).
