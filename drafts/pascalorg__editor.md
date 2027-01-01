<!-- dark-draft: pascalorg/editor -->
<!-- draft-state: ready -->
# Upstream issue draft: pascalorg/editor

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/pascalorg/editor/issues/new
- **Stars:** 27149 · **Generated:** 2027-01-01T06:43:25.223Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-31
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-31. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/pascalorg/editor/actions/runs/53098920166 — dark (conclusion: `failure`), 2027-01-01 06:11 UTC
- Dark since: 2026-12-31 14:06 UTC (first run of the current streak)
- Job / step: `Test in one process` → `Test`
- Likely cause: command (/home/runner/work/editor/editor/packages/core) /home/runner/.bun/bin/bun run test:serial exited (1)

<details><summary>End of the job log</summary>

```
7 |   test('is off until a host turns it on, and a host turns it off again', () => {
8 |     expect(sdfChecksOn()).toBe(false)
                              ^
error: expect(received).toBe(expected)
Expected: false
Received: true
      at <anonymous> (/home/runner/work/editor/editor/packages/core/src/spatial/usage-field/flag.test.ts:8:27)
##[error]Expected: false
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining editor!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
