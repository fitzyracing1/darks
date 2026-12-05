<!-- dark-draft: anefzaoui/misterdownloadmanager -->
<!-- draft-state: ready -->
# Upstream issue draft: anefzaoui/misterdownloadmanager

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anefzaoui/misterdownloadmanager/issues/new
- **Stars:** 21437 · **Generated:** 2026-12-05T12:38:43.768Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-05
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-05. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/47512783173 — dark (conclusion: `failure`), 2026-12-05 11:06 UTC
- Dark since: 2026-12-05 11:06 UTC (first run of the current streak)
- Job / step: `linux-arm64` → `Tests`
- Likely cause: error: test failed, to rerun pass '-p mdm-torrent --lib'

<details><summary>End of the job log</summary>

```
thread 'tests::a_bound_session_sends_only_from_its_address' (31129) panicked at crates/torrent/src/lib.rs:2359:13:
done true; dht [127.0.0.2:33736, 127.0.0.2:33736, 127.0.0.2:33736] udp [127.0.0.2:38531] http [127.0.0.2:43111, 127.0.0.2:52441, 127.0.0.2:52233] peer [127.0.0.2:53167, 127.0.0.2:41929] uTP peer []
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
failures:
    tests::a_bound_session_sends_only_from_its_address
test result: FAILED. 116 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 62.75s
error: test failed, to rerun pass `-p mdm-torrent --lib`
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining misterdownloadmanager!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
