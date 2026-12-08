<!-- dark-draft: ruvnet/ruflo -->
<!-- draft-state: ready -->
# Upstream issue draft: ruvnet/ruflo

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ruvnet/ruflo/issues/new
- **Stars:** 83193 · **Generated:** 2026-12-08T12:45:02.939Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI/CD Pipeline" workflow failing on main since 2026-12-08
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI/CD Pipeline** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-08. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/ruvnet/ruflo/actions/runs/47968458158 — dark (conclusion: `failure`), 2026-12-08 02:09 UTC
- Dark since: 2026-12-08 02:09 UTC (first run of the current streak)
- Job / step: `Build & Package (windows-latest)` → `Daemon survives parent exit (Windows, regression`
- Likely cause: Cannot find module 'nostr-tools/pure' or its corresponding type declarations.

<details><summary>End of the job log</summary>

```
npm error code 2
npm error path D:\a\ruflo\ruflo\v3\@claude-flow\security
npm error command failed
npm error command C:\Windows\system32\cmd.exe /d /s /c npm run build
npm error > @claude-flow/security@3.0.8 build
npm error > tsc && node scripts/verify-oauth-exports.mjs
npm error
##[error]npm error src/keychain-adapter.ts(77,33): error TS2307: Cannot find module '@napi-rs/keyring' or its corresponding type declarations.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ruflo!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
