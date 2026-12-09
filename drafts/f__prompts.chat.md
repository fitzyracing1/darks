<!-- dark-draft: f/prompts.chat -->
<!-- draft-state: ready -->
# Upstream issue draft: f/prompts.chat

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/f/prompts.chat/issues/new
- **Stars:** 179561 · **Generated:** 2026-12-09T00:54:53.033Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Update Contributors" workflow failing on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Update Contributors** workflow (`.github/workflows/update-contributors.yml`) on `main` has been failing since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/f/prompts.chat/actions/runs/47976689293 — dark (conclusion: `failure`), 2026-12-08 03:10 UTC
- Dark since: 2026-12-01 03:14 UTC (first run of the current streak)
- Job / step: `update-contributors` → `Run contributor generation script`
- Likely cause: Error: Script failed with exit code 1

<details><summary>End of the job log</summary>

```
  File "/opt/hostedtoolcache/Python/3.15.2/x64/lib/python3.15/re/__init__.py", line 379, in _compile_template
    return _sre.template(pattern, _parser.parse_template(repl, pattern))
                                  ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^
  File "/opt/hostedtoolcache/Python/3.15.2/x64/lib/python3.15/re/_parser.py", line 1060, in parse_template
    raise s.error('bad escape %s' % this, len(this)) from None
re.PatternError: bad escape \x at position 19516 (line 241, column 48)
Error: Script failed with exit code 1
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining prompts.chat!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
