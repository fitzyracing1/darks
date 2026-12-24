<!-- dark-draft: microsoft/FreeHand -->
<!-- draft-state: ready -->
# Upstream issue draft: microsoft/FreeHand

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/microsoft/FreeHand/issues/new
- **Stars:** 14520 · **Generated:** 2026-12-24T18:36:16.920Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-24
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-24. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/microsoft/FreeHand/actions/runs/51616711991 — dark (conclusion: `failure`), 2026-12-24 15:39 UTC
- Dark since: 2026-12-24 07:22 UTC (first run of the current streak)
- Job / step: `Browser (macos-latest, shard 3/3)` → `Browser interactions and journeys`
- Likely cause: 1 failed, 152 passed, 3006 deselected in 430.65s (0:07:10)

<details><summary>End of the job log</summary>

```
  -  b'\x9b\xe4\xbb\xa3\xe7\xa0\x81\xe4\xbf\x9d\xe7\x95\x99\xe6\xba\x90'
  -  b'\xe7\xa0\x81\xe3\x80\x82</p>\n<button>\xe6\xb5\x8b\xe8\xaf\x95\xe9\xa1\xb5'
  -  b'\xe9\x9d\xa2\xe4\xba\xa4\xe4\xba\x92</button><div id="status">\xe6'
  -  b'\xad\xa3\xe5\x9c\xa8\xe5\x8a\xa0\xe8\xbd\xbd\xe6\x9c\xac\xe5\x9c'
  -  b'\xb0\xe8\xb5\x84\xe6\xba\x90\xe2\x80\xa6</div></article>\n<script type="mod'
  -  b'ule" src="assets/app.mjs"></script></html>')
1 failed, 152 passed, 3006 deselected in 430.65s (0:07:10)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining FreeHand!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
