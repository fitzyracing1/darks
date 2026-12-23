<!-- dark-draft: openclaw/openclaw -->
<!-- draft-state: ready -->
# Upstream issue draft: openclaw/openclaw

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/openclaw/openclaw/issues/new
- **Stars:** 396656 · **Generated:** 2026-12-23T12:39:44.453Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CodeQL Android Critical Security" workflow failing on main since 2026-12-23
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CodeQL Android Critical Security** workflow (`.github/workflows/codeql-android-critical-security.yml`) on `main` has been failing since 2026-12-23. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/openclaw/openclaw/actions/runs/51272914558 — dark (conclusion: `failure`), 2026-12-23 07:09 UTC
- Dark since: 2026-12-23 07:09 UTC (first run of the current streak)
- Job / step: `Critical Security (android)` → `Set up runner`
- Likely cause: Boat could not create the sandbox: The organization's included time is used up and its wallet is empty. Ask the organization owner to add money to the wallet.

<details><summary>End of the job log</summary>

```
Prepare workflow directory
Prepare all required actions
Getting action download info
Download action repository 'actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1' (SHA:3d3c42e5aac5ba805825da76410c181273ba90b1)
Download action repository 'github/codeql-action@24c54180a607b1449ed407dd24f251e4e9147c8d' (SHA:24c54180a607b1449ed407dd24f251e4e9147c8d)
Complete job name: Critical Security (android)
A job started hook has been configured by the self-hosted runner administrator
##[error]Boat could not create the sandbox: The organization's included time is used up and its wallet is empty. Ask the organization owner to add money to the wallet.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining openclaw!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
