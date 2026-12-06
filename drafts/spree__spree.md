<!-- dark-draft: spree/spree -->
<!-- draft-state: ready -->
# Upstream issue draft: spree/spree

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/spree/spree/issues/new
- **Stars:** 15876 · **Generated:** 2026-12-06T06:43:27.750Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Preview packages" workflow failing on main since 2026-12-05
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Preview packages** workflow (`.github/workflows/preview-packages.yml`) on `main` has been failing since 2026-12-05. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/spree/spree/actions/runs/47527009388 — dark (conclusion: `failure`), 2026-12-05 13:48 UTC
- Dark since: 2026-12-05 13:48 UTC (first run of the current streak)
- Job / step: `Publish preview packages` → `Publish to pkg.pr.new`
- Likely cause: Publishing failed (404): {"url":"/publish","statusCode":404,"statusMessage":"Not Found","message":"There is no workflow defined for 53plLrmoSf","stack":""}

<details><summary>End of the job log</summary>

```
  Time:    41.885s
Progress: resolved 1, reused 0, downloaded 0, added 0
Packages: +1
+
Progress: resolved 1, reused 0, downloaded 1, added 1, done
Server error (500). Retrying in 1s (attempt 1/3)...
Publishing failed (404): {"url":"/publish","statusCode":404,"statusMessage":"Not Found","message":"There is no workflow defined for 53plLrmoSf","stack":""}
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining spree!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
