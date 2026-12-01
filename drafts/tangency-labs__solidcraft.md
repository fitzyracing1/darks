<!-- dark-draft: tangency-labs/solidcraft -->
<!-- draft-state: ready -->
# Upstream issue draft: tangency-labs/solidcraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/tangency-labs/solidcraft/issues/new
- **Stars:** 19368 · **Generated:** 2026-12-01T07:00:37.107Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- Pages (`.github/workflows/pages.yml`): [issue #17903](https://github.com/tangency-labs/solidcraft/issues/17903) "solidcraft: the Preferences pages (Appearance, Layout, Graphics, Navigation) as kit pages"
- External corpus (`.github/workflows/external-corpus.yml`): [issue #10788](https://github.com/tangency-labs/solidcraft/issues/10788) "CI: external-corpus failing: 5 NIST STEP files exceed 0.10% volume tolerance (e.g. nist_ctc_04_ap203 -17.77%)"
- Claim (`.github/workflows/claim.yml`): [issue #6739](https://github.com/tangency-labs/solidcraft/issues/6739) "Claim bot: a cross-reference blocks legitimate PRs, and the bot cannot post its own message", [issue #4405](https://github.com/tangency-labs/solidcraft/issues/4405) "Claim bot: some claim PRs fail with 403 "Resource not accessible by integration""

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("SolidCore nightly", "Release")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### SolidCore nightly (`.github/workflows/solidcore-nightly.yml`)

- Latest run on `main`: https://github.com/tangency-labs/solidcraft/actions/runs/46571801991 — dark (conclusion: `failure`), 2026-12-01 03:53 UTC
- Dark since: 2026-12-01 03:53 UTC (first run of the current streak)
- Job / step: `SolidCore slow checks` → `Slow regressions`
- Likely cause: error: test failed, to rerun pass '-p solidcore --test geometry'

<details><summary>End of the job log</summary>

```
thread 'max_solve_branches_tiny_torus::max_solve_branches_tiny_torus_booleans_finish' (5006) panicked at crates/solidcore/tests/geometry/../max_solve_branches_tiny_torus.rs:36:13:
tiny-scale box / torus intersection failed: topology::brep::p6: no radial sector of the edge takes the new edge use; caused by topology::edge: no radial sector lies between the faces
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
failures:
    max_solve_branches_tiny_torus::max_solve_branches_tiny_torus_booleans_finish
test result: FAILED. 0 passed; 1 failed; 0 ignored; 0 measured; 495 filtered out; finished in 0.07s
error: test failed, to rerun pass `-p solidcore --test geometry`
##[error]Process completed with exit code 101.
```

</details>

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/tangency-labs/solidcraft/actions/runs/46580018191 — dark (conclusion: `failure`), 2026-12-01 05:02 UTC
- Dark since: 2026-12-01 05:02 UTC (first run of the current streak)
- Job / step: `Python wheel and CLI archives` → `Check the wheel downloads its CLI from these files`
- Likely cause: Artifact download URL: https://github.com/tangency-labs/solidcraft/actions/runs/46580018191/artifacts/15457610328

<details><summary>End of the job log</summary>

```
Uploaded bytes 287522111
Finished uploading artifact content to blob storage!
SHA256 digest of uploaded artifact is 7ca37d4426aeb66797c1dd949d183cdfc0d6d80289553e42837b115764d4eb9d
Finalizing artifact upload
Artifact release-python successfully finalized. Artifact ID 15457610328
Artifact release-python has been successfully uploaded! Final size is 287522111 bytes. Artifact ID is 15457610328
Artifact download URL: https://github.com/tangency-labs/solidcraft/actions/runs/46580018191/artifacts/15457610328
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining solidcraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
