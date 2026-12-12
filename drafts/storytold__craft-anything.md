<!-- dark-draft: storytold/craft-anything -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/craft-anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/craft-anything/issues/new
- **Stars:** 51809 · **Generated:** 2026-12-12T00:59:08.209Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Craft Anything unsigned nightly" workflow failing on main since 2026-12-11
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Craft Anything unsigned nightly** workflow (`.github/workflows/nightly.yml`) on `main` has been failing since 2026-12-11. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/storytold/craft-anything/actions/runs/48737794540 — dark (conclusion: `failure`), 2026-12-11 07:37 UTC
- Dark since: 2026-12-11 07:37 UTC (first run of the current streak)
- Job / step: `unsigned / attest` → `Attest actual independently hashed unsigned payload, never a caller digest`
- Likely cause: InternalError: error creating tlog entry - (500) unexpected result from transparency log

<details><summary>End of the job log</summary>

```
(Use `node --trace-deprecation ...` to show where the warning was created)
SHA256 digest of downloaded artifact is c90e09b6cf229a7961f9d0c15a700ea6386216b2ea94f73222274ccec8ab6ba0
Artifact download completed successfully.
Total of 1 artifact(s) downloaded
Download artifact has finished successfully
##[start-action display=Attest;id=__actions_attest-build-provenance.attest]
Attestation type: Build Provenance
##[error]InternalError: error creating tlog entry - (500) unexpected result from transparency log
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining craft-anything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
