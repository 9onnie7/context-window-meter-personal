# 2026-12-18 — v1.1.9 unified model catalogs

- v1.1.8 rejected Work catalogs and filtered Work slugs. The missing legacy
  GPT-6.2 Thinking slug also had no historical fallback.
- The existing passive catalog observer now keeps independent Chat and Work
  snapshots, accepts exact Work slugs, and refuses conflicting references.
  Historical provenance is exposed only for the exact legacy Thinking slug.
- Updated the panel's source text, synthetic tests, privacy docs, README,
  and version metadata. No style, request, permission, or storage changes.
- Node tests: 24 baseline, 26 candidate. Syntax and Git diff checked.
  Real Windows Chrome acceptance and publication are pending.
