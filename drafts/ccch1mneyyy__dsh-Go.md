<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 49189 · **Generated:** 2026-12-12T18:39:36.010Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("iOS compile", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### iOS compile (`.github/workflows/ios-compile.yml`)

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/49006539618 — dark (conclusion: `failure`), 2026-12-12 17:53 UTC
- Dark since: 2026-12-12 16:19 UTC (first run of the current streak)
- Job / step: `engine` → `Prepare the engine`
- Likely cause: rm: /Users/runner/work/dsh-Go/engine-work/run.eND7ds: Directory not empty

<details><summary>End of the job log</summary>

```
         ~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/homebrew/Cellar/python@3.15/3.15.2/Frameworks/Python.framework/Versions/3.15/lib/python3.15/pathlib/__init__.py", line 970, in open
    return io.open(self, mode, buffering, encoding, errors, newline)
           ~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
OSError: [Errno 22] Invalid argument: '/Users/runner/work/dsh-Go/engine-work/run.eND7ds/inputs/dsh-npm-ci.stdout'
rm: /Users/runner/work/dsh-Go/engine-work/run.eND7ds/inputs: Directory not empty
rm: /Users/runner/work/dsh-Go/engine-work/run.eND7ds: Directory not empty
##[error]    with self.open(mode='w', encoding=encoding, errors=errors, newline=newline) as f:
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/49006539678 — dark (conclusion: `failure`), 2026-12-12 17:53 UTC
- Dark since: 2026-12-12 17:53 UTC (first run of the current streak)
- Job / step: `Android JVM` → `Run gradle --stacktrace :app:testArm64DebugUnitTest -x :app:compileFlutterBuildArm64Debug`
- Likely cause: BUILD FAILED in 3m 33s

<details><summary>End of the job log</summary>

```
	at org.gradle.internal.execution.steps.IdentityCacheStep.execute(IdentityCacheStep.java:34)
	at org.gradle.internal.execution.steps.IdentifyStep.execute(IdentifyStep.java:44)
	at org.gradle.internal.execution.steps.IdentifyStep.execute(IdentifyStep.java:31)
	at org.gradle.internal.execution.impl.DefaultExecutionEngine$1.execute(DefaultExecutionEngine.java:68)
	at org.gradle.api.internal.tasks.execution.ExecuteActionsTaskExecuter.executeIfValid(ExecuteActionsTaskExecuter.java:132)
	... 61 more
BUILD FAILED in 3m 33s
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
