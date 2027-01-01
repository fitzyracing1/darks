<!-- dark-draft: clash-verge-rev/clash-verge-rev -->
<!-- draft-state: ready -->
# Upstream issue draft: clash-verge-rev/clash-verge-rev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/clash-verge-rev/clash-verge-rev/issues/new
- **Stars:** 169556 · **Generated:** 2027-01-01T12:38:51.375Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Issue moderation" workflow failing on dev since 2027-01-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Issue moderation** workflow (`.github/workflows/issue-moderation.yml`) on `dev` has been failing since 2027-01-01. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/clash-verge-rev/clash-verge-rev/actions/runs/53115035251 — dark (conclusion: `failure`), 2027-01-01 08:46 UTC
- Dark since: 2027-01-01 08:46 UTC (first run of the current streak)
- Job / step: `moderation` → `Run PATH="$RUNNER_TEMP/cli/node_modules/.bin:$PATH" node scripts/moderation/run.mjs classify`
- Likely cause: Moderation classify failed (1); checkpoint not advanced.

<details><summary>End of the job log</summary>

```
Removing credentials config '/home/runner/work/_temp/git-credentials-74d85f31-988d-40dc-ab3b-d9de59fb1786.config'
Found in cache @ /opt/hostedtoolcache/node/26.15.1/x64
node: v26.15.1
npm: 11.21.3
yarn: 1.22.22
added 3 packages in 3s
Moderation classify failed (1); checkpoint not advanced.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining clash-verge-rev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
