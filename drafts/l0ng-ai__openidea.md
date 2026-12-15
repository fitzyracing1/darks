<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 14729 · **Generated:** 2026-12-15T00:58:23.627Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("CI", "Refresh docs plugin catalog", "Nightly")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/49348089536 — dark (conclusion: `failure`), 2026-12-14 17:28 UTC
- Dark since: 2026-12-01 23:27 UTC (first run of the current streak)
- Job / step: `Frontend` → `Run pnpm format:check`
- Likely cause: Found 10 warnings and 0 errors.

<details><summary>End of the job log</summary>

```
$ oxfmt --check
Checking formatting...
docs/en/languages/index.mdx (545ms)
docs/zh/languages/index.mdx (136ms)
Format issues found in above 2 files. Run without `--check` to fix.
Finished in 6861ms on 5426 files using 4 threads.
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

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

### Nightly (`.github/workflows/nightly.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/49357891790 — dark (conclusion: `failure`), 2026-12-14 18:15 UTC
- Dark since: 2026-12-14 18:15 UTC (first run of the current streak)
- Job / step: `release / binaries / Build (macOS arm64)` → `Notarize DMG`
- Likely cause: ), NSLocalizedDescription=The Internet connection appears to be offline., NSErrorFailingURLStringKey=https://appstoreconnect.apple.com/notary/v2/submissions/87b971dc-6918-4b9c-95d9-7bba44e4ac65?, NSErrorFailingURLKey=ht…

<details><summary>End of the job log</summary>

```
Successfully uploaded file
  id: 87b971dc-6918-4b9c-95d9-7bba44e4ac65
  path: /Users/runner/work/openidea/openidea/target/aarch64-apple-darwin/release/bundle/dmg/OpenIDEA_0.1.61-nightly.20261214_aarch64.dmg
Waiting for processing to complete.
Error: HTTPError(statusCode: nil, error: Error Domain=NSURLErrorDomain Code=-1009 "The Internet connection appears to be offline." UserInfo={_kCFStreamErrorCodeKey=50, NSUnderlyingError=0xbcf0e17d0 {Error Domain=kCFErro…
    "LocalDataTask <4BF116E3-0A92-4EDE-A0A3-37D1A726DB57>.<4>"
), NSLocalizedDescription=The Internet connection appears to be offline., NSErrorFailingURLStringKey=https://appstoreconnect.apple.com/notary/v2/submissions/87b971dc-6918-4b9c-95d9-7bba44e4ac65?, NSErrorFailingURLKey=ht…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
