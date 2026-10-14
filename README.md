# Tiora Cursor plugin

Thin Cursor Marketplace packaging for [Tiora](https://www.tiora.cz) QA test management. Connects Cursor to the hosted Hybrid MCP server at `https://www.tiora.cz/mcp`.

This repository is **connector packaging only** (manifest, MCP URL, skill, assets). The Tiora product application remains proprietary.

## Install

### After Marketplace listing

Install **Tiora** from the [Cursor Marketplace](https://cursor.com/marketplace), then complete OAuth when prompted.

### Manual remote MCP

Add to Cursor MCP settings:

```json
{
  "mcpServers": {
    "tiora": {
      "url": "https://www.tiora.cz/mcp"
    }
  }
}
```

Then authenticate; the grant binds **one Workspace**. Your Tiora role still applies.

## What you can do

- Search Tests, Test Runs, and Defects
- Create and revise Test Cases
- Create Test Runs and record outcomes
- File and update Defects

Prefer Artifact Keys (for example `PAY-T12`, `PAY-R3`). Do not invent a Workspace id.

See the bundled `skills/get-started` skill for the core workflow.

## Privacy and terms

- [Privacy](https://www.tiora.cz/privacy)
- [Terms](https://www.tiora.cz/terms)
- [Support](https://www.tiora.cz/support)

## License

MIT for this packaging repository. Tiora the product is proprietary — see [tiora.cz](https://www.tiora.cz).

## Publish

Submit this repository at [cursor.com/marketplace/publish](https://cursor.com/marketplace/publish).
