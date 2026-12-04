# Installing the OmniFire MCP server

OmniFire is a hosted (remote) MCP server. There is nothing to clone, build or run, and no API key is needed.

## Cline

Add this entry to `cline_mcp_settings.json`, keeping any servers that are already there:

```json
{
  "mcpServers": {
    "omnifire": {
      "type": "streamableHttp",
      "url": "https://mcp.omnifire.app/mcp",
      "oauthClient": { "clientId": "https://omnifire.app/oauth/clients/cline.json" }
    }
  }
}
```

Then ask the user to sign in: Cline opens the OmniFire sign-in page in the browser, and the server connects after they approve access. An OmniFire account is required.

To check the connection, call the `get_context` tool. It lists the user's workspaces.

## Other clients

Setup steps for each app: https://www.omnifire.app/features/ai-connections/
