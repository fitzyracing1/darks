<!-- dark-draft: libracoder/kiri -->
<!-- draft-state: ready -->
# Upstream issue draft: libracoder/kiri

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/libracoder/kiri/issues/new
- **Stars:** 18913 · **Generated:** 2026-12-24T12:38:57.998Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "UI tests" workflow getting cancelled on main since 2026-12-24
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **UI tests** workflow (`.github/workflows/ui-tests.yml`) on `main` has been getting cancelled since 2026-12-24. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/libracoder/kiri/actions/runs/51572721440 — dark (conclusion: `cancelled`), 2026-12-24 11:11 UTC
- Dark since: 2026-12-24 11:11 UTC (first run of the current streak)
- Job / step: `ui` → `Run the page tests in headless Chrome`
- Likely cause: The job has exceeded the maximum execution time of 15m0s

<details><summary>End of the job log</summary>

```
  PASS uz: the update-first screen fits 760x480
  PASS pl: the update-first screen fits 760x480
  PASS pt-BR: the update-first screen fits 760x480
  PASS ro: the update-first screen fits 760x480
  PASS sq: the update-first screen fits 760x480
  PASS sl: the update-first screen fits 760x480
  PASS fi: the update-first screen fits 760x480
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining kiri!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
