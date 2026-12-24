<!-- dark-draft: google-gemini/gemini-cli -->
<!-- draft-state: ready -->
# Upstream issue draft: google-gemini/gemini-cli

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/google-gemini/gemini-cli/issues/new
- **Stars:** 110208 · **Generated:** 2026-12-24T00:50:04.555Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("📋 Gemini Scheduled Issue Triage", "🧠 Gemini CLI Bot: Brain")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### 📋 Gemini Scheduled Issue Triage (`.github/workflows/gemini-scheduled-issue-triage.yml`)

- Latest run on `main`: https://github.com/google-gemini/gemini-cli/actions/runs/51471407287 — dark (conclusion: `failure`), 2026-12-24 00:16 UTC
- Dark since: 2026-11-11 14:07 UTC (first run of the current streak)
- Job / step: `triage-issues` → `Run Standard Triage Analysis`
- Likely cause: google-github-actions/auth failed with: failed to generate Google Cloud federated token: operation=token_exchange, endpoint_class=sts.googleapis.com, status=400, error_class=non_retryable_http_response, attempt=1/4, response_message=The tar

<details><summary>End of the job log</summary>

```
##[start-action display=Configure Gemini CLI;id=gemini_standard_issue_analysis.__run]
##[end-action id=gemini_standard_issue_analysis.__run;outcome=success;conclusion=success;duration_ms=13]
##[start-action display=Install Custom Commands;id=gemini_standard_issue_analysis.__run_2]
##[end-action id=gemini_standard_issue_analysis.__run_2;outcome=success;conclusion=success;duration_ms=14]
##[start-action display=Authenticate to Google Cloud;id=gemini_standard_issue_analysis.auth]
Created credentials file at "/home/runner/work/gemini-cli/gemini-cli/gha-creds-2b4ef2a1d588b012.json"
##[warning]WorkloadIdentityFederationClient.getToken: [redacted] request failed: operation=token_exchange, endpoint_class=sts.googleapis.com, status=400, error_class=non_retryable_http_response, attempt=1/4
##[error]google-github-actions/auth failed with: failed to generate Google Cloud federated token: [redacted] endpoint_class=sts.googleapis.com, status=400, error_class=non_retryable_http_response, attempt…
```

</details>

### 🧠 Gemini CLI Bot: Brain (`.github/workflows/gemini-cli-bot-brain.yml`)

- Latest run on `main`: https://github.com/google-gemini/gemini-cli/actions/runs/51472627332 — dark (conclusion: `failure`), 2026-12-24 00:24 UTC
- Dark since: 2026-12-24 00:24 UTC (first run of the current streak)
- Job / step: `Brain (Reasoning Layer)` → `Run Brain Phases`
- Likely cause: An unexpected critical error occurred: API key not valid. Please pass a valid API key. (Status: 400)

<details><summary>End of the job log</summary>

```
    at async retryWithBackoff (file:///home/runner/work/gemini-cli/gemini-cli/bundle/chunk-LRZQD2TL.js:332986:22)
    at async GeminiChat.makeApiCallAndProcessStream (file:///home/runner/work/gemini-cli/gemini-cli/bundle/chunk-LRZQD2TL.js:357155:28)
    at async GeminiChat.streamWithRetries (file:///home/runner/work/gemini-cli/gemini-cli/bundle/chunk-LRZQD2TL.js:356715:28)
    at async Turn.run (file:///home/runner/work/gemini-cli/gemini-cli/bundle/chunk-LRZQD2TL.js:358060:24) {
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
