<!-- dark-draft: t8y2/dbx -->
<!-- draft-state: ready -->
# Upstream issue draft: t8y2/dbx

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/t8y2/dbx/issues/new
- **Stars:** 35662 · **Generated:** 2027-01-01T18:36:02.392Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CI", "Daily Beta Release")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/t8y2/dbx/actions/runs/53179503960 — dark (conclusion: `cancelled`), 2027-01-01 18:19 UTC
- Dark since: 2027-01-01 17:22 UTC (first run of the current streak)
- Job / step: `changes` → `Run actions/checkout@v7`
- Likely cause: Canceling since a higher priority waiting request for CI-refs/heads/main exists

<details><summary>End of the job log</summary>

```
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
hint: 'development'. The just-created branch can be renamed via this command:
hint:
hint: 	git branch -m <name>
hint:
hint: Disable this message with "git config set advice.defaultBranchName false"
Initialized empty Git repository in /home/runner/work/dbx/dbx/.git/
##[error]The operation was canceled.
```

</details>

### Daily Beta Release (`.github/workflows/daily-beta-release.yml`)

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
