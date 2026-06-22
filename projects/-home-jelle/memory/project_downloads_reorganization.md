---
name: downloads-reorganization-2026
description: Downloads folder cleanup completed 2026-06-19; new folder structure
metadata: 
  node_type: memory
  type: project
  originSessionId: 46c3accf-9af2-41ff-a930-d56bd1a121e6
---

## Downloads Folder Reorganization (2026-06-19)

**Status:** Complete and verified. All 547 files (~19GB) reorganized non-destructively.

### New Structure

| Location | What's there | Purpose |
|---|---|---|
| `~/Documents/` | 56GB: All PDFs, Word docs, Markdown, CSV, XLSX, emails | Invoices, proposals, task lists, accounting |
| `~/Projects/NG Talen/` | Design assets for NG Talen language training brand | Client project files |
| `~/Projects/Schaduwdoekkeuze/` | Design assets and research for shadow cloth ecommerce | Client project files |
| `~/Projects/Boudoir/` | Design assets for Boudoir | Client project files |
| `~/Projects/Studio Zonder Meer/` | Instagram stories and video assets | Client/brand project |
| `~/Projects/General Assets/` | Icons (SVG), design components, mockups | Shared design library |
| `~/Audio/` | 240MB: All m4a/mp3 recordings | Voice memos, conversations |
| `~/Models/` | 16GB: AI model weights (.safetensors) | Flux, Qwen model files |
| `~/Downloads/Installers/` | All .deb files, app packages | Software installers |
| `~/Downloads/.Archive/` | Fonts, old configs, logs, temp files, archives | Historical/utility items |
| `~/Downloads/Screenshots & Research/` | Website screenshots, Gemini/Flux images, research | Reference materials |

**Downloads reduced:** 19GB → 3.1GB (moved 16GB to organized homes)

### Key Decisions

- **Fonts:** Archived (Aptos TTF family) — can be installed to system later if needed
- **Model weights:** In dedicated ~/Models/ to keep them separate from project files
- **Archives:** Hidden in .Archive/ with leading dot to declutter main view
- **Screenshots:** Grouped together for reference but out of main Downloads flow
- **Duplicates:** All preserved (non-destructive), just organized by project

### To Remember For Next Time

No destructive deletions were made. If user wants to safely delete old projects or archives, they're now easy to find and audit.
