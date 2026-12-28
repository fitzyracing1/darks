<!-- dark-draft: google-gemini/gemini-cli -->
<!-- draft-state: ready -->
# Upstream issue draft: google-gemini/gemini-cli

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/google-gemini/gemini-cli/issues/new
- **Stars:** 110315 · **Generated:** 2026-12-28T00:53:19.638Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("📋 Gemini Scheduled Issue Triage", "Release: Nightly", "🧠 Gemini CLI Bot: Brain")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### 📋 Gemini Scheduled Issue Triage (`.github/workflows/gemini-scheduled-issue-triage.yml`)

- Latest run on `main`: https://github.com/google-gemini/gemini-cli/actions/runs/52193927526 — dark (conclusion: `failure`), 2026-12-28 00:18 UTC
- Dark since: 2026-11-11 14:07 UTC (first run of the current streak)
- Job / step: `triage-issues` → `Run Standard Triage Analysis`
- Likely cause: google-github-actions/auth failed with: failed to generate Google Cloud federated token: operation=token_exchange, endpoint_class=sts.googleapis.com, status=400, error_class=non_retryable_http_response, attempt=1/4, response_message=The tar

<details><summary>End of the job log</summary>

```
##[start-action display=Configure Gemini CLI;id=gemini_standard_issue_analysis.__run]
##[end-action id=gemini_standard_issue_analysis.__run;outcome=success;conclusion=success;duration_ms=11]
##[start-action display=Install Custom Commands;id=gemini_standard_issue_analysis.__run_2]
##[end-action id=gemini_standard_issue_analysis.__run_2;outcome=success;conclusion=success;duration_ms=12]
##[start-action display=Authenticate to Google Cloud;id=gemini_standard_issue_analysis.auth]
Created credentials file at "/home/runner/work/gemini-cli/gemini-cli/gha-creds-9ac436b549f4025b.json"
##[warning]WorkloadIdentityFederationClient.getToken: [redacted] request failed: operation=token_exchange, endpoint_class=sts.googleapis.com, status=400, error_class=non_retryable_http_response, attempt=1/4
##[error]google-github-actions/auth failed with: failed to generate Google Cloud federated token: [redacted] endpoint_class=sts.googleapis.com, status=400, error_class=non_retryable_http_response, attempt…
```

</details>

### Release: Nightly (`.github/workflows/release-nightly.yml`)

- Latest run on `main`: https://github.com/google-gemini/gemini-cli/actions/runs/52193984322 — dark (conclusion: `failure`), 2026-12-28 00:19 UTC
- Dark since: 2026-12-28 00:19 UTC (first run of the current streak)
- Job / step: `build-mac / Build Unsigned (x64)` → `Build Binary`
- Likely cause: 1: 0x104dbb058 node::AsyncHooks::FailWithCorruptedAsyncStack(double) [/Users/runner/hostedtoolcache/node/20.20.2/x64/bin/node]

<details><summary>End of the job log</summary>

```
11: 0x1059ebee3 uv__io_poll [/Users/runner/hostedtoolcache/node/20.20.2/x64/bin/node]
12: 0x1059d8a30 uv_run [/Users/runner/hostedtoolcache/node/20.20.2/x64/bin/node]
13: 0x104d7b793 node::SpinEventLoopInternal(node::Environment*) [/Users/runner/hostedtoolcache/node/20.20.2/x64/bin/node]
14: 0x104ec6ca3 node::NodeMainInstance::Run() [/Users/runner/hostedtoolcache/node/20.20.2/x64/bin/node]
15: 0x104e3708d node::Start(int, char**) [/Users/runner/hostedtoolcache/node/20.20.2/x64/bin/node]
16: 0x20a9741d8
Build step failed: Command failed with exit code 1: npm
##[error]Process completed with exit code 1.
```

</details>

### 🧠 Gemini CLI Bot: Brain (`.github/workflows/gemini-cli-bot-brain.yml`)

- Latest run on `main`: https://github.com/google-gemini/gemini-cli/actions/runs/52195000400 — dark (conclusion: `failure`), 2026-12-28 00:27 UTC
- Dark since: 2026-12-28 00:27 UTC (first run of the current streak)
- Job / step: `Brain (Reasoning Layer)` → `Run Brain Phases`
- Likely cause: An unexpected critical error occurred: API key not valid. Please pass a valid API key. (Status: 400)

<details><summary>End of the job log</summary>

```
    at async retryWithBackoff (file:///home/runner/work/gemini-cli/gemini-cli/bundle/chunk-3X2X5B6W.js:333237:22)
    at async GeminiChat.makeApiCallAndProcessStream (file:///home/runner/work/gemini-cli/gemini-cli/bundle/chunk-3X2X5B6W.js:357406:28)
    at async GeminiChat.streamWithRetries (file:///home/runner/work/gemini-cli/gemini-cli/bundle/chunk-3X2X5B6W.js:356966:28)
    at async Turn.run (file:///home/runner/work/gemini-cli/gemini-cli/bundle/chunk-3X2X5B6W.js:358311:24) {
  status: 400
}
An unexpected critical error occurred: API key not valid. Please pass a valid API key. (Status: 400)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining gemini-cli!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
