<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 8984 · **Generated:** 2026-12-15T12:46:19.302Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "Live agent eval (local model)" workflow getting cancelled on main since 2026-12-15
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Live agent eval (local model)** workflow (`.github/workflows/live-agent-eval.yml`) on `main` has been getting cancelled since 2026-12-15. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/49451872440 — dark (conclusion: `cancelled`), 2026-12-15 03:03 UTC
- Dark since: 2026-12-15 03:03 UTC (first run of the current streak)
- Job / step: `Dispatch the real agent (qwen2.5:0.5b)` → `Dispatch the agent`
- Likely cause: The job has exceeded the maximum execution time of 1h30m0s

<details><summary>End of the job log</summary>

```
2026-12-15 03:06:26 [warning  ] enrich_ioc failed              error='[Errno -3] Temporary failure in name resolution' ioc=203.0.113.111
2026-12-15 03:06:26 [info     ] recon_agent.done               case_id=INC-EVAL-001 iocs=3 ms=79429
2026-12-15 03:06:26 [info     ] forensic_agent.start           case_id=INC-EVAL-001
2026-12-15 03:06:44 [info     ] cost_telemetry.call            completion_tokens=335 cost_source=unpriced cost_usd=not_measured latency_ms=17912.5 model=qwen2.5:0.5b prompt_tokens=1133 resolved_model=qwen2.5:0.5b run_id…
2026-12-15 03:06:44 [info     ] cost_telemetry.call            completion_tokens=335 cost_source=unpriced cost_usd=not_measured latency_ms=17913.0 model=qwen2.5:0.5b prompt_tokens=1133 resolved_model=qwen2.5:0.5b run_id…
2026-12-15 03:06:44 [info     ] forensic_agent.done            case_id=INC-EVAL-001 ms=17915
2026-12-15 03:06:44 [info     ] responder_agent.start          case_id=INC-EVAL-001
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
