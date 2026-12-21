<!-- dark-draft: open-webui/open-webui -->
<!-- draft-state: ready -->
# Upstream issue draft: open-webui/open-webui

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-webui/open-webui/issues/new
- **Stars:** 161599 · **Generated:** 2026-12-21T00:57:22.137Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Release to PyPI" workflow failing on main since 2026-12-19
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Release to PyPI** workflow (`.github/workflows/release-pypi.yml`) on `main` has been failing since 2026-12-19. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/open-webui/open-webui/actions/runs/50426220590 — dark (conclusion: `failure`), 2026-12-19 01:35 UTC
- Dark since: 2026-12-19 01:35 UTC (first run of the current streak)
- Job / step: `release` → `Publish package distributions to PyPI`
- Likely cause: ##[end-action id=__pypa_gh-action-pypi-publish.__self;outcome=failure;conclusion=failure;duration_ms=17304]

<details><summary>End of the job log</summary>

```
         https://docs.pypi.org/publishing/troubleshooting/#why-am-i-getting-a-fi
         lename-or-contents-already-exists-or-filename-has-been-previously-used-
         error for more information.
          </body>
         </html>
ERROR    HTTPError: 400 Bad Request from https://upload.pypi.org/legacy/
         Bad Request
##[end-action id=__pypa_gh-action-pypi-publish.__self;outcome=failure;conclusion=failure;duration_ms=17304]
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining open-webui!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
