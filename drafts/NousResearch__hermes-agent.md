<!-- dark-draft: NousResearch/hermes-agent -->
<!-- draft-state: ready -->
# Upstream issue draft: NousResearch/hermes-agent

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/NousResearch/hermes-agent/issues/new
- **Stars:** 276749 · **Generated:** 2026-12-28T06:52:34.343Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Skipped: upstream already tracking

- Docker Build, Test, and Publish (`.github/workflows/docker.yml`): [issue #155129](https://github.com/NousResearch/hermes-agent/issues/155129) "Docker Build, Test, and Publish on main stuck since Nov 5 — run 42066863849 holds the concurrency group (publish jobs waiting on never-evaluated container-publish deployments)"
- Catalog dead repos (`.github/workflows/catalog-dead-repos.yml`): [issue #156855](https://github.com/NousResearch/hermes-agent/issues/156855) "catalog-dead-repos: one repo behind an organization IP allow list aborts the weekly delisting run"
- CI (`.github/workflows/ci.yaml`): [issue #152690](https://github.com/NousResearch/hermes-agent/issues/152690) "CI: a growing share of ci.yaml runs end at creation with zero jobs ("workflow file issue"), including pushes to main"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Desktop dependency cache warm" workflow getting cancelled on main since 2026-12-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Desktop dependency cache warm** workflow (`.github/workflows/desktop-deps-warm.yml`) on `main` has been getting cancelled since 2026-12-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/NousResearch/hermes-agent/actions/runs/52240845855 — dark (conclusion: `cancelled`), 2026-12-28 06:36 UTC
- Dark since: 2026-12-28 06:36 UTC (first run of the current streak)
- Job / step: `warm payload-test win32-arm64` → `Prepare dependencies`
- Likely cause: Canceling since a higher priority waiting request for desktop-deps-warm-refs/heads/main exists

<details><summary>End of the job log</summary>

```
  find_package(OpenSSL REQUIRED)
  target_link_libraries(main PRIVATE OpenSSL::SSL)
  target_link_libraries(main PRIVATE OpenSSL::Crypto)
All requested installations completed successfully in: 386 ms
  staging repo snapshot (572e0ff0d9e29b3c32c543b599c3516c99f78899)…
  ✓ staging repo snapshot (572e0ff0d9e29b3c32c543b599c3516c99f78899) (10.9s)
  preparing 13 pinned tools…
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining hermes-agent!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
