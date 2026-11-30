<!-- dark-draft: anefzaoui/misterdownloadmanager -->
<!-- draft-state: ready -->
# Upstream issue draft: anefzaoui/misterdownloadmanager

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anefzaoui/misterdownloadmanager/issues/new
- **Stars:** 19598 · **Generated:** 2026-11-30T06:58:00.847Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CI", "Needs info")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/46352680247 — dark (conclusion: `failure`), 2026-11-30 04:20 UTC
- Dark since: 2026-11-30 04:20 UTC (first run of the current streak)
- Job / step: `windows-arm64` → `Tests`
- Likely cause: error: test failed, to rerun pass '-p mdm-debrid --test torrents'

<details><summary>End of the job log</summary>

```
thread 'a_magnet_through_each_service_comes_down_as_files' (1832) panicked at crates\debrid\tests\torrents.rs:160:9:
Premiumize: ["Sent to Premiumize", "Premiumize has the torrent: 2 file(s), downloading them", "Connected to 127.0.0.1: 200 OK, size 2.00 MB", "Complete: C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\.tmp0OKWyA\\Lab Show\\v…
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
failures:
    a_magnet_through_each_service_comes_down_as_files
test result: FAILED. 7 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 6.09s
error: test failed, to rerun pass `-p mdm-debrid --test torrents`
##[error]Process completed with exit code 1.
```

</details>

### Needs info (`.github/workflows/needs-info.yml`)

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/46367949432 — dark (conclusion: `failure`), 2026-11-30 06:39 UTC
- Dark since: 2026-11-30 06:39 UTC (first run of the current streak)
- Job / step: `close-unanswered` → `Run actions/github-script@3a2844b7e9c422d3c10d287c895573f7108da1b3`
- Likely cause: Unhandled error: HttpError: API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID D993:1D54D7:17EED1:25FB6F:6B0D1A46 and timestamp 2026-11-30 06:40:06 UTC. For more on scraping 

<details><summary>End of the job log</summary>

```
      message: 'API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID D993:1D54D7:17EED1:25FB6F:6B0D1A46 and timestamp 2026-11-30 06:40:06 UTC. For more on …
      documentation_url: 'https://docs.github.com/en/rest/using-the-rest-api/getting-started-with-the-rest-api#rate-limiting',
      status: '403'
    }
  },
  [cause]: undefined
}
##[error]Unhandled error: HttpError: API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID D993:1D54D7:17EED1:25FB6F:6B0D1A46 and timestamp 2026-11-30 06:40…
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining misterdownloadmanager!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
