<!-- dark-draft: tangency-labs/solidcraft -->
<!-- draft-state: ready -->
# Upstream issue draft: tangency-labs/solidcraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/tangency-labs/solidcraft/issues/new
- **Stars:** 18998 · **Generated:** 2026-11-29T06:44:09.141Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Skipped: upstream already tracking

- Pages (`.github/workflows/pages.yml`): [issue #17903](https://github.com/tangency-labs/solidcraft/issues/17903) "solidcraft: the Preferences pages (Appearance, Layout, Graphics, Navigation) as kit pages"
- Docker (`.github/workflows/docker.yml`): [issue #14063](https://github.com/tangency-labs/solidcraft/issues/14063) "Native server-side project storage for Docker / self-hosted installations", [issue #20820](https://github.com/tangency-labs/solidcraft/issues/20820) "Publish a Docker/web image variant with the optional bundled-render-library texture/HDR pack"
- Claim (`.github/workflows/claim.yml`): [issue #6739](https://github.com/tangency-labs/solidcraft/issues/6739) "Claim bot: a cross-reference blocks legitimate PRs, and the bot cannot post its own message", [issue #4405](https://github.com/tangency-labs/solidcraft/issues/4405) "Claim bot: some claim PRs fail with 403 "Resource not accessible by integration""
- Kernel rig (`.github/workflows/kernel-rig.yml`): [issue #11647](https://github.com/tangency-labs/solidcraft/issues/11647) "Remove the kernel rig's transitional checks when the kernel cases run in solidcore", [issue #13820](https://github.com/tangency-labs/solidcraft/issues/13820) "CI: SolidCraft's kernel rig as solidcore's operation-level gate, by area, with per-area known-failing lists and the parity gap to the fork", [issue #13717](https://github.com/tangency-labs/solidcraft/issues/13717) "Kernel rig CI deadline: G2 boss-root fillet leaves 711 cases unrun", [issue #13715](https://github.com/tangency-labs/solidcraft/issues/13715) "Kernel rig: a traced miss before a malformed pick grades the case unsupported instead of failing"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("CI", "Release", "Packaging lint", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/tangency-labs/solidcraft/actions/runs/46234244819 — dark (conclusion: `cancelled`), 2026-11-29 06:36 UTC
- Dark since: 2026-11-29 00:39 UTC (first run of the current streak)
- Likely cause: run cancelled

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/tangency-labs/solidcraft/actions/runs/46227324721 — dark (conclusion: `failure`), 2026-11-29 05:01 UTC
- Dark since: 2026-11-29 05:01 UTC (first run of the current streak)
- Job / step: `Flatpak aarch64` → `Build the Flatpak bundle`
- Likely cause: Flatpak desktop smoke failed: Command '['flatpak', 'run', '--user', '--command=bash', 'io.tangencylabs.solidcraft', '-c', '\nset -euo pipefail\nwork=$(mktemp -d)\nexport XDG_CONFIG_HOME="$work/config" XDG_DATA_HOME="$wo…

<details><summary>End of the job log</summary>

```
dbus-daemon[6749]: [session uid=1001 pid=6749] Activating service name='org.freedesktop.Flatpak' requested by ':1.0' (uid=1001 pid=6751 comm="flatpak run --user --command=bash io.tangencylabs.")
dbus-daemon[6749]: [session uid=1001 pid=6749] Successfully activated service 'org.freedesktop.Flatpak'
dbus-daemon[6749]: [session uid=1001 pid=6749] Activating service name='org.freedesktop.portal.Flatpak' requested by ':1.5' (uid=1001 pid=6765 comm="xdg-dbus-proxy --args=36")
dbus-daemon[6749]: [session uid=1001 pid=6749] Successfully activated service 'org.freedesktop.portal.Flatpak'
Flatpak desktop smoke failed: Command '['flatpak', 'run', '--user', '--command=bash', 'io.tangencylabs.solidcraft', '-c', '\nset -euo pipefail\nwork=$(mktemp -d)\nexport XDG_CONFIG_HOME="$work/config" XDG_DATA_HOME="$wo…
Flatpak desktop smoke failed: Command '['dbus-run-session', '--', '/usr/bin/python3', '/home/runner/_work/solidcraft/solidcraft/packaging/linux/flatpak-smoke.py', '--probe', '--gl-saved-four']' returned non-zero exit st…
x11: default sandbox desktop startup and modelling PASS
##[error]Process completed with exit code 1.
```

</details>

### Packaging lint (`.github/workflows/packaging-lint.yml`)

- Latest run on `main`: https://github.com/tangency-labs/solidcraft/actions/runs/46234226208 — dark (conclusion: `cancelled`), 2026-11-29 06:36 UTC
- Dark since: 2026-11-29 06:36 UTC (first run of the current streak)
- Job / step: `lint` → `Run actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1`
- Likely cause: Canceling since a higher priority waiting request for packaging-lint-refs/heads/main exists

<details><summary>End of the job log</summary>

```
[command]/usr/local/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
[command]/usr/local/bin/git config --file /home/runner/_work/_temp/git-credentials-f00dfb19-8e1e-461c-a4cc-89ef249d3b0b.config http.https://github.com/.extraheader AUTHORIZATION: basic ***
[command]/usr/local/bin/git config --local includeIf.gitdir:/home/runner/_work/solidcraft/solidcraft/.git.path /home/runner/_work/_temp/git-credentials-f00dfb19-8e1e-461c-a4cc-89ef249d3b0b.config
[command]/usr/local/bin/git config --local includeIf.gitdir:/home/runner/_work/solidcraft/solidcraft/.git/worktrees/*.path /home/runner/_work/_temp/git-credentials-f00dfb19-8e1e-461c-a4cc-89ef249d3b0b.config
[command]/usr/local/bin/git config --local includeIf.gitdir:/github/workspace/.git.path /github/runner_temp/git-credentials-f00dfb19-8e1e-461c-a4cc-89ef249d3b0b.config
[command]/usr/local/bin/git config --local includeIf.gitdir:/github/workspace/.git/worktrees/*.path /github/runner_temp/git-credentials-f00dfb19-8e1e-461c-a4cc-89ef249d3b0b.config
[command]/usr/local/bin/git -c protocol.version=2 fetch --no-tags --prune --no-recurse-submodules --depth=1 origin +a2877dd995164389127a5c30bfc4ec6fcb89b6c1:refs/remotes/origin/main
##[error]The operation was canceled.
```

</details>

### Mirror to SolidCore (`.github/workflows/solidcore-mirror.yml`)

- Latest run on `main`: https://github.com/tangency-labs/solidcraft/actions/runs/46234232378 — dark (conclusion: `cancelled`), 2026-11-29 06:36 UTC
- Dark since: 2026-11-29 06:36 UTC (first run of the current streak)
- Likely cause: run cancelled

### Fillet rig (`.github/workflows/fillet-rig.yml`)

- Latest run on `main`: https://github.com/tangency-labs/solidcraft/actions/runs/46234238577 — dark (conclusion: `cancelled`), 2026-11-29 06:36 UTC
- Dark since: 2026-11-29 06:36 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining solidcraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
