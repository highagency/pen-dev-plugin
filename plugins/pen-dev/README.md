# pen.dev

Design websites, app screens, dashboards and slides with your agent on a live
pen.dev canvas in your browser. You watch the design change as the agent
works, and can edit it yourself at any time.

## Install

The plugin works in Claude Code, Claude Desktop, and hosts that support Agent
Plugins, like Cursor, VS Code with GitHub Copilot, Codex and Kiro.

In Claude Code:

```sh
/plugin marketplace add highagency/pen-dev-plugin
/plugin install pen-dev@pen-dev
```

In Claude Desktop, add the marketplace `highagency/pen-dev-plugin` under
Settings → Plugins, then install `pen-dev`. In other hosts, add this
repository as a plugin marketplace or source.

The first time the agent uses pen.dev, it asks you to sign in to your pen.dev
account. Online agents must be available for your account.

If you added a `pen-dev` MCP server by hand before, like with
`claude mcp add … pen-dev`, remove it first. Your agent would keep using it
instead of the plugin's.

## Use

Ask your agent to design something, like "design a landing page for my bakery
in pen.dev".

When no pen.dev document is open, the agent gives you a link that opens a new
one. Agents with their own browser open it themselves. If you aren't signed in
to pen.dev there, the tab shows a four-digit code: the agent reads it, or asks
you to enter it. Keep the tab open while the agent works.

If the agent says no editor is connected, reload the pen.dev tab and ask it to
try again.
