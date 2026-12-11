<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 175475 · **Generated:** 2026-12-11T18:40:52.476Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Main push lint" workflow failing on main since 2026-12-11
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Main push lint** workflow (`.github/workflows/main-push-lint.yml`) on `main` has been failing since 2026-12-11. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/48848046680 — dark (conclusion: `failure`), 2026-12-11 18:30 UTC
- Dark since: 2026-12-11 18:30 UTC (first run of the current streak)
- Job / step: `lint` → `Lint files this push changed`
- Likely cause: File has too many lines (301). (src/main/native-chat/agent-session-wire/providers/structured-agent-session-adapter.ts:398)

<details><summary>End of the job log</summary>

```
##[end-action id=__self.__actions_cache_2;outcome=skipped;conclusion=skipped;duration_ms=0]
##[start-action display=Restore Electron package archive without saving;id=__self.__actions_cache_3]
##[end-action id=__self.__actions_cache_3;outcome=skipped;conclusion=skipped;duration_ms=0]
##[start-action display=Prepare native runtime;id=__self.native-runtime]
##[end-action id=__self.native-runtime;outcome=skipped;conclusion=skipped;duration_ms=0]
Linting ea324ddaed..b2f0195b8e (the files this push changed): 14 changed candidate file(s), 14 named explicitly.
src/main/native-chat/agent-session-wire/providers/structured-agent-session-adapter.ts:398:2 eslint(max-lines) File has too many lines (301).
##[error]File has too many lines (301).
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
