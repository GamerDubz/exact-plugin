# Privacy

This plugin has no server and collects nothing. It reads and stores no personal
data and retains nothing. The skill runs through the user's agent on their machine, which touches the
network only in steps the user starts:

- the one-time setup, which clones `github.com/expo/exact` at the commit pinned
  in [`skills/exact/SKILL.md`](../skills/exact/SKILL.md) and runs that commit's
  own `setup`, which downloads the toolchains and dependencies that commit locks
  (Rust toolchains, Bun packages, Binaryen, Hermes bundles, crates, Playwright
  Chromium);
- installing missing prerequisites (rustup, Bun) by following their official
  instructions, done by the user;
- cloning `github.com/expo/exact-templates` at its pinned commit, only when the
  user starts a new app from a template and agrees to the download;
- opening an issue on `github.com/expo/exact`, only when the user asks for it
  and approves the text first.

The plugin ships no hooks or scripts, runs nothing in the background, and never
updates Exact on its own. Platform SDKs (Xcode, Android SDK) are never
installed by this plugin.

Your agent's model provider sees what your agent sends it, under its own policy.

It is a developer tool, not intended for users under 18.

Questions: [open an issue](https://github.com/GamerDubz/exact-plugin/issues).
