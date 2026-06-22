---
name: GigHound project status
description: Current build state of GigHound and outstanding tasks
type: project
originSessionId: 5a4261e8-6e50-4fe7-b17e-d42c731b4704
---
GigHound is a Python async freelance job scout that scrapes 4 platforms, filters with DeepSeek AI, and emails a daily digest.

**Why:** Jelle wants automated daily discovery of relevant freelance web/WordPress jobs without manually checking each platform.

## What's working
- Full pipeline: scrape → deduplicate → DeepSeek filter → email digest
- **Sitedeals.nl**: fully working, confirmed 20 results / 6 relevant in dry-run. All jobs already seen (seen_jobs.json has them), so 0 new returned.
- DeepSeek filter works correctly — good relevance judgement + Dutch reply openers
- State deduplication (seen_jobs.json) works
- Gmail SMTP mailer works
- `.env` is configured with real credentials (DeepSeek + Gmail)
- `.venv` set up with all deps installed (playwright, openai, python-dotenv)
- Stealth via `page.add_init_script()` (navigator.webdriver patch)

## What's broken / unverified

### Freelance.nl — session expired (again)
- In the main scraper, it appeared to reach "Zoeken" page (URL showed /zoeken, not /inloggen), but a dedicated debug script confirmed it IS redirecting to /inloggen.
- The session cookies in sessions/freelancenl/ are stale.
- **Fix:** `python setup_sessions.py --platform freelancenl` — opens browser for manual login, saves session.

### LinkedIn — session valid, but no post permalink links in DOM
- Session is valid (title "Zoeken | LinkedIn", actual post content visible in page text)
- Search for "wordpress website gezocht" in past week returned only 1 result (Kim Kramer looking for a freelance dev)
- **Critical issue:** LinkedIn no longer includes post permalink links (`/posts/` or `activity-`) in search result HTML
  - Only profile links (`/in/kim-kramer-ab3680199/`) appear in the rendered DOM
  - 7x `li._195bcb7d` elements are present but were not yet examined
  - Post content IS in `document.body.innerText` (confirmed Kim Kramer's full text visible)
- **Next step:** Parse `li._195bcb7d` elements with BeautifulSoup or JS to extract post cards and find their links. May need to use profile link as fallback URL, or find a way to get post permalink from within the card.
- Debug scripts created: `/home/jelle/gighound/debug_linkedin.py`, `/home/jelle/gighound/debug_freelancenl.py`
- Full HTML dumps saved at: `/tmp/linkedin_dump.html`, `/tmp/freelancenl_dump.html` (tmp — won't survive reboot)

### Upwork — Cloudflare not bypassed
- Even with session + stealth JS, CF challenge blocks the scraper
- Deferred for now

## Session dirs present
sessions/ contains: briefs, fiverr, freelancer, freelancenl, linkedin, sitdeals, upwork
- briefs, fiverr, freelancer have session dirs but are NOT in config.py — unknown origin, possibly from earlier experiments.

## How to apply
When resuming:
1. Examine `li._195bcb7d` elements in LinkedIn dump — check if they are post cards and what links they contain
2. Rewrite LinkedIn scraper to target those elements instead of `a[href*='/posts/']`
3. Refresh Freelance.nl session with `python setup_sessions.py --platform freelancenl`
4. Decide whether to add briefs/fiverr/freelancer platforms to config
