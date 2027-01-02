<!-- dark-draft: pascalorg/editor -->
<!-- draft-state: ready -->
# Upstream issue draft: pascalorg/editor

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/pascalorg/editor/issues/new
- **Stars:** 27178 · **Generated:** 2027-01-02T06:40:42.435Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2027-01-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2027-01-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/pascalorg/editor/actions/runs/53256676899 — dark (conclusion: `failure`), 2027-01-02 05:53 UTC
- Dark since: 2027-01-01 16:42 UTC (first run of the current streak)
- Job / step: `Test in one process` → `Test`
- Likely cause: at <anonymous> (/home/runner/work/editor/editor/packages/nodes/src/shared/node-batch/system.tsx:1336:70) (packages/nodes/src/shared/node-batch/system.tsx:1336)

<details><summary>End of the job log</summary>

```
AUDIT_ROW {"kind":"floor-opening","mover":"registry","order":"host first","accepted":false,"parent":"level","mounted":true,"rendered":true,"survives":true,"samePose":true,"reloadRendered":true,"parsedRendered":true,"par…
AUDIT_ROW {"kind":"floor-opening","mover":"catalog","order":"grid first","accepted":false,"parent":"level","mounted":false,"rendered":true,"survives":true,"samePose":true,"reloadRendered":true,"parsedRendered":true,"par…
AUDIT_ROW {"kind":"floor-opening","mover":"catalog","order":"host first","accepted":false,"parent":"level","mounted":false,"rendered":true,"survives":true,"samePose":true,"reloadRendered":true,"parsedRendered":true,"par…
AUDIT_ROW {"kind":"lean-to-extension","mover":"registry","order":"grid first","accepted":false,"parent":"level","mounted":true,"rendered":true,"survives":true,"samePose":true,"reloadRendered":true,"parsedRendered":true,…
AUDIT_ROW {"kind":"lean-to-extension","mover":"registry","order":"host first","accepted":false,"parent":"level","mounted":true,"rendered":true,"survives":true,"samePose":true,"reloadRendered":true,"parsedRendered":true,…
AUDIT_ROW {"kind":"lean-to-extension","mover":"catalog","order":"grid first","accepted":false,"parent":"level","mounted":false,"rendered":true,"survives":true,"samePose":true,"reloadRendered":true,"parsedRendered":true,…
AUDIT_ROW {"kind":"lean-to-extension","mover":"catalog","order":"host first","accepted":false,"parent":"level","mounted":false,"rendered":true,"survives":true,"samePose":true,"reloadRendered":true,"parsedRendered":true,…
##[error]command (/home/runner/work/editor/editor/packages/nodes) /home/runner/.bun/bin/bun run test:serial exited (1)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining editor!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
