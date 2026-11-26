# `bookcraft-mcp` (L2 Dual-Mode CLI & MCP Stdio Server)

Unified headless binary (`bookcraft-cli`) serving both human/script CLI commands (`--json` on every verb) and the Model Context Protocol (`MCP 2026-07-28`) `stdio` server (30 tools).

```powershell
bookcraft-cli --library "D:\Books\Calibre Library" status
bookcraft-cli --library "D:\Books\Calibre Library" search --query "dune" --json
bookcraft-cli --library "D:\Books\Calibre Library" convert --id 42 --from EPUB --to txt --out-dir .\outbox
bookcraft-cli mcp
```
