<!-- dark-draft: pascalorg/editor -->
<!-- draft-state: ready -->
# Upstream issue draft: pascalorg/editor

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/pascalorg/editor/issues/new
- **Stars:** 27192 · **Generated:** 2027-01-02T18:33:31.683Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2027-01-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2027-01-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/pascalorg/editor/actions/runs/53310539353 — dark (conclusion: `failure`), 2027-01-02 14:27 UTC
- Dark since: 2027-01-01 16:42 UTC (first run of the current streak)
- Job / step: `Test in one process` → `Test`
- Likely cause: at <anonymous> (/home/runner/work/editor/editor/packages/nodes/src/shared/node-batch/system.tsx:1336:70) (packages/nodes/src/shared/node-batch/system.tsx:1336)

<details><summary>End of the job log</summary>

```
The current testing environment is not configured to support act(...)
The current testing environment is not configured to support act(...)
The current testing environment is not configured to support act(...)
The current testing environment is not configured to support act(...)
The current testing environment is not configured to support act(...)
The current testing environment is not configured to support act(...)
The current testing environment is not configured to support act(...)
##[error]command (/home/runner/work/editor/editor/packages/nodes) /home/runner/.bun/bin/bun run test:serial exited (1)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining editor!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
