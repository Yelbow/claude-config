---
name: MCP Google Sheets Setup
description: mcp-google-sheets is installed and configured for both Claude Code and Claude Desktop; includes Linux-specific disclaimer fix
type: project
originSessionId: e5e0ea70-733c-4003-b536-b97dc6d66079
---
mcp-google-sheets (https://github.com/xing5/mcp-google-sheets) is fully installed and working.

**Why:** User wanted Google Sheets access from Claude Code and Claude Desktop.  
**How to apply:** If user asks about Google Sheets tools or MCP issues, refer to this setup.

## Key file locations
- Credentials: `~/.config/mcp-google-sheets/credentials.json`
- Token: `~/.config/mcp-google-sheets/token.json`
- Full notes: `~/Documents/mcp-google-sheets-setup.md`

## Auth
- OAuth 2.0, Google account: pieterse96@gmail.com
- Token auto-refreshes; if broken, re-run auth flow (see notes file)

## Linux-specific fix applied
`~/.config/Claude/Helpers/disclaimer` was a broken stub (`exit 127`). Fixed to `exec "$@"` so Claude Desktop can actually spawn MCP servers. This fix is needed on Linux — if Claude Desktop is reinstalled or updated, this may reset and break local MCP servers again.

## Configured in
- `~/.claude/settings.json` (Claude Code CLI)
- `~/.config/Claude/claude_desktop_config.json` (Claude Desktop)
