<!-- dark-draft: webpack/webpack -->
<!-- draft-state: ready -->
# Upstream issue draft: webpack/webpack

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webpack/webpack/issues/new
- **Stars:** 66010 · **Generated:** 2026-12-18T18:36:04.820Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Release" workflow failing on main since 2026-12-18
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Release** workflow (`.github/workflows/release.yml`) on `main` has been failing since 2026-12-18. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/50349416737 — dark (conclusion: `failure`), 2026-12-18 17:26 UTC
- Dark since: 2026-12-18 17:26 UTC (first run of the current streak)
- Job / step: `trigger-documentation-update` → `Dispatch workflow`
- Likely cause: Unhandled error: HttpError: Resource not accessible by integration - https://docs.github.com/rest/actions/workflows#create-a-workflow-dispatch-event

<details><summary>End of the job log</summary>

```
Complete job name: trigger-documentation-update
##[warning]Input 'app-id' has been deprecated with message: Use 'client-id' instead.
Inputs 'owner' and 'repositories' are not set. Creating token for this repository (webpack/webpack).
[@octokit/request] "POST https://api.github.com/repos/webpack/webpack-doc-kit/actions/workflows/release.yml/dispatches" is deprecated. It is scheduled to be removed on Fri, 10 Mar 2028 00:00:00 GMT. See https://docs.git…
POST /repos/webpack/webpack-doc-kit/actions/workflows/release.yml/dispatches - 403 with id A019:2B581:3B4A05:A937C1:6B25723A in 380ms
RequestError [HttpError]: Resource not accessible by integration - https://docs.github.com/rest/actions/workflows#create-a-workflow-dispatch-event
    at fetchWrapper (/home/runner/work/_actions/actions/github-script/3a2844b7e9c422d3c10d287c895573f7108da1b3/dist/index.js:61509:11)
##[error]Unhandled error: HttpError: Resource not accessible by integration - https://docs.github.com/rest/actions/workflows#create-a-workflow-dispatch-event
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining webpack!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
