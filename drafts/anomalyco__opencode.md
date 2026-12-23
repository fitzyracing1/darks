<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 235597 · **Generated:** 2026-12-23T18:36:51.411Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "bot-nix-hashes" workflow getting cancelled on dev since 2026-12-23
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **bot-nix-hashes** workflow (`.github/workflows/bot-nix-hashes.yml`) on `dev` has been getting cancelled since 2026-12-23. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/51397319470 — dark (conclusion: `cancelled`), 2026-12-23 17:41 UTC
- Dark since: 2026-12-23 17:41 UTC (first run of the current streak)
- Job / step: `hash-desktop` → `Compute desktop FOD hashes`
- Likely cause: The job has exceeded the maximum execution time of 15m0s

<details><summary>End of the job log</summary>

```
this derivation will be built:
  /nix/store/rvaa770zsachwd7p1qf67b7j6a22aw0q-zig-aarch64-linux-0.17.0.tar.xz.drv
building '/nix/store/rvaa770zsachwd7p1qf67b7j6a22aw0q-zig-aarch64-linux-0.17.0.tar.xz.drv'...
warning: Git tree '/home/runner/_work/opencode/opencode' is dirty
this derivation will be built:
  /nix/store/6dia7sha9c13hj92k817bmz7kfhyfjs0-zig-aarch64-macos-0.17.0.tar.xz.drv
building '/nix/store/6dia7sha9c13hj92k817bmz7kfhyfjs0-zig-aarch64-macos-0.17.0.tar.xz.drv'...
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
