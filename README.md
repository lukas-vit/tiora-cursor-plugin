# Tiora plugin for Grok Build

Thin Grok Build Marketplace packaging for [Tiora](https://www.tiora.cz) QA test management. Connects Grok Build to the hosted Hybrid MCP server at `https://www.tiora.cz/mcp`. Cursor is now the Grok Build desktop app.

This repository is **connector packaging only** (manifest, MCP URL, skill, assets). The Tiora product application remains proprietary.

Docs: [https://www.tiora.cz/docs/mcp](https://www.tiora.cz/docs/mcp)

## Install

### After Marketplace listing

Install **Tiora** from the [Grok Build Marketplace](https://cursor.com/marketplace), then complete OAuth when prompted.

### Manual remote MCP

Paste into project `.cursor/mcp.json` or `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "tiora": {
      "url": "https://www.tiora.cz/mcp",
      "auth": {
        "CLIENT_ID": "https://cursor.com",
        "scopes": ["read", "write", "offline_access"]
      }
    }
  }
}
```

Grok Build needs `auth.CLIENT_ID` (URL-only config fails dynamic client registration). Then Authenticate when Grok Build prompts for OAuth. The grant binds **one Workspace**. Your Tiora role still applies.

## What you can do

- List Projects and Test Cases (folder, label, lifecycle filters)
- Search Tests, Test Runs and Defects
- Create and revise Test Cases
- Create Test Runs and record outcomes
- File and update Defects

Tiora does not run tests. It stores cases and the results you or the agent report.

Prefer Artifact Keys (for example `PAY-T7`, `PAY-R3`). Do not invent a Workspace id. Prefer `get_test_run` summary detail for large runs.

See the bundled `skills/get-started` skill for the core workflow.

## Privacy and terms

- [Privacy](https://www.tiora.cz/en/privacy)
- [Terms](https://www.tiora.cz/en/terms)
- [Support](https://www.tiora.cz/en/support)

## License

MIT for this packaging repository. Tiora the product is proprietary. See [tiora.cz](https://www.tiora.cz).

## Publish

Submit this repository at [cursor.com/marketplace/publish](https://cursor.com/marketplace/publish).
