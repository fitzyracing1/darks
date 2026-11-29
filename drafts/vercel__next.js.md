<!-- dark-draft: vercel/next.js -->
<!-- draft-state: ready -->
# Upstream issue draft: vercel/next.js

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/vercel/next.js/issues/new
- **Stars:** 143840 · **Generated:** 2026-11-29T18:37:46.113Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "build-and-test" workflow getting cancelled on canary since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **build-and-test** workflow (`.github/workflows/build_and_test.yml`) on `canary` has been getting cancelled since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `canary`: https://github.com/vercel/next.js/actions/runs/46288551852 — dark (conclusion: `cancelled`), 2026-11-29 17:15 UTC
- Dark since: 2026-11-28 23:17 UTC (first run of the current streak)
- Job / step: `test turbopack production (2/7, 18.3.1) / build` → `Run export IS_TURBOPACK_TEST=1`
- Likely cause: The job has exceeded the maximum execution time of 30m0s

<details><summary>End of the job log</summary>

```
[17:48:12.827Z] Loading browser with http://localhost:46765/server/action-return-client-component
[17:49:12.830Z] Loading browser with http://localhost:46765/no-caching-in-actions
[17:50:12.830Z] Loading browser with http://localhost:46765/no-caching-in-actions/force-cache
[17:51:12.831Z] Loading browser with http://localhost:46765/no-caching-in-actions/revalidate
[17:52:12.833Z] Loading browser with http://localhost:46765/decode-req-body/node
end of test/e2e/app-dir/actions/app-action.test.ts output
exiting with code 130
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining next.js!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
