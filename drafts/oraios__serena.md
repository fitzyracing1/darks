<!-- dark-draft: oraios/serena -->
<!-- draft-state: ready -->
# Upstream issue draft: oraios/serena

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/oraios/serena/issues/new
- **Stars:** 32465 · **Generated:** 2026-12-23T06:44:08.805Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Scorecard supply-chain security", "Build and Push Docker Images")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Scorecard supply-chain security (`.github/workflows/scorecard.yml`)

- Latest run on `main`: https://github.com/oraios/serena/actions/runs/51214961664 — dark (conclusion: `failure`), 2026-12-23 01:06 UTC
- Dark since: 2026-12-23 01:06 UTC (first run of the current streak)
- Job / step: `Scorecard analysis` → `Run analysis`
- Likely cause: 2026/12/23 01:06:36 scorecard had an error: repo unreachable: GET https://api.github.com/repos/oraios/serena: 503 No server is currently available to service your request. Sorry about that. Please try resubmitting your …

<details><summary>End of the job log</summary>

```
Event / repo information:
Event file: /github/workflow/event.json
Event name: push
Fork repository: false
Private repository: false
Publication enabled: false
Default branch: main
2026/12/23 01:06:36 scorecard had an error: repo unreachable: GET https://api.github.com/repos/oraios/serena: 503 No server is currently available to service your request. Sorry about that. Please try resubmitting your …
```

</details>

### Build and Push Docker Images (`.github/workflows/docker.yml`)

- Latest run on `main`: https://github.com/oraios/serena/actions/runs/51214961569 — dark (conclusion: `failure`), 2026-12-23 01:06 UTC
- Dark since: 2026-12-23 01:06 UTC (first run of the current streak)
- Job / step: `build-and-push` → `Extract metadata`
- Likely cause: No server is currently available to service your request. Sorry about that. Please try resubmitting your request and contact us if the problem persists.

<details><summary>End of the job log</summary>

```
builder-119e606d-e5ba-47d2-8a6e-6df708c8639e0: v0.35.2
Logging into ghcr.io...
(node:2698) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
(Use `node --trace-deprecation ...` to show where the warning was created)
Login Succeeded!
(node:2720) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
(Use `node --trace-deprecation ...` to show where the warning was created)
##[error]No server is currently available to service your request. Sorry about that. Please try resubmitting your request and contact us if the problem persists.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining serena!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
