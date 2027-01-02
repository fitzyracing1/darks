<!-- dark-draft: t8y2/dbx -->
<!-- draft-state: ready -->
# Upstream issue draft: t8y2/dbx

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/t8y2/dbx/issues/new
- **Stars:** 35696 · **Generated:** 2027-01-02T06:40:42.435Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Daily Beta Release" workflow failing on main since 2027-01-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Daily Beta Release** workflow (`.github/workflows/daily-beta-release.yml`) on `main` has been failing since 2027-01-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/t8y2/dbx/actions/runs/53179498163 — dark (conclusion: `failure`), 2027-01-01 18:19 UTC
- Dark since: 2027-01-01 18:19 UTC (first run of the current streak)
- Job / step: `Create daily beta tag` → `Create beta draft release`
- Likely cause: stderr: 'gh: Not Found (HTTP 404)\n'

<details><summary>End of the job log</summary>

```
  ],
  pid: 2459,
  stdout: '{"message":"Not Found","documentation_url":"https://docs.github.com/rest/releases/releases#get-a-release-by-tag-name","status":"404"}',
  stderr: 'gh: Not Found (HTTP 404)\n'
}
{"ref":"refs/tags/v0.6.87-beta.20270101.3","node_id":"REF_kwDOSPdiBdoAIXJlZnMvdGFncy92MC42Ljg3LWJldGEuMjAyNzAxMDEuMw","url":"https://api.github.com/repos/t8y2/dbx/git/refs/tags/v0.6.87-beta.20270101.3","object":{"sha":"…
HTTP 500 (https://api.github.com/repos/t8y2/dbx/releases)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dbx!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
