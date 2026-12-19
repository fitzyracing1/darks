<!-- dark-draft: pascalorg/editor -->
<!-- draft-state: ready -->
# Upstream issue draft: pascalorg/editor

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/pascalorg/editor/issues/new
- **Stars:** 26387 · **Generated:** 2026-12-19T18:34:09.980Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-18
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-18. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/pascalorg/editor/actions/runs/50452453489 — dark (conclusion: `failure`), 2026-12-19 06:06 UTC
- Dark since: 2026-12-18 03:27 UTC (first run of the current streak)
- Job / step: `Test` → `Test`
- Likely cause: command (/home/runner/work/editor/editor/packages/viewer) /home/runner/.bun/bin/bun run test exited (1)

<details><summary>End of the job log</summary>

```
(pass) shared tools over MCP > find_by_type: find_nodes { type: wall, levelId } (the walls of one storey): the same, the upper storey left out [220.26ms]
(pass) shared tools over MCP > find_by_type: find_nodes { parentId } (a wall's doors and windows): the same [214.96ms]
(pass) shared tools over MCP > find_by_type: find_nodes {} (every node): every node [264.83ms]
(pass) shared tools over MCP > find_by_type: find_nodes { type: block } (a kind the first enum lacked): the block [266.97ms]
(pass) shared tools over MCP > find_by_type: find_nodes { type: fixture:bench } (a plugin kind in the scene): the plugin node [242.11ms]
(pass) shared tools over MCP > find_by_type: find_nodes { type: bones:studs } (a plugin kind ending in s): the kind as written, not a singular of it [223.50ms]
(pass) shared tools over MCP > find_by_type: find_nodes { type: slab }, then metadata.flatwork read off each (Architect's driveway check): each slab with its metadata [272.50ms]
##[error]command (/home/runner/work/editor/editor/packages/viewer) /home/runner/.bun/bin/bun run test exited (1)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining editor!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
