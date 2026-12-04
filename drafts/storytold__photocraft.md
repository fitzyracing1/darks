<!-- dark-draft: storytold/photocraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/photocraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/photocraft/issues/new
- **Stars:** 82964 · **Generated:** 2026-12-04T18:40:59.978Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("CI", "Documentation", "SonarCloud")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/47371469743 — dark (conclusion: `cancelled`), 2026-12-04 16:02 UTC
- Dark since: 2026-12-04 08:22 UTC (first run of the current streak)
- Job / step: `cache prune` → `Prune replaced cache entries`
- Likely cause: The run was canceled by @aiongg.

<details><summary>End of the job log</summary>

```
##[start-action display=Prune;id=__storytold_craft-common-actions.__run]
delete v2-rust-795f1926b9a609c595a3e043593218ac3f18823f61945559c90cf3c1b6cfb86e-web-Linux-x64-c32414d5-bba323c5 (1.13 GB): replaced by v2-rust-795f1926b9a609c595a3e043593218ac3f18823f61945559c90cf3c1b6cfb86e-web-Linux-x…
refs/heads/main: 10 entries, 6.75 GB after this pass
finished: windows / build (windows-latest)
refs/heads/main: 10 entries, 6.75 GB after this pass
finished: web build and wasm size gate, gate / build (artcraft-k8s-main)
refs/heads/main: 10 entries, 6.75 GB after this pass
##[error]The operation was canceled.
```

</details>

### Documentation (`.github/workflows/docs.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/47392505536 — dark (conclusion: `cancelled`), 2026-12-04 17:57 UTC
- Dark since: 2026-12-04 11:26 UTC (first run of the current streak)
- Job / step: `mdBook build / gate (artcraft-k8s-main)`
- Likely cause: Canceling since a higher priority waiting request for docs-refs/heads/main exists

### SonarCloud (`.github/workflows/sonarcloud.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/47386794474 — dark (conclusion: `failure`), 2026-12-04 17:25 UTC
- Dark since: 2026-12-04 17:25 UTC (first run of the current streak)
- Job / step: `sonarcloud / Tests 3/4` → `Merge this shard's profiles`
- Likely cause: llvm-profdata could not merge shard 3's profiles (exit 1)

<details><summary>End of the job log</summary>

```
info: downloading component llvm-tools
  1.100.0-x86_64-unknown-linux-gnu updated - rustc 1.100.0 (0ef1bc386 2026-11-09) (from rustc 1.100.0 (0ef1bc386 2026-11-09))
Raw profiles: 24G in 5082 files
Filesystem      Size  Used Avail Use% Mounted on
/dev/root       145G   65G   81G  45% /
warning: profraw/shard-3-17080-9859988909478884944_0.profraw: invalid instrumentation profile data (file header is corrupt)
error: no profile can be merged
##[error]shard 3 wrote a truncated or corrupt coverage profile: profraw/shard-3-17080-9859988909478884944_0.profraw: invalid instrumentation profile data (file header is corrupt)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining photocraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
