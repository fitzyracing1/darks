<!-- dark-draft: future-agi/omega -->
<!-- draft-state: ready -->
# Upstream issue draft: future-agi/omega

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/future-agi/omega/issues/new
- **Stars:** 8773 · **Generated:** 2027-01-02T12:36:41.080Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("Omega OSS CI", "Journeys", "Security scanning", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Omega OSS CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/future-agi/omega/actions/runs/53277899411 — dark (conclusion: `failure`), 2027-01-02 09:22 UTC
- Dark since: 2026-12-25 17:39 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Journeys (`.github/workflows/journeys.yml`)

- Latest run on `main`: https://github.com/future-agi/omega/actions/runs/53247601661 — dark (conclusion: `failure`), 2027-01-02 04:22 UTC
- Dark since: 2026-12-29 04:20 UTC (first run of the current streak)
- Job / step: `walk (core)` → `Run the walk`
- Likely cause: walk: FAILED: full-screen chat, trust accepted

<details><summary>End of the job log</summary>

```
   ok: the reply shows the tool call
   ok: the tool's result: one line read
   ok: the final answer
   ok: the session is saved
== 4. The full-screen chat under a pty: the trust card, accepted
pty walk (accept): the screen did not show "and before most"; transcript in /home/runner/work/_temp/journey-core/core-walk.4tY9sd/chat-tui-accept.txt
walk: FAILED: full-screen chat, trust accepted
##[error]Process completed with exit code 1.
```

</details>

### Security scanning (`.github/workflows/security.yml`)

- Latest run on `main`: https://github.com/future-agi/omega/actions/runs/53277899469 — dark (conclusion: `failure`), 2027-01-02 09:22 UTC
- Dark since: 2027-01-01 08:16 UTC (first run of the current streak)
- Job / step: `CodeQL (public repository only)` → `Upload the analysis`
- Likely cause: Unknown error: {"msg":"Gzipped SARIF file is too large"}

<details><summary>End of the job log</summary>

```
Column kind mismatch between SARIF files. Using first seen value.
13 parts, 134 queries, 762 results
Job run UUID is 40e3e934-f921-40cd-a2a0-0a7b8ee81405.
Post-processing sarif files: ["/home/runner/work/_temp/codeql-merged/results.sarif"]
Adding fingerprints to SARIF file. See https://docs.github.com/en/code-security/reference/code-scanning/sarif-support-for-code-scanning#data-for-preventing-duplicated-alerts for more information.
Uploading results
##[warning]Unknown error: {"msg":"Gzipped SARIF file is too large"}
##[error]Unknown error: {"msg":"Gzipped SARIF file is too large"}
```

</details>

### Publish (release plan on main, or owner tag dispatch) (`.github/workflows/publish.yml`)

- Latest run on `main`: https://github.com/future-agi/omega/actions/runs/53277899422 — dark (conclusion: `failure`), 2027-01-02 09:22 UTC
- Dark since: 2027-01-02 09:22 UTC (first run of the current streak)
- Job / step: `guard (resolve release version on main push or verify owner tag dispatch)` → `Validate release trigger and resolve version`
- Likely cause: publish guard: refused: the tag v1.17.6 already exists on 18dc52c4be5f1daab8181927849f65208ecc06bd: the planned version is taken; record that release in release/version-policy.json and ship its changesets before the nex…

<details><summary>End of the job log</summary>

```
Extracting ...
[command]/usr/bin/tar xz --strip 1 --warning=no-unknown-keyword --overwrite -C /home/runner/work/_temp/f06d0029-fc2f-42b6-8878-500451ffba22 -f /home/runner/work/_temp/b7bc1897-cbe8-4f42-b0fb-e750da6a9daa
Adding to the cache ...
node: v22.23.3
npm: 10.9.9
yarn: 1.22.22
publish guard: refused: the tag v1.17.6 already exists on 18dc52c4be5f1daab8181927849f65208ecc06bd: the planned version is taken; record that release in release/version-policy.json and ship its changesets before the nex…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining omega!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
