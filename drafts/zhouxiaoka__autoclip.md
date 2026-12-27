<!-- dark-draft: zhouxiaoka/autoclip -->
<!-- draft-state: ready -->
# Upstream issue draft: zhouxiaoka/autoclip

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/zhouxiaoka/autoclip/issues/new
- **Stars:** 25268 · **Generated:** 2026-12-27T00:52:20.466Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Ingest app feedback" workflow failing on main since 2026-12-27
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Ingest app feedback** workflow (`.github/workflows/ingest-feedback.yml`) on `main` has been failing since 2026-12-27. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/zhouxiaoka/autoclip/actions/runs/52032611710 — dark (conclusion: `failure`), 2026-12-27 00:37 UTC
- Dark since: 2026-12-27 00:37 UTC (first run of the current streak)
- Job / step: `ingest` → `Ingest`
- Likely cause: PostHog HTTP 504: {"type":"server_error","code":"query_timeout","detail":"Query has hit the max execution time before completing. See our docs for how to improve your query performance. You may need to materialize.","a

<details><summary>End of the job log</summary>

```
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
4acdc2d88a7c294f5f3be3b1a2df9315574a5e26
(node:2640) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
(Use `node --trace-deprecation ...` to show where the warning was created)
Successfully set up CPython (3.11.18)
PostHog HTTP 504: {"type":"server_error","code":"query_timeout","detail":"Query has hit the max execution time before completing. See our docs for how to improve your query performance. You may need to materialize.","a
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining autoclip!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
