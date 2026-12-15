<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 14883 · **Generated:** 2026-12-15T12:46:19.302Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("CI", "Nightly", "Language smoke")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/49541194705 — dark (conclusion: `cancelled`), 2026-12-15 12:34 UTC
- Dark since: 2026-12-01 23:27 UTC (first run of the current streak)
- Likely cause: run cancelled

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

### Language smoke (`.github/workflows/language-smoke.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/49540702238 — dark (conclusion: `cancelled`), 2026-12-15 12:32 UTC
- Dark since: 2026-12-15 04:37 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
