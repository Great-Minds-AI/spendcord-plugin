# SpendCord plugin

SpendCord lets your own agent read, explain and watch your cloud and AI bills. It reads each connected account's bill once
a day, keeps the history, and emails you about unusual days and budgets. This plugin connects Claude Code to SpendCord's
MCP server and adds one skill that describes SpendCord's tools.

You need a SpendCord workspace. It is free for 45 days, then $9 a month. The vendors SpendCord reads are listed on its
[vendors page](https://spendcord.com/vendors).

## What the plugin contains

- `.mcp.json` declares one remote MCP server, `spendcord`, at `https://mcp.spendcord.com/mcp`, over Streamable HTTP.
- `skills/spendcord/SKILL.md` is a short reference to SpendCord's tools: what each one answers and how they fit together.
- `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` name and describe the plugin.

## What it runs, sends and fetches

The plugin runs no script, hook or local process, and installs no package. It sends nothing on its own. Once you sign in,
the only traffic is your agent's own calls to `https://mcp.spendcord.com/mcp` and SpendCord's answers to them.

## Install and sign in

In Claude Code:

```
/plugin install spendcord --marketplace Great-Minds-AI/spendcord-plugin
```

Then type `/mcp`, pick spendcord and sign in. Your browser opens SpendCord's consent page, with nothing ticked: your
agent gets read-only access unless you tick a permission there. No token is needed. If you have no workspace yet, the
same page lets you create one.

## Other clients

Any MCP client that can sign in to a remote server can use the same address, `https://mcp.spendcord.com/mcp`, as a
remote Streamable HTTP server. It needs no plugin and no token.

## Privacy

SpendCord's [privacy notice](https://spendcord.com/privacy) says what it keeps and for how long. Credentials for vendor accounts are entered only on SpendCord's connect page: no tool takes a key, token or password, so one typed into the conversation is never used.

## Support

Write to support@spendcord.com.

## Licence

MIT. See `LICENSE`.
