<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9656 · **Generated:** 2026-12-04T06:48:52.586Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CI Rust", "CI Lint")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47204561613 — dark (conclusion: `failure`), 2026-12-03 21:14 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Crate package verification` → `Install system dependencies`
- Likely cause: collect2: error: ld returned 1 exit status

<details><summary>End of the job log</summary>

```
[100%] Linking CXX shared library libheif.so
/usr/bin/x86_64-linux-gnu-ld.bfd: cannot find -lyuv: No such file or directory
/usr/bin/x86_64-linux-gnu-ld.bfd: cannot find -lwebm: No such file or directory
collect2: error: ld returned 1 exit status
make[2]: *** [libheif/CMakeFiles/heif.dir/build.make:1654: libheif/libheif.so.1.23.7] Error 1
make[1]: *** [CMakeFiles/Makefile2:151: libheif/CMakeFiles/heif.dir/all] Error 2
make: *** [Makefile:156: all] Error 2
##[error]Process completed with exit code 2.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47204562523 — dark (conclusion: `failure`), 2026-12-03 21:14 UTC
- Dark since: 2026-12-02 06:45 UTC (first run of the current streak)
- Job / step: `Generated e2e suites freshness` → `Verify generated e2e suites are current`
- Likely cause: [e2e:verify] ERROR task failed

<details><summary>End of the job log</summary>

```
@@ -54,5 +61,4 @@ void main() {
     final result = await XbergBridge.listValidators();
     expect(result, isNotNull);
   });
-
 }
[e2e:verify] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
