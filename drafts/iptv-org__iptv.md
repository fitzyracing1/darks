<!-- dark-draft: iptv-org/iptv -->
<!-- draft-state: ready -->
# Upstream issue draft: iptv-org/iptv

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/iptv-org/iptv/issues/new
- **Stars:** 144951 · **Generated:** 2026-11-30T12:45:28.557Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "update" workflow failing on master since 2026-11-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **update** workflow (`.github/workflows/update.yml`) on `master` has been failing since 2026-11-30. Here is what I saw, in case it's useful:

- Latest run on `master`: https://github.com/iptv-org/iptv/actions/runs/46327411633 — dark (conclusion: `failure`), 2026-11-30 00:11 UTC
- Dark since: 2026-11-30 00:11 UTC (first run of the current streak)
- Job / step: `main` → `Check internal playlists`
- Likely cause: 1 errors

<details><summary>End of the job log</summary>

```
[info] skipped 0 issue(s):
[info] processed 40 issue(s): #60504, #60509, #60510, #60511, #60512, #60513, #60514, #60515, #60538, #60554, #60569, #60571, #60574, #60579, #60580, #60581, #60582, #60586, #60587, #60588, #60592, #60596, #60597, #6059…
> playlist:lint
> npx m3u-linter -c m3u-linter.json
/home/runner/work/iptv/iptv/streams/us.m3u
  723:135  Multiple spaces not allowed  no-multi-spaces
1 errors
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining iptv!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
