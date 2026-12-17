# SpendCord plugin

SpendCord reads, explains and watches your cloud and AI bills. It reads each connected account's bill once a day, keeps
the history, and emails you about unusual days and budgets. This plugin connects Claude Code to SpendCord's MCP server and
adds one skill that describes SpendCord's tools.

You need a SpendCord workspace. It is free for 45 days, then $9 a month. The vendors SpendCord reads are listed on its
[vendors page](https://spendcord.com/vendors).

## What the plugin contains

- One remote MCP server, `spendcord`, at `https://mcp.spendcord.com/mcp`.
- One skill, `spendcord`: a short reference to SpendCord's tools, what each one answers and how they fit together.
- The plugin's name, description and icon.

## What it runs, sends and fetches

The plugin runs nothing on your machine and installs no package. It sends nothing on its own. Once you sign in, the only
traffic is Claude's own calls to `https://mcp.spendcord.com/mcp` and SpendCord's answers to them.

## Signing in

The first time Claude Code uses the server, your browser opens SpendCord's consent page, with nothing ticked: the
connection is read-only unless you tick a permission there. If you have no workspace yet, the same page lets you create one.
The [quickstart](https://spendcord.com/quickstart) shows each step.

## Privacy

SpendCord's [privacy notice](https://spendcord.com/privacy) says what it keeps and for how long. Vendor account access is
set up only on SpendCord's connect page. No tool takes a secret of any kind, so one typed into the conversation is never
used.

## Support

Write to support@spendcord.com.

## Licence

MIT. See the LICENSE file.
