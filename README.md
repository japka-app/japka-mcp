# Japka MCP Server: connect your budget to ChatGPT, Claude, Gemini, Grok and Perplexity

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.japka--app%2Fjapka-6C4CF5)](https://registry.modelcontextprotocol.io/v0/servers?search=com.japka-app/japka)
[![Claude Connectors](https://img.shields.io/badge/Claude-Connectors%20directory-4E33D1)](https://claude.ai/directory/connectors/japka)
[![Website](https://img.shields.io/badge/web-japka--app.com-6C4CF5)](https://japka-app.com)

**[Japka](https://japka-app.com)** is a free expense tracker and shared budget app for iPhone and Android. Its remote **MCP server** lets any AI chat answer questions about your real spending, income and shared feeds. Read-only.

```
https://japka-app.com/mcp
```

One URL for every client. Streamable HTTP + OAuth. Sign in to Japka, press **Allow**, then ask:

- *"How much did I spend on food last month?"*
- *"What were my 5 biggest expenses this month?"*
- *"What's my savings rate for the last 3 months?"*
- *"Am I within my monthly spending goal?"*
- *"What is my net worth, and how did it change?"*
- *"How much did Dana add to our shared feed this month?"*

![Japka in the Claude Connectors directory](images/claude-1.png)

## Contents

- [Quick setup by app](#quick-setup-by-app)
- [Developer tools (Claude Code, Cursor, VS Code, Gemini CLI)](#developer-tools)
- [Tools exposed](#tools-exposed)
- [Privacy and safety](#privacy-and-safety)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)

## Quick setup by app

| AI chat | Where to add Japka | Full guide |
|---|---|---|
| ChatGPT | Plugins → **+** → Add custom MCP server | [Connect ChatGPT to Japka](https://japka-app.com/guides/connect-chatgpt) |
| Claude | [Japka in the Claude directory](https://claude.ai/directory/connectors/japka) → Connect | [Connect Claude to Japka](https://japka-app.com/guides/connect-claude) |
| Gemini | Gemini on the web → Customize → Connectors → + Custom | [Connect Gemini to Japka](https://japka-app.com/guides/connect-gemini) |
| Grok | Settings → Connect Apps → Add a custom connector | [Connect Grok to Japka](https://japka-app.com/guides/connect-grok) |
| Perplexity | Plugins → Add custom → Add MCP connector | [Connect Perplexity to Japka](https://japka-app.com/guides/connect-perplexity) |

Menus change often. The hub guide stays current: **[How to add Japka to your AI chat](https://japka-app.com/guides/connect-ai-chat-mcp)**.

## Developer tools

Any client that supports remote MCP servers with OAuth works. The first call opens a browser to sign in.

**Claude Code**

```bash
claude mcp add --transport http japka https://japka-app.com/mcp
```

**Cursor** (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "japka": { "url": "https://japka-app.com/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "japka": { "type": "http", "url": "https://japka-app.com/mcp" }
  }
}
```

**Gemini CLI** (`~/.gemini/settings.json`)

```json
{
  "mcpServers": {
    "japka": { "httpUrl": "https://japka-app.com/mcp" }
  }
}
```

**MCP Inspector**

```bash
npx @modelcontextprotocol/inspector
# Transport: Streamable HTTP, URL: https://japka-app.com/mcp
```

Registry entry: [`server.json`](server.json) (`com.japka-app/japka`).

## Tools exposed

All tools are annotated `readOnlyHint: true`.

| Tool | What it does |
|---|---|
| `list_transactions` | Find transactions by date range, category, income/expense, or text in payee, title, note or location. Own and shared feeds, newest first. |
| `spending_summary` | Totals for a period: income, expenses, net, by category, by month and by feed owner. Japka sums on the server, so the AI never does the arithmetic. |
| `upcoming_payments` | Subscription renewals, next installments and future-dated entries. |
| `get_goals` | Weekly, monthly and yearly spending limits and income goals, in total and by category, with progress. |
| `net_worth` | All recorded income minus all expenses since your first transaction, month by month. |

![Claude answering a food spending question with Japka data](images/claude-3.png)

## Privacy and safety

- **Read-only.** The AI can never add, edit or delete transactions.
- **You decide.** Nothing connects until you sign in and press Allow.
- **Only on demand.** Data is read when a question needs it, never in the background.
- **Disconnect any time** in your AI chat's settings. Deleting your Japka account revokes every connection.

Data the AI reads goes to that AI provider under its privacy policy. Japka's side: [privacy policy](https://japka-app.com/privacy). Want everything on your phone instead? Use the [on-device AI budget assistant](https://japka-app.com/guides/private-ai-budget-assistant).

## Troubleshooting

- **No custom connector option.** Plan or workspace may block it. On work accounts ask an admin.
- **AI answers without your data.** Turn Japka on in the chat's tools/connectors menu.
- **Wrong or empty numbers.** Sign in with the same Google, Apple or email account you use in the app.
- **"Japka usage limit reached".** Fair-use limit. Wait a bit and retry.
- **Sign-in window doesn't open.** Allow pop-ups for the AI chat's site.

## FAQ

**What is MCP?**
[Model Context Protocol](https://modelcontextprotocol.io), an open standard that lets AI assistants connect to apps and read data you allow.

**Is it free?**
The Japka app is free. The MCP connection is part of Japka Premium.

**Which AI chats work?**
ChatGPT, Claude, Gemini, Grok, Perplexity, and any client with remote MCP + OAuth.

**Where do I get Japka?**
[japka-app.com](https://japka-app.com) links to the App Store and Google Play. New? Start with [your first week in Japka](https://japka-app.com/guides/getting-started).

## Links

- Website: <https://japka-app.com>
- All guides: <https://japka-app.com/guides>
- Claude directory: <https://claude.ai/directory/connectors/japka>
- LinkedIn: <https://www.linkedin.com/company/japka-app>
- Support: hello@japka-app.com

This repo holds docs only. The server is hosted by Japka; source is not public.
