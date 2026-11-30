<!-- dark-draft: anefzaoui/misterdownloadmanager -->
<!-- draft-state: ready -->
# Upstream issue draft: anefzaoui/misterdownloadmanager

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anefzaoui/misterdownloadmanager/issues/new
- **Stars:** 19727 · **Generated:** 2026-11-30T12:45:28.557Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Needs info" workflow failing on main since 2026-11-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Needs info** workflow (`.github/workflows/needs-info.yml`) on `main` has been failing since 2026-11-30. Here is what I saw, in case it's useful:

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
