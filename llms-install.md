# Installing Dog Groomer Pack (remote MCP server, no install needed)

Dog Groomer Pack is a hosted remote MCP server. There is nothing to download, build or run, and no API key.

Add this to the MCP settings file (in Cline: MCP Servers, Configure, then cline_mcp_settings.json):

```json
{
  "mcpServers": {
    "dog-groomer-pack": {
      "type": "streamableHttp",
      "url": "https://dog-groomer-pack.nerolabs.workers.dev/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Save the file. The server's tools appear straight away. To check it works, ask the assistant to list the server's tools.

Docs: https://dog-groomer-pack.nerolabs.workers.dev/docs
