<!-- dark-draft: koala73/worldmonitor -->
<!-- draft-state: ready -->
# Upstream issue draft: koala73/worldmonitor

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/koala73/worldmonitor/issues/new
- **Stars:** 91896 · **Generated:** 2026-12-10T06:53:06.895Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Test" workflow failing on main since 2026-12-10
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Test** workflow (`.github/workflows/test.yml`) on `main` has been failing since 2026-12-10. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/koala73/worldmonitor/actions/runs/48484628199 — dark (conclusion: `failure`), 2026-12-10 06:06 UTC
- Dark since: 2026-12-10 06:06 UTC (first run of the current streak)
- Job / step: `unit-shard (1)` → `Data tests without built output`
- Likely cause: expected: /OpenRouter 'google\/gemini-2\.5-flash'/,

<details><summary>End of the job log</summary>

```
    generatedMessage: true,
    code: 'ERR_ASSERTION',
    actual: '---\ntitle: "AI Forecasts"\ndescription: "Probability forecasts for conflict, markets, supply chains, and political or military activity, published with resolution rules and a public track record."\n---\n\n…
    expected: /OpenRouter `google\/gemini-2\.5-flash`/,
    operator: 'match',
    diff: 'simple'
  }
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining worldmonitor!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
