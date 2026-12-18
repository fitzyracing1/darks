<!-- dark-draft: pascalorg/editor -->
<!-- draft-state: ready -->
# Upstream issue draft: pascalorg/editor

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/pascalorg/editor/issues/new
- **Stars:** 26324 · **Generated:** 2026-12-18T12:38:32.097Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-18
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-18. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/pascalorg/editor/actions/runs/50217248733 — dark (conclusion: `failure`), 2026-12-18 03:27 UTC
- Dark since: 2026-12-18 03:27 UTC (first run of the current streak)
- Job / step: `Test` → `Test`
- Likely cause: command (/home/runner/work/editor/editor/apps/editor) /home/runner/.bun/bin/bun run test exited (1)

<details><summary>End of the job log</summary>

```
264 |   const response = await PUT(request, { params: Promise.resolve({ id: SCENE_ID }) })
265 |   expect(response.status).toBe(200)
                                ^
error: expect(received).toBe(expected)
Expected: 200
Received: 500
      at <anonymous> (/home/runner/work/editor/editor/apps/editor/lib/artifact-index-freshness.test.ts:265:27)
##[error]Expected: 200
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining editor!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
