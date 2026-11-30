<!-- dark-draft: storytold/vectorcraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/vectorcraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/vectorcraft/issues/new
- **Stars:** 12221 · **Generated:** 2026-11-30T18:42:55.068Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("Windows ARM64", "FreeBSD", "VectorCraft unsigned nightly", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Windows ARM64 (`.github/workflows/windows-arm64.yml`)

- Latest run on `main`: https://github.com/storytold/vectorcraft/actions/runs/46358055127 — dark (conclusion: `cancelled`), 2026-11-30 05:12 UTC
- Dark since: 2026-11-29 05:10 UTC (first run of the current streak)
- Job / step: `windows-arm64 / package (cross-compiled on x64)` → `Build and package (unsigned)`
- Likely cause: The job has exceeded the maximum execution time of 1h30m0s

<details><summary>End of the job log</summary>

```
   Compiling enum-map v3.1.0
   Compiling vectorcraft v0.25.0 (D:\a\vectorcraft\vectorcraft\apps\vectorcraft)
   Compiling resvg v0.45.1
   Compiling egui_extras v0.37.0 (https://github.com/storytold/egui.git?rev=14c39fed181756be6f357c284354e0ab55b64443#14c39fed)
   Compiling craft-nightly v0.1.0 (https://github.com/storytold/craft-libs?rev=1f6c3a21f85ed96f8fd4ddd5a959d4e1edbedb24#1f6c3a21)
   Compiling vectorcraft-mcp v0.25.0 (D:\a\vectorcraft\vectorcraft\crates\mcp)
   Compiling vectorcraft-cli v0.25.0 (D:\a\vectorcraft\vectorcraft\apps\vectorcraft-cli)
##[error]The operation was canceled.
```

</details>

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/vectorcraft/actions/runs/46353189458 — dark (conclusion: `failure`), 2026-11-30 04:25 UTC
- Dark since: 2026-11-30 04:25 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: process didn't exit successfully: '/root/.rustup/toolchains/stable-x86_64-unknown-freebsd/bin/rustc --crate-name vectorcraft_ui_egui --edition=2024 crates/ui-egui/src/lib.rs --error-format=json --json=diagnostic-rendere…

<details><summary>End of the job log</summary>

```
   Compiling weezl v0.2.1
   Compiling socket2 v0.6.5
   Compiling craft-nightly v0.1.0 (https://github.com/storytold/craft-libs?rev=1f6c3a21f85ed96f8fd4ddd5a959d4e1edbedb24#1f6c3a21)
   Compiling vectorcraft-cli v0.25.0 (/home/runner/work/vectorcraft/vectorcraft/apps/vectorcraft-cli)
error: could not compile `vectorcraft-ui-egui` (lib test)
Caused by:
  process didn't exit successfully: `/root/.rustup/toolchains/stable-x86_64-unknown-freebsd/bin/rustc --crate-name vectorcraft_ui_egui --edition=2024 crates/ui-egui/src/lib.rs --error-format=json --json=diagnostic-rende…
##[error]Process completed with exit code 101.
```

</details>

### VectorCraft unsigned nightly (`.github/workflows/nightly.yml`)

- Latest run on `main`: https://github.com/storytold/vectorcraft/actions/runs/46369413665 — dark (conclusion: `failure`), 2026-11-30 06:51 UTC
- Dark since: 2026-11-30 06:51 UTC (first run of the current streak)
- Job / step: `unsigned / build-macos` → `Seal only the exact unsigned compiler bytes`
- Likely cause: release-ref nightly refused: producer/stable identity changed during compilation; never overwrite/delete/retry an existing tag or release

<details><summary>End of the job log</summary>

```
note: to see what the problems were, use the option `--future-incompat-report`, or run `cargo report future-incompatibilities --id 1`
/Users/runner/work/_temp/nightly-targets/nightly-v1/macos-aarch64/nightly-package.HLDH53/stage/VectorCraft Nightly.app/Contents/Info.plist: OK
Nightly artifact: /Users/runner/work/_temp/nightly-dist/macos-aarch64/vectorcraft-0.24.1-nightly.20261130.46369413665.1.gad642cb34cb4-macos-aarch64-nightly.zip
{"entrypoint": "VectorCraft Nightly.app/Contents/MacOS/VectorCraft", "expanded_bytes": 343008728, "feed_admitted": false, "inventory_only": true, "members": 27, "runtime_qualified": false, "signature_verified": false}
{"entrypoint": "VectorCraft Nightly.app/Contents/MacOS/VectorCraft", "expanded_bytes": 343008728, "feed_admitted": false, "inventory_only": true, "members": 27, "runtime_qualified": false, "signature_verified": false}
{'exact_version_and_flavor': True, 'isolated_selector': 'nightly-v1', 'runtime_qualified': False}
release-ref nightly refused: producer/stable identity changed during compilation; never overwrite/delete/retry an existing tag or release
##[error]Process completed with exit code 1.
```

</details>

### SonarCloud (`.github/workflows/sonarcloud.yml`)

- Latest run on `main`: https://github.com/storytold/vectorcraft/actions/runs/46458943579 — dark (conclusion: `failure`), 2026-11-30 16:11 UTC
- Dark since: 2026-11-30 12:22 UTC (first run of the current streak)
- Job / step: `sonarcloud / SonarCloud Scan` → `Fail on Rust shard test failures`
- Likely cause: Coverage shard 2 tests failed (exit 100); analysis was still uploaded

<details><summary>End of the job log</summary>

```
17:54:13.205 INFO  Successfully sent architecture data
17:54:13.205 INFO  ------------- Upload SCA dependency files
17:54:15.114 INFO  Sensor cache published successfully
17:54:17.069 INFO  Analysis total time: 6:14.582 min
17:54:17.071 INFO  SonarScanner Engine completed successfully
17:54:17.294 INFO  EXECUTION SUCCESS
17:54:17.295 INFO  Total time: 6:21.662s
##[error]Coverage shard 2 tests failed (exit 100); analysis was still uploaded
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining vectorcraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
