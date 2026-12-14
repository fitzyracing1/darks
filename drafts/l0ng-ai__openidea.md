<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 14707 · **Generated:** 2026-12-14T18:42:08.876Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("CI", "Refresh docs plugin catalog", "Language smoke")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/49347685545 — dark (conclusion: `cancelled`), 2026-12-14 17:26 UTC
- Dark since: 2026-12-01 23:27 UTC (first run of the current streak)
- Likely cause: run cancelled

### Refresh docs plugin catalog (`.github/workflows/docs-plugin-catalog.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/49213257372 — dark (conclusion: `failure`), 2026-12-14 04:34 UTC
- Dark since: 2026-12-14 04:34 UTC (first run of the current streak)
- Job / step: `publish` → `Open or update the catalog PR`
- Likely cause: pull request create failed: GraphQL: GitHub Actions is not permitted to create or approve pull requests (createPullRequest)

<details><summary>End of the job log</summary>

```
 1 file changed, 1 insertion(+), 1 deletion(-)
remote: Create a pull request for 'automation/docs-plugin-catalog' on GitHub by visiting:
remote:      https://github.com/l0ng-ai/openidea/pull/new/automation/docs-plugin-catalog
remote:
To https://github.com/l0ng-ai/openidea
 * [new branch]          HEAD -> automation/docs-plugin-catalog
pull request create failed: GraphQL: GitHub Actions is not permitted to create or approve pull requests (createPullRequest)
##[error]Process completed with exit code 1.
```

</details>

### Language smoke (`.github/workflows/language-smoke.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/49344130786 — dark (conclusion: `cancelled`), 2026-12-14 17:09 UTC
- Dark since: 2026-12-14 05:36 UTC (first run of the current streak)
- Job / step: `Changes`
- Likely cause: Canceling since a higher priority waiting request for language-smoke-refs/heads/main exists

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
