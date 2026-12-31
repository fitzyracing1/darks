<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 9985 · **Generated:** 2026-12-31T00:48:19.808Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("Grading integrity", "Publish Images", "Container egress")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Grading integrity (`.github/workflows/grading-integrity.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52866077711 — dark (conclusion: `failure`), 2026-12-30 23:56 UTC
- Dark since: 2026-12-28 14:43 UTC (first run of the current streak)
- Job / step: `No run on main ended cancelled` → `Ask the Actions API what actually ran`
- Likely cause: the cancellation is correct, record it in that gate's EXCEPTIONS with the

<details><summary>End of the job log</summary>

```
Find out why it was cancelled. If a concurrency group did it,
scripts/check_workflow_concurrency.py explains the shape and the fix. If
the cancellation is correct, record it in that gate's EXCEPTIONS with the
reason and what is lost.
Re-run it rather than excusing it, and do so now: the window above is the
whole of what this gate can see, so once the run ages out of it this
report goes green with nothing fixed.
##[error]Process completed with exit code 1.
```

</details>

### Publish Images (`.github/workflows/publish-images.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52866077766 — dark (conclusion: `failure`), 2026-12-30 23:56 UTC
- Dark since: 2026-12-30 19:27 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Container egress (`.github/workflows/container-egress.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52866078135 — dark (conclusion: `failure`), 2026-12-30 23:56 UTC
- Dark since: 2026-12-30 23:56 UTC (first run of the current streak)
- Job / step: `A running container makes no outbound call` → `The probe can see egress`
- Likely cause: ERROR: the probe could not run: Command '['docker', 'run', '-d', '--name', 'aisoc-egress-dns-a67e0f9a', '--network', 'aisoc-egress-a67e0f9a', 'python:3.11-slim', 'python', '-c', '\nimport socket, sys\n\ndef qname(packet…

<details><summary>End of the job log</summary>

```
#28 unpacking to ghcr.io/beenuar/aisoc-core-api:latest 5.4s done
#28 DONE 26.0s
 Image ghcr.io/beenuar/aisoc-fusion:latest Built
 Image ghcr.io/beenuar/aisoc-core-api:latest Built
#29 [api] resolving provenance for metadata file
#29 DONE 0.0s
ERROR: the probe could not run: Command '['docker', 'run', '-d', '--name', 'aisoc-egress-dns-a67e0f9a', '--network', 'aisoc-egress-a67e0f9a', 'python:3.11-slim', 'python', '-c', '\nimport socket, sys\n\ndef qname(packet…
##[error]Process completed with exit code 2.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
