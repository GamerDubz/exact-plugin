# Privacy

This plugin has no server and collects nothing. It reads and stores no personal
data and retains nothing. The skill runs through the user's agent on their machine, which touches the
network only to:

- read your Exact checkout and run its commands locally, which may use the
  network for whatever that pinned commit's own tools fetch;
- open an issue on `github.com/expo/exact`, or send an Exact authoring diary
  to Expo with `exact feedback send`, only when the user asks for it and
  approves what is sent first.

The skill never downloads or installs Exact; you set it up yourself.
The plugin ships no hooks, scripts or MCP server, runs nothing in the background, and never
updates Exact on its own. Platform SDKs (Xcode, Android SDK) are never
installed by this plugin.

Your agent's model provider sees what your agent sends it, under its own policy.

It is a developer tool, not intended for users under 18.

Questions: [open an issue](https://github.com/GamerDubz/exact-plugin/issues).
