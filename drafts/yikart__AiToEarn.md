<!-- dark-draft: yikart/AiToEarn -->
<!-- draft-state: ready -->
# Upstream issue draft: yikart/AiToEarn

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/yikart/AiToEarn/issues/new
- **Stars:** 31440 · **Generated:** 2026-12-31T00:48:19.808Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Build Web Image" workflow failing on main since 2026-12-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Build Web Image** workflow (`.github/workflows/web-build.yml`) on `main` has been failing since 2026-12-30. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/yikart/AiToEarn/actions/runs/52716816324 — dark (conclusion: `failure`), 2026-12-30 09:00 UTC
- Dark since: 2026-12-30 09:00 UTC (first run of the current streak)
- Job / step: `build` → `Build and push application`
- Likely cause: buildx failed with: ERROR: failed to build: failed to solve: process "/bin/sh -c corepack enable pnpm && corepack prepare pnpm@latest --activate" did not complete successfully: exit code: 127

<details><summary>End of the job log</summary>

```
   5 |     RUN apk add --no-cache libc6-compat
   6 |
   7 | >>> RUN corepack enable pnpm && corepack prepare pnpm@latest --activate
   8 |
   9 |     WORKDIR /app
--------------------
ERROR: failed to build: failed to solve: process "/bin/sh -c corepack enable pnpm && corepack prepare pnpm@latest --activate" did not complete successfully: exit code: 127
##[error]buildx failed with: ERROR: failed to build: failed to solve: process "/bin/sh -c corepack enable pnpm && corepack prepare pnpm@latest --activate" did not complete successfully: exit code: 127
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining AiToEarn!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
