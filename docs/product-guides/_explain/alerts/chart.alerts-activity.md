Alerts fired per interval, stacked or lined by severity, for the selected window.

### How it's calculated

- Served by `GET /api/v1/alerts/history` (same window snapshot as Alerts Fired and Resolution Time).
- Each bucket counts new alerts by severity, in the bucket where they were first raised, including alerts that later resolved. A condition that recurs soon after its alert auto-closed (within 60 minutes for most alerts, up to 6 hours for some per-query and per-session alerts) reopens that alert instead of raising a new one, so it does not add to a later bucket.
- Only **Low, Medium, High and Critical** have a series. The history query's severity list stops at Low, so Info and Best Practice firings are excluded from this chart and do not count toward Low.
- Gaps appear for buckets before `monitoringStartedAt` when that timestamp is known: a bucket that predates monitoring renders as a break in the line rather than a measured zero.

### Reading it

Use this for "what severity drove the noise," not "what is open now." The **visible title is Alerts Activity**. Alerts History (raised/resolved) answers backlog motion; this card answers firing mix. A break in the line means "not monitored yet", while a plotted zero means "monitored, nothing fired".
