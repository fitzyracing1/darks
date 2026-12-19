<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 9145 · **Generated:** 2026-12-19T00:47:18.152Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Publish Images" workflow failing on main since 2026-12-16
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Publish Images** workflow (`.github/workflows/publish-images.yml`) on `main` has been failing since 2026-12-16. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/50406624948 — dark (conclusion: `failure`), 2026-12-18 23:01 UTC
- Dark since: 2026-12-16 20:48 UTC (first run of the current streak)
- Job / step: `connectors (amd64)` → `Run docker/setup-buildx-action@37fe631027851001ddb9b187196cc803df7f5f0e`
- Likely cause: ERROR: Error response from daemon: Head "https://registry-1.docker.io/v2/moby/buildkit/manifests/buildx-stable-1": denied: <!DOCTYPE html><html lang="en-US"><head><title>Just a moment...</title><meta http-equiv="Content-Type" content="text/

<details><summary>End of the job log</summary>

```
#1 pulling image moby/buildkit:buildx-stable-1
#1 pulling image moby/buildkit:buildx-stable-1 0.2s done
#1 ERROR: Error response from daemon: Head "https://registry-1.docker.io/v2/moby/buildkit/manifests/buildx-stable-1": denied: <!DOCTYPE html><html lang="en-US"><head><title>Just a moment...</title><meta http-equiv="Cont…
------
 > [internal] booting buildkit:
------
ERROR: Error response from daemon: Head "https://registry-1.docker.io/v2/moby/buildkit/manifests/buildx-stable-1": denied: <!DOCTYPE html><html lang="en-US"><head><title>Just a moment...</title><meta http-equiv="Content…
##[error]ERROR: Error response from daemon: Head "https://registry-1.docker.io/v2/moby/buildkit/manifests/buildx-stable-1": denied: <!DOCTYPE html><html lang="en-US"><head><title>Just a moment...</title><meta http-equiv…
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
