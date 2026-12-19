<!-- dark-draft: webpack/webpack -->
<!-- draft-state: ready -->
# Upstream issue draft: webpack/webpack

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webpack/webpack/issues/new
- **Stars:** 66011 · **Generated:** 2026-12-19T12:35:44.445Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- Fuzz (`.github/workflows/fuzz.yml`): [issue #24237](https://github.com/webpack/webpack/issues/24237) "Fuzz: syntax invariants"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Github Actions" workflow failing on main since 2026-12-19
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Github Actions** workflow (`.github/workflows/test.yml`) on `main` has been failing since 2026-12-19. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/50473849176 — dark (conclusion: `failure`), 2026-12-19 10:01 UTC
- Dark since: 2026-12-19 08:18 UTC (first run of the current streak)
- Job / step: `lint` → `Run yarn lint`
- Likely cause: error Command failed with exit code 1.

<details><summary>End of the job log</summary>

```
$ yarn lint:agents && node tooling/run-parallel.js lint:special lint:code lint:class-names lint:latin1 lint:syntax-test-inputs lint:module-loading lint:type-casts lint:types-all fmt:check lint:spellcheck
$ node tooling/check-agents-md-size.js
AGENTS.md is 40056 characters, over its 40000 budget. Move a task-specific section to docs/ (see "Editing this guide" in AGENTS.md).
error Command failed with exit code 1.
info Visit https://yarnpkg.com/en/docs/cli/run for documentation about this command.
error Command failed with exit code 1.
info Visit https://yarnpkg.com/en/docs/cli/run for documentation about this command.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining webpack!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
