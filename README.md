# Apollo Exporter for Claude Code

Export Apollo.io people and company searches to CSV straight from Claude Code. Paste an Apollo search URL and ask in plain words: Claude counts it live, splits searches over 12,000 results, runs the export with emails and phone numbers, reads the rows for you, and hands you the CSV link.

This plugin connects Claude Code to the [Apollo Exporter MCP server](https://mcp.apolloexporter.com) with your own API key. Exports use your Apollo Exporter credits, exactly as in the dashboard.

## Install

You need an Apollo Exporter account and an API key: [dashboard.apolloexporter.com](https://dashboard.apolloexporter.com) → **Developers** → **API keys** → **Create key**. Make one key just for Claude, so you can revoke it on its own.

Start Claude Code (`claude`) and run:

```
/plugin marketplace add hasanrahman00/apollo-exporter-claude-plugin
/plugin install apollo-exporter@apollo-exporter
```

Claude Code asks for your API key once and keeps it in your system's secure storage, never in a settings file. Run `/mcp` to check that `apollo-exporter` is connected.

Prefer no plugin? Add the server directly, with your key in place of `YOUR_API_KEY`:

```
claude mcp add --transport http apollo-exporter https://api.apolloexporter.com/mcp --header "Authorization: Bearer YOUR_API_KEY"
```

## Try it

- How many Apollo Exporter credits do I have?
- How many people are in this Apollo search? `<paste an Apollo URL>`
- Export 1,000 rows of this search with emails. Call the file cfos_texas.
- This search has 40,000 people. Split it by US state and export it as one file.
- How far along is cfos_texas? Give me the CSV link when it's done.
- Read my newest export and list the 20 best-fit VPs of Sales at SaaS companies.

## Tools

12 tools: account and credits, live count, split a big search, get a split, start an export, export a split as one file, list exports, get an export, read rows, CSV download link, stop and re-run. Each one is documented at [mcp.apolloexporter.com/tools](https://mcp.apolloexporter.com/tools).

## Pricing

Counting and splitting are free. Exports cost credits per row (1 credit = $0.003): see [apolloexporter.com/pricing](https://apolloexporter.com/pricing). Claude checks your balance before a big export.

## Change or remove the key

Revoke a key at any time in the dashboard (Developers → API keys). To give the plugin a new key, uninstall it and install it again inside Claude Code:

```
/plugin uninstall apollo-exporter@apollo-exporter
/plugin install apollo-exporter@apollo-exporter
```

## Help

- Docs: [mcp.apolloexporter.com](https://mcp.apolloexporter.com)
- Troubleshooting: [mcp.apolloexporter.com/troubleshooting](https://mcp.apolloexporter.com/troubleshooting)
- Support: [support@apolloexporter.com](mailto:support@apolloexporter.com)
- Privacy: [apolloexporter.com/privacy](https://apolloexporter.com/privacy)

Apollo Exporter is an independent product of Talvexio LLC and is not affiliated with or endorsed by Apollo.io.
