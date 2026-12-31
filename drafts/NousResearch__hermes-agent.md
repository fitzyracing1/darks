<!-- dark-draft: NousResearch/hermes-agent -->
<!-- draft-state: ready -->
# Upstream issue draft: NousResearch/hermes-agent

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/NousResearch/hermes-agent/issues/new
- **Stars:** 278222 · **Generated:** 2026-12-31T00:48:19.808Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing

## Skipped: upstream already tracking

- Docker Build, Test, and Publish (`.github/workflows/docker.yml`): [issue #155129](https://github.com/NousResearch/hermes-agent/issues/155129) "Docker Build, Test, and Publish on main stuck since Nov 5 — run 42066863849 holds the concurrency group (publish jobs waiting on never-evaluated container-publish deployments)"
- auto-fix lint issues & formatting (`.github/workflows/js-autofix.yml`): [issue #164903](https://github.com/NousResearch/hermes-agent/issues/164903) "Bug: js-autofix has merged 0 of 193 bot PRs in 30 days — the poll loop closes on any main push before CI can run"
- CI (`.github/workflows/ci.yaml`): [issue #152690](https://github.com/NousResearch/hermes-agent/issues/152690) "CI: a growing share of ci.yaml runs end at creation with zero jobs ("workflow file issue"), including pushes to main"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Language pack catalog update" workflow not completing (runs skipped) on main since 2026-12-31
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Language pack catalog update** workflow (`.github/workflows/language-packs-pin.yml`) on `main` has been not completing (runs skipped) since 2026-12-31. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/NousResearch/hermes-agent/actions/runs/52871531772 — dark (conclusion: `skipped`), 2026-12-31 00:34 UTC
- Dark since: 2026-12-31 00:34 UTC (first run of the current streak)
- Likely cause: run skipped

If this is already known or expected, feel free to close. Thanks for maintaining hermes-agent!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
