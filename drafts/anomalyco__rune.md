<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 9897 · **Generated:** 2026-12-08T06:46:47.360Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Skipped: upstream already tracking

- android (`.github/workflows/android.yml`): [issue #3015](https://github.com/anomalyco/rune/issues/3015) "Web (Android, WebGL2): text inside card elements renders with missing glyphs", [issue #3229](https://github.com/anomalyco/rune/issues/3229) "Android RuneView: a pinned/centred modal scrim does not lay out a child column", [issue #4472](https://github.com/anomalyco/rune/issues/4472) "Android and iOS: every frame is drawn whole, so a blinking caret redraws the screen and its backdrop blurs", [issue #110](https://github.com/anomalyco/rune/issues/110) "iOS and Android: an app built on Rune can pass an independent WCAG 2.1 A and AA audit"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on dev ("www", "check", "ios", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48003884740 — dark (conclusion: `cancelled`), 2026-12-08 06:38 UTC
- Dark since: 2026-12-08 05:16 UTC (first run of the current streak)
- Likely cause: run cancelled

### check (`.github/workflows/check.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48003884739 — dark (conclusion: `cancelled`), 2026-12-08 06:38 UTC
- Dark since: 2026-12-08 06:33 UTC (first run of the current streak)
- Likely cause: run cancelled

### ios (`.github/workflows/ios.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48003884798 — dark (conclusion: `cancelled`), 2026-12-08 06:38 UTC
- Dark since: 2026-12-08 06:33 UTC (first run of the current streak)
- Likely cause: run cancelled

### clippy (`.github/workflows/clippy.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48003884735 — dark (conclusion: `cancelled`), 2026-12-08 06:38 UTC
- Dark since: 2026-12-08 06:38 UTC (first run of the current streak)
- Job / step: `clippy` → `Run actions/checkout@v5`
- Likely cause: Canceling since a higher priority waiting request for clippy-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
hint: 'development'. The just-created branch can be renamed via this command:
hint:
hint: 	git branch -m <name>
hint:
hint: Disable this message with "git config set advice.defaultBranchName false"
Initialized empty Git repository in /home/runner/work/rune/rune/.git/
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
