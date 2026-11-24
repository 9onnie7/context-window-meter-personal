# 2026-11-24 — v1.1.8 dynamic Chat catalog references

The previous cache only recognized `gpt-6-thinking`, so the GPT-6.2 Thinking
mapping showed Unknown despite an observed Chat catalog reference of 262144.

- `page_script.js` indexes validated Chat catalog values by exact slug and
  replaces the snapshot on recognizable Chat responses. Work or unrecognized
  responses do not change it. Catalog updates reuse current mapping counts.
- `test/tracker.test.js` covers exact matching, invalid and duplicate entries,
  stale references, response ordering, and SPA replay protection.
- Updated README, PRIVACY, docs/index, and version metadata. No UI, permissions,
  dependency, or network behavior changes.

Baseline: 23 tests passed. Candidate: 24 tests passed. Real Windows Chrome
acceptance is pending; nothing pushed, tagged, or published.
