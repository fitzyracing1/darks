<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16231 · **Generated:** 2027-01-02T12:36:41.080Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("UI Bundle Budget Nightly", "monitor-slack-link")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### UI Bundle Budget Nightly (`.github/workflows/ui-bundle-budget-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/53235371110 — dark (conclusion: `failure`), 2027-01-02 02:23 UTC
- Dark since: 2026-12-30 02:24 UTC (first run of the current streak)
- Job / step: `Bundle budget` → `Check bundle budgets`
- Likely cause: Error: Bundle budget exceeded: src/pages/ContextCenterPage/ContextCenterNewArticlePage/ContextCenterNewArticlePage.tsx statically loads the rich-text editor (tiptap), which only src/pages/ContextCenterPage/ContextCenter…

<details><summary>End of the job log</summary>

```
    at ModuleJobSync.runSync (node:internal/modules/esm/module_job:717:43)
    at node:internal/modules/esm/loader:383:11
    at TracingChannel.traceSync (node:diagnostics_channel:557:14)
    at ModuleLoader.importForEntryPoint (node:internal/modules/esm/loader:372:21)
    at Module.executeUserEntryPoint [as runMain] (node:internal/modules/run_main:184:34)
    at node:internal/main/run_main_module:33:47
Node.js v26.15.1
##[error]Process completed with exit code 1.
```

</details>

### monitor-slack-link (`.github/workflows/monitor-slack-link.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/53295546406 — dark (conclusion: `failure`), 2027-01-02 12:11 UTC
- Dark since: 2027-01-02 10:07 UTC (first run of the current streak)
- Job / step: `monitor-slack-link` → `Monitor Slack Link`
- Likely cause: RuntimeError: Monitoring failed with 2 error(s)

<details><summary>End of the job log</summary>

```
 🔥
Traceback (most recent call last):
  File "/home/runner/work/OpenMetadata/OpenMetadata/scripts/slack-link-monitor.py", line 100, in <module>
    main()
  File "/home/runner/work/OpenMetadata/OpenMetadata/scripts/slack-link-monitor.py", line 96, in main
    raise RuntimeError(f"Monitoring failed with {len(errors)} error(s)")
RuntimeError: Monitoring failed with 2 error(s)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
