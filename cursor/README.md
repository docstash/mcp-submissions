# DocStash

Cursor plugin that connects agents to [DocStash](https://docstash.ai) through its remote [Model Context Protocol](https://modelcontextprotocol.io/) server.

The home for what your AI makes.

DocStash gives your AI-generated pages, reports, and apps a single stable home. Create and stash documents directly from your agent and publish them at a permanent, shareable URL.

Stash HTML, Markdown, PDF, Word, Excel, code, and live apps (React, Vue, Three.js, and more)!

You can retrieve and iterate on your documents from any AI agent you've connected, no matter which one first created them. Every edit becomes a new version at the same URL.

## Install

1. Open **Cursor Settings and Plugins**.
2. Search for **DocStash**.
3. Click **Install**, then complete the DocStash sign-in prompt on first use.

Or run `/add-plugin docstash` in chat.

## MCP

```json
{
  "mcpServers": {
    "docstash": {
      "type": "http",
      "url": "https://mcp.docstash.ai"
    }
  }
}
```

## Authentication

DocStash uses standard MCP OAuth 2.1 with Dynamic Client Registration (RFC 7591), so Cursor registers itself and runs the browser sign-in automatically on the first tool call. There is no consumer key and no manual OAuth app setup. Tokens are user-scoped and revocable at any time from your DocStash settings.

## Security and data

Full tool list, OAuth scopes, and data handling: https://docstash.ai/security

Privacy and Terms: https://docstash.ai/legal
