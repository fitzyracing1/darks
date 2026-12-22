<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 9384 · **Generated:** 2026-12-22T18:36:40.640Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Publish Images" workflow failing on main since 2026-12-22
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Publish Images** workflow (`.github/workflows/publish-images.yml`) on `main` has been failing since 2026-12-22. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/51088530646 — dark (conclusion: `failure`), 2026-12-22 14:55 UTC
- Dark since: 2026-12-22 14:55 UTC (first run of the current streak)
- Job / step: `ueba (arm64)` → `Run docker/metadata-action@dc802804100637a589fabce1cb79ff13a1411302`
- Likely cause: No server is currently available to service your request. Sorry about that. Please try resubmitting your request and contact us if the problem persists.

<details><summary>End of the job log</summary>

```
  "name": "builder-e75c515a-92b7-445f-9e3b-f14996f3e51a",
  "driver": "docker-container",
  "lastActivity": "2026-12-22T15:00:40.000Z"
}
builder-e75c515a-92b7-445f-9e3b-f14996f3e51a0: v0.35.2
Logging into ghcr.io...
Login Succeeded!
##[error]No server is currently available to service your request. Sorry about that. Please try resubmitting your request and contact us if the problem persists.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
