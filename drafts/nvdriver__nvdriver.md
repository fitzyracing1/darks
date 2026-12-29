<!-- dark-draft: nvdriver/nvdriver -->
<!-- draft-state: ready -->
# Upstream issue draft: nvdriver/nvdriver

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/nvdriver/nvdriver/issues/new
- **Stars:** 10685 · **Generated:** 2026-12-29T06:46:10.302Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Build gate (`.github/workflows/build.yml`): [issue #4365](https://github.com/nvdriver/nvdriver/issues/4365) "CI queue backlog (~2,400 queued runs / ~2.5h wait) — suggestions for build.yml & PR throughput", [issue #3866](https://github.com/nvdriver/nvdriver/issues/3866) "Build gate failed on master: ERROR: test_hmm_adapter_full_enabled (test_hmm_adapter.HmmAdapterHostTests.test_hmm_adapte", [issue #3848](https://github.com/nvdriver/nvdriver/issues/3848) "Build gate failed on master: ERROR: test_pci_driver_probe_sriov_remove_shutdown_and_aer (test_pci_driver_host.PciDriver"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Future-generation documentation" workflow getting cancelled on master since 2026-12-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Future-generation documentation** workflow (`.github/workflows/generation-documentation.yml`) on `master` has been getting cancelled since 2026-12-28. Here is what I saw, in case it's useful:

- Latest run on `master`: https://github.com/nvdriver/nvdriver/actions/runs/52454607133 — dark (conclusion: `cancelled`), 2026-12-29 05:12 UTC
- Dark since: 2026-12-28 11:58 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining nvdriver!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
