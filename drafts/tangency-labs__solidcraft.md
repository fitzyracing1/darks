<!-- dark-draft: tangency-labs/solidcraft -->
<!-- draft-state: ready -->
# Upstream issue draft: tangency-labs/solidcraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/tangency-labs/solidcraft/issues/new
- **Stars:** 19608 · **Generated:** 2026-12-02T18:51:00.767Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Pages" workflow failing on main since 2026-11-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Pages** workflow (`.github/workflows/pages.yml`) on `main` has been failing since 2026-11-30. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/tangency-labs/solidcraft/actions/runs/46933997143 — dark (conclusion: `failure`), 2026-12-02 17:37 UTC
- Dark since: 2026-11-30 03:42 UTC (first run of the current streak)
- Job / step: `web-size` → `A shipped wasm is over its size budget`
- Likely cause: A shipped wasm grew past xtask/web-size-budget.toml. The build job's "Check the web app's wasm sizes" step names the file, its sizes and the budget lines to commit.

<details><summary>End of the job log</summary>

```
Host CPU Manufacturer: AuthenticAMD
Blacksmith Host Generation: gen 2
Petname: production-master-panther-5815363c
Region: us-east
Rootfs Version: ubuntu24-full-x64-081926
OS Version: Ubuntu 24.04.4 LTS
Enabling Blacksmith transparent cache
##[error]A shipped wasm grew past xtask/web-size-budget.toml. The build job's "Check the web app's wasm sizes" step names the file, its sizes and the budget lines to commit.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining solidcraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
