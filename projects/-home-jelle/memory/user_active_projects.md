---
name: active-projects
description: Active projects with CLAUDE.md guidance and their focus areas
metadata: 
  node_type: memory
  type: project
  originSessionId: 46c3accf-9af2-41ff-a930-d56bd1a121e6
---

## Active Projects (2026-06-19)

**LibreChat** (`~/LibreChat/`)
- Monorepo with separate workspaces: API (JS/legacy), packages (TS), Frontend (React)
- Strict code style: single-word filenames, functional-first, DRY, no `any` types
- Testing uses real dependencies, mocks only for external APIs
- Backend on :3080, frontend dev on :3090

**slsk-batchdl** (`~/slsk-batchdl/`)
- .NET 6.0 CLI for Soulseek P2P audio downloads
- Docker-deployed locally with mounted music library at `/music`
- Operational: watches playlists from config, maintains missing tracks list
- Has comprehensive setup docs in SETUP.md

**youtube-llm-insights** (`~/youtube-llm-insights/`)
- GitHub Actions-based project (runs Monday 08:00 UTC)
- API keys stored in GitHub secrets (YOUTUBE_DATA_API_V3, DEEPSEEK_API_KEY)
- User note: less experienced with Git/GitHub, needs guidance

**paper-test** (`~/paper-test/`)
- UI design project in Paper (design tool, accessed via MCP)
- NGTalen homepage design targeting artboard V5-0
- Specs in `.claude/docs/` (colors, typography, components, assets)

**Root CLAUDE.md**: Empty placeholder
