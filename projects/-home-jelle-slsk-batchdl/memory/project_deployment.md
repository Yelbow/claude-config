---
name: project-deployment
description: How this sldl instance is deployed and the key operational invariants
metadata: 
  node_type: memory
  type: project
  originSessionId: 4edcb5fa-2e10-40d9-b01c-5f498c7fd2fa
---

Deployed as a Docker container (`docker-compose.yml`). Music library at `/home/jelle/Music` (→ `/music` in container). Playlists driven by `config/download-playlists.sh` + `config/playlists.txt` (format: `URL | Name`). Each playlist downloads to `/music/<Name>/` with its own `.index.sldl`.

**Key invariant:** every track is either downloaded (anywhere under `/music/`) or in `/music/<Name>/missing.txt`. Enforced by `--skip-music-dir /music` and `log-failed.sh` (called via `on-complete "2:s:..."`).

**Why:** `--skip-music-dir /music` prevents re-downloading tracks already in the collection in any format. `log-failed.sh` writes failed tracks to `missing.txt`; uses `mkdir -p` so the directory is created even if no tracks have been downloaded yet.

**How to apply:** when debugging missing tracks or download issues, check `.index.sldl` for track state and `missing.txt` for logged failures. Run `download-playlists.sh full` to retry stuck tracks (drops `--skip-not-found`).
