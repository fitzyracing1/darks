<!-- dark-draft: NousResearch/hermes-agent -->
<!-- draft-state: ready -->
# Upstream issue draft: NousResearch/hermes-agent

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/NousResearch/hermes-agent/issues/new
- **Stars:** 277511 · **Generated:** 2026-12-30T00:49:43.865Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Skipped: upstream already tracking

- Docker Build, Test, and Publish (`.github/workflows/docker.yml`): [issue #155129](https://github.com/NousResearch/hermes-agent/issues/155129) "Docker Build, Test, and Publish on main stuck since Nov 5 — run 42066863849 holds the concurrency group (publish jobs waiting on never-evaluated container-publish deployments)"
- CI (`.github/workflows/ci.yaml`): [issue #152690](https://github.com/NousResearch/hermes-agent/issues/152690) "CI: a growing share of ci.yaml runs end at creation with zero jobs ("workflow file issue"), including pushes to main"
- Nix flake check (`.github/workflows/nix.yml`): [issue #141750](https://github.com/NousResearch/hermes-agent/issues/141750) "nix flake check --no-build fails: uv2nix reads the filtered Python source at eval time"
- auto-fix lint issues & formatting (`.github/workflows/js-autofix.yml`): [issue #164903](https://github.com/NousResearch/hermes-agent/issues/164903) "Bug: js-autofix has merged 0 of 193 bot PRs in 30 days — the poll loop closes on any main push before CI can run"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Language pack catalog update", "Desktop dependency cache warm")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Language pack catalog update (`.github/workflows/language-packs-pin.yml`)

- Latest run on `main`: https://github.com/NousResearch/hermes-agent/actions/runs/52647152422 — dark (conclusion: `skipped`), 2026-12-30 00:35 UTC
- Dark since: 2026-12-30 00:35 UTC (first run of the current streak)
- Likely cause: run skipped

### Desktop dependency cache warm (`.github/workflows/desktop-deps-warm.yml`)

- Latest run on `main`: https://github.com/NousResearch/hermes-agent/actions/runs/52647282180 — dark (conclusion: `cancelled`), 2026-12-30 00:36 UTC
- Dark since: 2026-12-30 00:36 UTC (first run of the current streak)
- Job / step: `warm payload-test win32-arm64` → `Restore dependency candidates`
- Likely cause: Canceling since a higher priority waiting request for desktop-deps-warm-refs/heads/main exists

<details><summary>End of the job log</summary>

```
Received 2650800128 of 2949122940 (89.9%), 75.4 MBs/sec
Received 2717908992 of 2949122940 (92.2%), 75.0 MBs/sec
Received 2818572288 of 2949122940 (95.6%), 75.0 MBs/sec
Received 2927624192 of 2949122940 (99.3%), 75.4 MBs/sec
Received 2949122940 of 2949122940 (100.0%), 75.1 MBs/sec
Cache Size: ~2813 MB (2949122940 B)
[command]"C:\Program Files\Git\usr\bin\tar.exe" -xf C:/a/_temp/e0a99ce1-89ce-4b01-bfef-8559c89f9c42/cache.tzst -P -C C:/a/hermes-agent/hermes-agent --force-local --use-compress-program "zstd -d"
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining hermes-agent!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
