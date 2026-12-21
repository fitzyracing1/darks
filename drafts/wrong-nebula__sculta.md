<!-- dark-draft: wrong-nebula/sculta -->
<!-- draft-state: ready -->
# Upstream issue draft: wrong-nebula/sculta

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/wrong-nebula/sculta/issues/new
- **Stars:** 35094 · **Generated:** 2026-12-21T18:37:09.029Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-21
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-21. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/wrong-nebula/sculta/actions/runs/50775760231 — dark (conclusion: `failure`), 2026-12-21 10:01 UTC
- Dark since: 2026-12-21 06:15 UTC (first run of the current streak)
- Job / step: `WASM & npm smoke` → `Build WASM and run npm smoke tests`
- Likely cause: expected: '.glb, .obj, .stl, .3mf, .step, .stp, .png, .svg). Closest supported format is .glb.',

<details><summary>End of the job log</summary>

```
  code: 'ERR_ASSERTION',
  actual: '.glb, .gltf, .obj, .stl, .3mf, .ply, .off, .usda, .usdz, .dae, .amf, .x3d, .wrl, .vox, .dxf, .step, .stp, .png, .svg). Closest supported format is .glb.',
  expected: '.glb, .obj, .stl, .3mf, .step, .stp, .png, .svg). Closest supported format is .glb.',
  operator: 'strictEqual',
  diff: 'simple'
}
Node.js v22.24.0
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining sculta!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
