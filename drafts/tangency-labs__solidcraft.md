<!-- dark-draft: tangency-labs/solidcraft -->
<!-- draft-state: ready -->
# Upstream issue draft: tangency-labs/solidcraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/tangency-labs/solidcraft/issues/new
- **Stars:** 19188 · **Generated:** 2026-11-30T06:58:00.847Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Pages (`.github/workflows/pages.yml`): [issue #17903](https://github.com/tangency-labs/solidcraft/issues/17903) "solidcraft: the Preferences pages (Appearance, Layout, Graphics, Navigation) as kit pages"
- External corpus (`.github/workflows/external-corpus.yml`): [issue #10788](https://github.com/tangency-labs/solidcraft/issues/10788) "CI: external-corpus failing: 5 NIST STEP files exceed 0.10% volume tolerance (e.g. nist_ctc_04_ap203 -17.77%)"
- Claim (`.github/workflows/claim.yml`): [issue #6739](https://github.com/tangency-labs/solidcraft/issues/6739) "Claim bot: a cross-reference blocks legitimate PRs, and the bot cannot post its own message", [issue #4405](https://github.com/tangency-labs/solidcraft/issues/4405) "Claim bot: some claim PRs fail with 403 "Resource not accessible by integration""
- Docker (`.github/workflows/docker.yml`): [issue #14063](https://github.com/tangency-labs/solidcraft/issues/14063) "Native server-side project storage for Docker / self-hosted installations", [issue #20820](https://github.com/tangency-labs/solidcraft/issues/20820) "Publish a Docker/web image variant with the optional bundled-render-library texture/HDR pack"
- Kernel rig (`.github/workflows/kernel-rig.yml`): [issue #11647](https://github.com/tangency-labs/solidcraft/issues/11647) "Remove the kernel rig's transitional checks when the kernel cases run in solidcore", [issue #13820](https://github.com/tangency-labs/solidcraft/issues/13820) "CI: SolidCraft's kernel rig as solidcore's operation-level gate, by area, with per-area known-failing lists and the parity gap to the fork", [issue #13717](https://github.com/tangency-labs/solidcraft/issues/13717) "Kernel rig CI deadline: G2 boss-root fillet leaves 711 cases unrun", [issue #13715](https://github.com/tangency-labs/solidcraft/issues/13715) "Kernel rig: a traced miss before a malformed pick grades the case unsupported instead of failing"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("SolidCore nightly", "Release", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### SolidCore nightly (`.github/workflows/solidcore-nightly.yml`)

- Latest run on `main`: https://github.com/tangency-labs/solidcraft/actions/runs/46349009736 — dark (conclusion: `failure`), 2026-11-30 03:45 UTC
- Dark since: 2026-11-30 03:45 UTC (first run of the current streak)
- Job / step: `SolidCore slow checks` → `Slow regressions`
- Likely cause: error: test failed, to rerun pass '-p solidcore --test geometry'

<details><summary>End of the job log</summary>

```
thread 'max_solve_branches_tiny_torus::max_solve_branches_tiny_torus_booleans_finish' (4989) panicked at crates/solidcore/tests/geometry/../max_solve_branches_tiny_torus.rs:36:13:
tiny-scale box / torus intersection failed: topology::brep::p6: no radial sector of the edge takes the new edge use; caused by topology::edge: no radial sector lies between the faces
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
failures:
    max_solve_branches_tiny_torus::max_solve_branches_tiny_torus_booleans_finish
test result: FAILED. 0 passed; 1 failed; 0 ignored; 0 measured; 494 filtered out; finished in 0.07s
error: test failed, to rerun pass `-p solidcore --test geometry`
##[error]Process completed with exit code 101.
```

</details>

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/tangency-labs/solidcraft/actions/runs/46356879277 — dark (conclusion: `failure`), 2026-11-30 05:01 UTC
- Dark since: 2026-11-30 05:01 UTC (first run of the current streak)
- Job / step: `Flatpak x86_64` → `Build the Flatpak bundle`
- Likely cause: Flatpak desktop smoke failed: Command '['flatpak', 'run', '--user', '--command=bash', 'io.tangencylabs.solidcraft', '-c', '\nset -euo pipefail\nwork=$(mktemp -d)\nexport XDG_CONFIG_HOME="$work/config" XDG_DATA_HOME="$wo…

<details><summary>End of the job log</summary>

```
dbus-daemon[7002]: [session uid=1001 pid=7002] Successfully activated service 'org.freedesktop.portal.Flatpak'
dbus-daemon[7023]: Activating service name='org.a11y.atspi.Registry' requested by ':1.0' (uid=1001 pid=7026 comm="xdg-dbus-proxy --args=36")
dbus-daemon[7023]: Successfully activated service 'org.a11y.atspi.Registry'
SpiRegistry daemon is running with well-known name - org.a11y.atspi.Registry
Flatpak desktop smoke failed: Command '['flatpak', 'run', '--user', '--command=bash', 'io.tangencylabs.solidcraft', '-c', '\nset -euo pipefail\nwork=$(mktemp -d)\nexport XDG_CONFIG_HOME="$work/config" XDG_DATA_HOME="$wo…
Flatpak desktop smoke failed: Command '['dbus-run-session', '--', '/usr/bin/python3', '/home/runner/_work/solidcraft/solidcraft/packaging/linux/flatpak-smoke.py', '--probe', '--gl-saved-four']' returned non-zero exit st…
x11: default sandbox desktop startup and modelling PASS
##[error]Process completed with exit code 1.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/tangency-labs/solidcraft/actions/runs/46368547800 — dark (conclusion: `cancelled`), 2026-11-30 06:44 UTC
- Dark since: 2026-11-30 06:44 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining solidcraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
