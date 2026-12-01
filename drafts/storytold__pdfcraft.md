<!-- dark-draft: storytold/pdfcraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/pdfcraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/pdfcraft/issues/new
- **Stars:** 22292 · **Generated:** 2026-12-01T18:49:02.622Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("FreeBSD", "CI", "Release")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/pdfcraft/actions/runs/46570390628 — dark (conclusion: `failure`), 2026-12-01 03:41 UTC
- Dark since: 2026-11-29 03:31 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: The action has timed out.

<details><summary>End of the job log</summary>

```
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
   Doc-tests pdfcraft_xfdf
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
error: 1 target failed:
    `-p pdfcraft --bin pdfcraft`
##[error]Process completed with exit code 101.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/storytold/pdfcraft/actions/runs/46621347932 — dark (conclusion: `cancelled`), 2026-12-01 09:55 UTC
- Dark since: 2026-11-30 12:45 UTC (first run of the current streak)
- Job / step: `gate / gate (windows-latest)` → `Gate`
- Likely cause: The job has exceeded the maximum execution time of 1h30m0s

<details><summary>End of the job log</summary>

```
test tests::proptests::prop_crop_image_malformed_inputs ... ok
test tests::q_inside_a_text_object_restores_the_text_matrices ... ok
test tests::reading_follows_form_xobjects ... ok
test tests::proptests::prop_is_entire_page_wrapped_arbitrary_bytes ... ok
test tests::reading_follows_forms_however_their_resources_are_stored ... ok
test tests::reading_images_stops_at_the_page_record_limit ... ok
test tests::reading_keeps_dotted_leader_entries_whole_and_in_order ... ok
##[error]The operation was canceled.
```

</details>

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/storytold/pdfcraft/actions/runs/46562411307 — dark (conclusion: `failure`), 2026-12-01 02:36 UTC
- Dark since: 2026-12-01 02:36 UTC (first run of the current streak)
- Job / step: `release / FreeBSD x86_64` → `Start the FreeBSD VM`
- Likely cause: ssh exited with code 21

<details><summary>End of the job log</summary>

```
Exec SSH: mkdir -p /home/runner/work
Warning: Permanently added '[127.0.0.1]:10022' (ED25519) to the list of known hosts.
Syncing via Rsync
[command]/usr/bin/rsync -artopg --rsync-path=sh -c 'PATH=$PATH:/usr/local/bin:/usr/local/sbin:/usr/pkg/bin:/usr/pkg/sbin:/opt/local/bin:/opt/local/sbin exec rsync "$@"' rsync --exclude _actions --exclude _PipelineMappin…
Warning: Permanently added '[127.0.0.1]:10022' (ED25519) to the list of known hosts.
Exec SSH: [ -L "$HOME/work" ] || ln -s /home/runner/work $HOME/work
Warning: Permanently added '[127.0.0.1]:10022' (ED25519) to the list of known hosts.
##[error]ssh exited with code 21
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining pdfcraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
