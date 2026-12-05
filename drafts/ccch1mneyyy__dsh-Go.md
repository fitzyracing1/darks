<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 38206 · **Generated:** 2026-12-05T00:54:11.061Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-04
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-04. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/47440880396 — dark (conclusion: `failure`), 2026-12-04 22:44 UTC
- Dark since: 2026-12-04 20:45 UTC (first run of the current streak)
- Job / step: `Flutter 0` → `Test this shard's files one by one`
- Likely cause: 1686 tests passed, 1 failed, 3 skipped.

<details><summary>End of the job log</summary>

```
Companion screen line screen:old-screen-session:fe252ba3-59c6-4bc7-9298-3cff698467df was not delivered to old-screen-session: DshRemoteException(companion/invalid-request): /dsh-go/v1/companion/screen-lines: HTTP 400
Companion screen line screen:old-screen-session:d6fa9920-3ead-4fed-a6b2-fd58f3ee1ec8 was not delivered to old-screen-session: DshRemoteException(companion/invalid-request): /dsh-go/v1/companion/screen-lines: HTTP 400
Companion screen line screen:old-screen-session:ae93511b-7d67-41d5-939d-b2311d0d87d7 was not delivered to old-screen-session: DshRemoteException(companion/invalid-request): /dsh-go/v1/companion/screen-lines: HTTP 400
Companion screen line screen:old-screen-session:110fa4ec-38b2-48f3-a540-77107c866d0f was not delivered to old-screen-session: DshRemoteException(companion/http-503): /dsh-go/v1/companion/screen-lines: HTTP 503
Companion screen line screen:old-screen-session:8650b7a0-4cc9-4f00-a7d9-b53d1fb1b05e deferred: session changed
Companion screen line screen:old-screen-session:cef84013-89e3-4739-b9dc-1f68e8d4f690 was not delivered to old-screen-session: DshRemoteException(companion/http-503): /dsh-go/v1/companion/screen-lines: HTTP 503
Companion screen line screen:old-screen-session:b6a111b7-c149-4ec7-8147-ff9a67028f92 deferred: session changed
##[error]1686 tests passed, 1 failed, 3 skipped.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
