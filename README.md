# Exact agent skills marketplace

An agent skills marketplace with one skill, `exact`, by GamerDubz. The skill
builds Exact 3 apps (Contract UI, TypeScript logic, Rust hot paths) with the
`exact` CLI from an [expo/exact](https://github.com/expo/exact) checkout pinned
to one reviewed commit, and points your agent at that checkout's own guides. It
vendors none of Exact, ships no scripts, hooks or MCP server, and never updates
Exact on its own. Not affiliated with Expo.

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
| `expo/exact` (Exact 3, Rust 1.100.1) | `c57cc41a1f673c865cc600f17365050ef3ea244b` |

A newer Exact arrives only as a new plugin version with a new pin. Rust in your
app builds with the toolchain that commit pins, not the newest Rust.

## One-time setup

You set Exact up yourself, once, by following the **Install** section of
[expo/exact's README](https://github.com/expo/exact#install) with the checkout
at the pinned commit above. It needs [Git](https://git-scm.com),
[rustup](https://rustup.rs) and [Bun](https://bun.com/docs/installation), and
installs the `exact` command with `cargo install`. The skill downloads nothing:
on each use it checks the checkout's commit and that `exact` runs, and asks you
to set it up if not. Apps made with Exact 2 need `exact migrate --from-exact2`
first.

## CLI, not MCP

The skill drives Exact through the `exact` CLI: it covers checking, tests,
`verify`, the dev server and driving a running app, with `--json` results.
Exact also has an `exact-agent-mcp` server, but it only inspects a running
app's declared operations, isn't part of Exact's documented install, and would
need a binary you build yourself, so this plugin does not register it.

## Templates

[expo/exact-templates](https://github.com/expo/exact-templates) still targets
Exact 2, so the skill does not use it on this pin. New apps start from Exact's
own Hello app or Contract patterns.

## Privacy

The plugin has no server and keeps no data. The skill sends data to a service
outside your machine only when you ask for it and approve what is sent:

- `github.com/expo/exact`: an issue describing an Exact bug.
- Expo's feedback collector: an Exact authoring diary, through
  `exact feedback send`.

Exact's own commands may download what the pinned commit's tools fetch. See
[docs/privacy.md](docs/privacy.md). Terms: [LICENSE](LICENSE).
