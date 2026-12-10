<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 43872 · **Generated:** 2026-12-10T18:47:19.002Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "iOS compile" workflow getting cancelled on main since 2026-12-10
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **iOS compile** workflow (`.github/workflows/ios-compile.yml`) on `main` has been getting cancelled since 2026-12-10. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/48604042882 — dark (conclusion: `cancelled`), 2026-12-10 17:25 UTC
- Dark since: 2026-12-10 09:13 UTC (first run of the current streak)
- Job / step: `engine` → `Run the engine inside the app`
- Likely cause: Canceling since a higher priority waiting request for ios-compile-refs/heads/main exists

<details><summary>End of the job log</summary>

```
✓ Built build/ios/iphonesimulator/Runner.app
launched as 36235
{"step":"main"}
{"step":"guest root","absolute":true}
{"step":"status","phase":"notInstalled","bundled":"ios-1c566f8898fddfe0720fc2e3","node":"24.22.1","error":null}
{"step":"install","ms":28586,"phase":"installed","progressEvents":191}
{"step":"install again","ms":6116,"phase":"installed"}
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
