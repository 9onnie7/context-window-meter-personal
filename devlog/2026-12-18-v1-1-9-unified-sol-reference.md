# 2026-12-18 — Unified GPT-6.2 Sol conversation reference

- The unpublished unified-catalog candidate supported Work records, but active
  message metadata could overwrite the conversation default, and Instant's
  exact catalog value was used directly as the badge denominator.
- Keep the exact catalog values and apply a separate Thinking reference policy
  for GPT-6.2 Sol Chat. Missing or conflicting current Thinking data is Unknown.
  Explicit picker metadata overrides the conversation default; assistant
  execution is tracked separately. Reuse counts on model or catalog changes.
- Guard late responses and omit conversation paths from diagnostics. Updated
  the two scripts, Node regression tests, and the reference/privacy docs.
- The user confirmed Windows Chrome acceptance of the unified Sol candidate
  and authorized the v1.1.9 stable release. This records user acceptance;
  no additional browser test run is claimed.
