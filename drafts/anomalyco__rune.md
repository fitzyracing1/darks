<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10211 · **Generated:** 2026-12-10T18:47:19.002Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Skipped: upstream already tracking

- android (`.github/workflows/android.yml`): [issue #110](https://github.com/anomalyco/rune/issues/110) "iOS and Android: an app built on Rune can pass an independent WCAG 2.1 A and AA audit"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on dev ("www", "check", "ios", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48617966323 — dark (conclusion: `cancelled`), 2026-12-10 18:35 UTC
- Dark since: 2026-12-08 22:17 UTC (first run of the current streak)
- Job / step: `build` → `Test the page`
- Likely cause: Canceling since a higher priority waiting request for www-dev exists

<details><summary>End of the job log</summary>

```
   Compiling zerofrom v0.1.8
   Compiling thiserror-impl v2.0.21
   Compiling yoke v0.8.4
   Compiling displaydoc v0.2.7
   Compiling zerovec v0.11.9
   Compiling quick-xml v0.41.0
   Compiling zerocopy-derive v0.8.63
##[error]The operation was canceled.
```

</details>

### check (`.github/workflows/check.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48617966444 — dark (conclusion: `cancelled`), 2026-12-10 18:35 UTC
- Dark since: 2026-12-10 06:10 UTC (first run of the current streak)
- Job / step: `check` → `Run cargo check -p rune -p rune-headless -p rune-kit`
- Likely cause: Canceling since a higher priority waiting request for check-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
    |          ^^^^^^^^^^^^
    |
help: replace the use of the deprecated method
    |
254 -     slot.fetch_update(Ordering::Relaxed, Ordering::Relaxed, |prev| (!has_portal_text_scale(prev)).then_some(next))
254 +     slot.try_update(Ordering::Relaxed, Ordering::Relaxed, |prev| (!has_portal_text_scale(prev)).then_some(next))
    |
##[error]The operation was canceled.
```

</details>

### ios (`.github/workflows/ios.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48617673909 — dark (conclusion: `cancelled`), 2026-12-10 18:33 UTC
- Dark since: 2026-12-10 06:39 UTC (first run of the current streak)
- Job / step: `ios`
- Likely cause: Canceling since a higher priority waiting request for ios-refs/heads/dev exists

### clippy (`.github/workflows/clippy.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48617967221 — dark (conclusion: `cancelled`), 2026-12-10 18:35 UTC
- Dark since: 2026-12-10 12:37 UTC (first run of the current streak)
- Job / step: `clippy` → `Run cargo clippy --workspace --all-targets`
- Likely cause: Canceling since a higher priority waiting request for clippy-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
    |          ^^^^^^^^^^^^
    |
help: replace the use of the deprecated method
    |
254 -     slot.fetch_update(Ordering::Relaxed, Ordering::Relaxed, |prev| (!has_portal_text_scale(prev)).then_some(next))
254 +     slot.try_update(Ordering::Relaxed, Ordering::Relaxed, |prev| (!has_portal_text_scale(prev)).then_some(next))
    |
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
