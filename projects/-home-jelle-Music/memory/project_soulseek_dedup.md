---
name: project-soulseek-dedup
description: Agreed approach for deduplicating Soulseek downloads against existing ~/Music collection
metadata: 
  node_type: memory
  type: project
  originSessionId: aa40c532-b1df-4993-85ce-bfdabb318446
---

Agreed simple dedup strategy for Soulseek downloads folder inside ~/Music.

**Core rule:** Soulseek downloads folder = anchor (already cued). Duplicates in other ~/Music folders get deleted. Soulseek folder is never touched.

**Steps:**
1. `rsync -av ~/Music/ /media/usb/Music-backup/` — backup first
2. Use Czkawka "Similar Music" mode: Soulseek folder vs rest of ~/Music
3. Delete duplicates from the OTHER folders only, never from Soulseek
4. Configure slsk-batchdl with --skip-existing (or equivalent) so it never re-downloads tracks already in the collection

**Why:** Cues are already set on Soulseek files. Removing duplicates elsewhere is safe. Rekordbox pointers stay intact.

**Watch out for:** Czkawka matching remixes/edits as same track — confirm by ear.
