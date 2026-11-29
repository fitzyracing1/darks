<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9628 · **Generated:** 2026-11-29T00:57:10.775Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- CI Rust (`.github/workflows/ci-rust.yaml`): [issue #3522](https://github.com/xberg-io/xberg/issues/3522) "fix(ocr): mixed and invisible-layer PDF OCR tests fail on main since 11-19", [issue #3521](https://github.com/xberg-io/xberg/issues/3521) "fix(pdf): native table, prose and script tests fail on main since the #3418 merge"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI E2E" workflow failing on main since 2026-11-20
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI E2E** workflow (`.github/workflows/ci-e2e.yaml`) on `main` has been failing since 2026-11-20. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46187748492 — dark (conclusion: `failure`), 2026-11-28 20:41 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `E2E (swift)` → `Run e2e tests (swift, instrumented)`
- Likely cause: [swift:e2e] ERROR task failed

<details><summary>End of the job log</summary>

```
[swift] Failed frontend command:
[swift] /usr/share/swift/usr/bin/swift-frontend -frontend -c /home/runner/work/xberg/xberg/packages/swift/Sources/Xberg/BridgeRegistrationOverloads.swift -primary-file /home/runner/work/xberg/xberg/packages/swift/Source…
[swift] error: Build failed
[swift] error: fatalError
ERROR test failed: swift — Command failed: cd packages/swift && swift test (env: LD_LIBRARY_PATH)
ERROR Command failed: cd packages/swift && swift test (env: LD_LIBRARY_PATH)
[swift:e2e] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
