---
name: todo-issues
description: Open issues and bugs to investigate next session
metadata: 
  node_type: memory
  type: project
  originSessionId: 85afe492-05ee-447a-a76f-7e92907c3148
---

## Open Issues (as of 2026-06-15)

### 1. yt-dlp broken inside Docker
yt-dlp doesn't work from inside the Docker container. Before integrating further into the system, test it on a single song first to confirm it works in the container environment.
**Why:** The [YT] fallback feature is built but untested in Docker — could be a PATH, binary, or network issue inside the container.
**How to apply:** Don't assume yt-dlp works in Docker. Start with a manual `docker exec` test on one song before any broader rollout.

### 2. Incorrect songs being downloaded
Some downloaded songs don't match the expected title/artist — they're wrong tracks that somehow pass the matching logic.
**Why:** Unknown root cause; could be overly loose string matching or result ranking issues in `ResultSorter` / `FileConditions`.
**How to apply:** Reproduce with a known bad example, then trace through `Searcher.cs` and `ResultSorter` to see why the wrong result ranked highest.

### 3. Songs skipped despite being findable on Soulseek
Many songs that could be found on Soulseek aren't being downloaded. Suspected cause: they were in a wait queue and timed out, after which the system marks them as not found.
**Why:** Queue wait behavior may cause false negatives — tracks get marked `NotFoundLastTime` when they were actually available but queued.
**How to apply:** Investigate how queue timeouts interact with `Track.State` transitions. May need to distinguish "queue timeout" from "genuinely not found."
