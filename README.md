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

You set Exact up yourself, once, by following the setup instructions in
[expo/exact's README](https://github.com/expo/exact#readme) with the checkout at
the pinned commit above. It needs [rustup](https://rustup.rs) and
[Bun](https://bun.com/docs/installation). The skill downloads nothing: on each
use it only checks that the checkout is at the pinned commit and asks you to
set it up if it is not.

## Templates

For a new app the skill can start from a template if you have
[expo/exact-templates](https://github.com/expo/exact-templates) at its pinned
commit in `~/.exact/templates`. It passes `--exact2 <your checkout>` so the
template uses your pinned Exact. Without it, the skill uses Exact's plain
starter.

## Privacy

See [docs/privacy.md](docs/privacy.md). Terms: [LICENSE](LICENSE).
