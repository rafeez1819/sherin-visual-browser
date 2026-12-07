# sherin-visual-browser

# SHERIN Visual Research Browser

A worker-based browser-automation harvester. Instead of calling limited APIs that
return only abstracts, it opens the real websites (PubMed / PMC, Internet Archive)
in a real Chromium browser, navigates like a human researcher, and takes what a
human could take: full article pages, PMC full text, and free PDF/TXT downloads.

## Install (once)

You need Node.js 18+ on the machine. Then, in this folder:

```
npm run setup
```

This installs Playwright and a private Chromium build.

## Run

```
node visual_browser.js "CRISPR" 20
node visual_browser.js "black holes" 10
```

- First argument: topic.
- Second: how many articles to visit (default 20).

Output goes to `harvest/<timestamp>/`:

- `capsules.jsonl` — one JSON line per capsule, with SHA-256 fingerprint
  (`fp`), matching the shell collector's fingerprint scheme.
- `pdfs/` — downloaded free PDF/TXT files.

## What it captures per PubMed article

Title, authors, journal, full abstract, and — when a free PMC copy exists —
the complete PMC full text (all sections: methods, results, tables as text,
references), plus free PDF/TXT downloads for Internet Archive items.

## Why the politeness rules stay in

These are not someone else's restrictions, they are ours, and they are what
keeps the visual browser unblocked long-term:

1. **robots.txt checked before every host and every deep page.**
2. **Random 1.5–4 s pacing** between page loads, like a reading human.
3. **2 workers max** (configurable) so we never hammer a server.
4. **Open-access full text only.** Paywalled pages are read (title/abstract)
   but their locked content is not extracted. Free data only, from the front door.

The strategy for "no one can block us" is exactly this: behave better than the
bad bots, so publishers have no reason to add restrictions for us.

## Next steps (proposals)

- Add sources: DOAJ, arXiv HTML listing pages, Gutenberg browse pages.
- Screenshot-based page vision (keep page screenshots for audit).
- Feed capsules into `sherin_knowledge.db` via the existing Step 2 staging gate,
  so Defender adjudication still applies to everything the visual browser brings.

## Python worker + adapter layer (added 2026-12-07)

- `visual_browser.py` — Python/Playwright worker (async, robots.txt gate,
  3 s pacing, hash + provenance per item, and it STOPS on 403/429 instead of
  evading). Run: `python visual_browser.py`.
- `adapters.py` — the Planner + adapter layer:
  - Adapters: Europe PMC (OA full-text XML), arXiv (official API), Internet
    Archive (metadata + free text files).
  - Planner picks the fastest legitimate route per item: **api first**
    (official free endpoints, no block risk), **browser as fallback** when the
    page must be read like a human (rendered text / PDF links).
  - One gate for both routes: robots.txt, honest UA, rate limit, open access only.
  - Uniform capsule shape (`fp`, `route`, `provenance`) in `capsules.jsonl`,
    ready for the Step 2 staging/Defender gate.
  - Run: `python adapters.py "CRISPR" 5`
- Local model (Ollama) step is planned next: read `capsules.jsonl`, structure
  each capsule into the Step 2 store schema.

