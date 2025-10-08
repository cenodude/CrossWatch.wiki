# FAQ

**Does two‑way conflict handling exist?**

Two‑way appears when both providers expose it. Source‑of‑truth and conflict policy are configurable globally; the pair decides the effective mode.

**It keeps trying to remove items. Why?**

Check `enable_remove` (global + feature). Ensure **Drop guard** isn’t tripping. Verify tombstones haven’t expired.

**Why don’t I see some feature tabs in the pair modal?**

Tabs only render when **both** providers support them.

**Is deleting history supported?**

No. History deletions are intentionally disabled.
