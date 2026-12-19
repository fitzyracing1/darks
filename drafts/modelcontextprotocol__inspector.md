<!-- dark-draft: modelcontextprotocol/inspector -->
<!-- draft-state: ready -->
# Upstream issue draft: modelcontextprotocol/inspector

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/modelcontextprotocol/inspector/issues/new
- **Stars:** 11524 · **Generated:** 2026-12-19T18:34:09.980Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "SDK Watch" workflow failing on main since 2026-12-17
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **SDK Watch** workflow (`.github/workflows/sdk-watch.yml`) on `main` has been failing since 2026-12-17. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/modelcontextprotocol/inspector/actions/runs/50450375607 — dark (conclusion: `failure`), 2026-12-19 05:43 UTC
- Dark since: 2026-12-17 05:43 UTC (first run of the current streak)
- Job / step: `analyze (3337, MCP TypeScript SDK, modelcontextprotocol/typescript-sdk, 2.5.0, 2.6.0)` → `Review the SDK changes with Claude`
- Likely cause: The template is not valid. .github/workflows/sdk-watch.yml (Line: 331, Col: 21): Error reading JToken from JsonReader. Path '', line 0, position 0.

<details><summary>End of the job log</summary>

```
      "contextWindow": 1000000,
      "maxOutputTokens": 64000
    }
  }
}
Log saved to /home/runner/work/_temp/claude-execution-output.json
Set session_id: b25069a6-b62e-40d4-95d8-34112f5f63a0
##[error]Claude reported a successful result after 45 turns, exceeding the configured maximum of 40
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining inspector!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
