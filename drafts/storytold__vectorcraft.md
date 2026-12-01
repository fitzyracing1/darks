<!-- dark-draft: storytold/vectorcraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/vectorcraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/vectorcraft/issues/new
- **Stars:** 12226 · **Generated:** 2026-12-01T01:12:16.654Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("SonarCloud", "Affinity 3 corpus")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### SonarCloud (`.github/workflows/sonarcloud.yml`)

- Latest run on `main`: https://github.com/storytold/vectorcraft/actions/runs/46529301234 — dark (conclusion: `failure`), 2026-11-30 22:39 UTC
- Dark since: 2026-11-30 12:22 UTC (first run of the current streak)
- Job / step: `sonarcloud / Build instrumented test archive` → `Build instrumented test archive`
- Likely cause: Compiling vectorcraft-web v0.25.1 (/home/runner/work/vectorcraft/vectorcraft/apps/vectorcraft-web)

<details><summary>End of the job log</summary>

```
   Compiling vectorcraft-ui-egui v0.25.1 (/home/runner/work/vectorcraft/vectorcraft/crates/ui-egui)
   Compiling vectorcraft v0.25.1 (/home/runner/work/vectorcraft/vectorcraft/apps/vectorcraft)
   Compiling vectorcraft-engine v0.25.1 (/home/runner/work/vectorcraft/vectorcraft/crates/engine)
   Compiling vectorcraft-testkit v0.25.1 (/home/runner/work/vectorcraft/vectorcraft/crates/testkit)
   Compiling vectorcraft-mcp v0.25.1 (/home/runner/work/vectorcraft/vectorcraft/crates/mcp)
   Compiling vectorcraft-cli v0.25.1 (/home/runner/work/vectorcraft/vectorcraft/apps/vectorcraft-cli)
   Compiling vectorcraft-web v0.25.1 (/home/runner/work/vectorcraft/vectorcraft/apps/vectorcraft-web)
##[error]Process completed with exit code 143.
```

</details>

### Affinity 3 corpus (`.github/workflows/affinity-corpus.yml`)

- Latest run on `main`: https://github.com/storytold/vectorcraft/actions/runs/46547475521 — dark (conclusion: `cancelled`), 2026-12-01 00:43 UTC
- Dark since: 2026-12-01 00:26 UTC (first run of the current streak)
- Job / step: `affinity3 / gate (ubuntu-24.04)` → `Gate`
- Likely cause: Canceling since a higher priority waiting request for affinity-corpus-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling enumflags2 v0.7.12
   Compiling zcheapstr v1.1.0
   Compiling block-buffer v0.12.1
   Compiling block-padding v0.4.2
   Compiling polling v3.11.0
   Compiling errno v0.3.14
   Compiling num-integer v0.1.47
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining vectorcraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
