<!-- dark-draft: 51bodila/all-uncensored-ai -->
<!-- draft-state: ready -->
# Upstream issue draft: 51bodila/all-uncensored-ai

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/51bodila/all-uncensored-ai/issues/new
- **Stars:** 10207 · **Generated:** 2027-01-02T00:47:09.018Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "End-to-end" workflow failing on main since 2026-12-14
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **End-to-end** workflow (`.github/workflows/e2e.yml`) on `main` has been failing since 2026-12-14. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/51bodila/all-uncensored-ai/actions/runs/52255712237 — dark (conclusion: `failure`), 2026-12-28 08:20 UTC
- Dark since: 2026-12-14 09:27 UTC (first run of the current streak)
- Job / step: `e2e ubuntu-latest` → `uai install (Ollama + model + my-ai + speed test)`
- Likely cause: Error: ollama pull hf.co/CreeJee/Swift-Qwen4-35B-A3B-Heretic-Cyber-Multilingual-Fix-GGUF:Q4_K_M failed (exit 1).

<details><summary>End of the job log</summary>

```
>>> Install complete. Run "ollama" from the command line.
WARNING: No NVIDIA/AMD GPU detected. Ollama will run in CPU-only mode.
OK Ollama is installed.
Downloading hf.co/CreeJee/Swift-Qwen4-35B-A3B-Heretic-Cyber-Multilingual-Fix-GGUF:Q4_K_M (0.2 GB)
pulling manifest ⠋ pulling manifest
Error: pull model manifest: 400: {"error":"The specified tag is not available in the repository. Please use another tag or \"latest\""}
Error: ollama pull hf.co/CreeJee/Swift-Qwen4-35B-A3B-Heretic-Cyber-Multilingual-Fix-GGUF:Q4_K_M failed (exit 1).
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining all-uncensored-ai!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
