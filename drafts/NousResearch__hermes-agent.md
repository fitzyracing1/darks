<!-- dark-draft: NousResearch/hermes-agent -->
<!-- draft-state: ready -->
# Upstream issue draft: NousResearch/hermes-agent

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/NousResearch/hermes-agent/issues/new
- **Stars:** 272865 · **Generated:** 2026-12-15T18:42:40.101Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- CI (`.github/workflows/ci.yaml`): [issue #152690](https://github.com/NousResearch/hermes-agent/issues/152690) "CI: a growing share of ci.yaml runs end at creation with zero jobs ("workflow file issue"), including pushes to main"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Deploy Docs (Vercel)" workflow failing on main since 2026-12-15
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Deploy Docs (Vercel)** workflow (`.github/workflows/deploy-docs-vercel.yml`) on `main` has been failing since 2026-12-15. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/NousResearch/hermes-agent/actions/runs/49613655716 — dark (conclusion: `failure`), 2026-12-15 18:20 UTC
- Dark since: 2026-12-15 18:20 UTC (first run of the current streak)
- Job / step: `deploy` → `Pull production settings and routing`
- Likely cause: Vercel answered HTTP 404 for the microfrontends config: {"error":{"code":"project_not_found","message":"Project not found"}}

<details><summary>End of the job log</summary>

```
Vercel CLI 69.1.0
Retrieving project…
> Downloading `production` environment variables for hermes-docs
Downloading
✓ Created         .vercel/.env.production.local file
> Downloading project settings
Downloaded project settings to ~/_work/hermes-agent/hermes-agent/.vercel/project.json [0ms]
##[error]Vercel answered HTTP 404 for the microfrontends config: {"error":{"code":"project_not_found","message":"Project not found"}}
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining hermes-agent!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
