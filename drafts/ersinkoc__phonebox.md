<!-- dark-draft: ersinkoc/phonebox -->
<!-- draft-state: ready -->
# Upstream issue draft: ersinkoc/phonebox

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ersinkoc/phonebox/issues/new
- **Stars:** 19388 · **Generated:** 2026-12-23T18:36:51.411Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "pages" workflow getting cancelled on main since 2026-12-23
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **pages** workflow (`.github/workflows/pages.yml`) on `main` has been getting cancelled since 2026-12-23. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/ersinkoc/phonebox/actions/runs/51407778673 — dark (conclusion: `cancelled`), 2026-12-23 18:32 UTC
- Dark since: 2026-12-23 18:32 UTC (first run of the current streak)
- Job / step: `deploy` → `Run actions/deploy-pages@368f82528645a54fb793d4d04e342629a3f51346`
- Likely cause: Canceling since a higher priority waiting request for pages exists

<details><summary>End of the job log</summary>

```
	"artifact_id": 17693989054,
	"pages_build_version": "15991effefa1125d4b840cf01a37037bee9aa54d",
	"oidc_token": "***"
}
Created deployment for 15991effefa1125d4b840cf01a37037bee9aa54d, ID: 15991effefa1125d4b840cf01a37037bee9aa54d
Canceling Pages deployment...
Canceled deployment with ID 15991effefa1125d4b840cf01a37037bee9aa54d
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining phonebox!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
