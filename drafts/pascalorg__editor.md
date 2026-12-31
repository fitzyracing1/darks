<!-- dark-draft: pascalorg/editor -->
<!-- draft-state: ready -->
# Upstream issue draft: pascalorg/editor

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/pascalorg/editor/issues/new
- **Stars:** 27141 · **Generated:** 2026-12-31T18:36:31.521Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-31
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-31. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/pascalorg/editor/actions/runs/52978619975 — dark (conclusion: `failure`), 2026-12-31 14:06 UTC
- Dark since: 2026-12-31 14:06 UTC (first run of the current streak)
- Job / step: `Test in one process` → `Test`
- Likely cause: measurement_92xtc72quir2wve2: saved, not shown (packages/nodes/src/__tests__/edit-checker.ts:638)

<details><summary>End of the job log</summary>

```
605 |       const left = changed || (!still && differenceOf(after, useScene.getState().nodes))
606 |       if (edit && left) throw Error(`Given up, and yet it left${left}`)
                                    ^
error: Given up, and yet it left.level_ealinefo7yq8kyjr.children.0: undefined, not "measurement_geo4jdjyqi6ueh36"
      at <anonymous> (/home/runner/work/editor/editor/packages/nodes/src/__tests__/edit-checker.ts:606:31)
      at checkRelease (/home/runner/work/editor/editor/packages/nodes/src/__tests__/edit-checker.ts:653:3)
      at async key (/home/runner/work/editor/editor/packages/nodes/src/__tests__/drawn-views.tsx:481:13)
##[error]
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining editor!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
