<!-- dark-draft: qybaihe/bla -->
<!-- draft-state: ready -->
# Upstream issue draft: qybaihe/bla

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/qybaihe/bla/issues/new
- **Stars:** 9416 · **Generated:** 2026-12-30T00:49:43.865Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "REA drift" workflow failing on main since 2026-12-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **REA drift** workflow (`.github/workflows/rea-drift.yml`) on `main` has been failing since 2026-12-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/qybaihe/bla/actions/runs/52340273913 — dark (conclusion: `failure`), 2026-12-28 16:46 UTC
- Dark since: 2026-12-28 16:46 UTC (first run of the current streak)
- Job / step: `Constants match the pinned REA revision` → `Verify REA constant alignment`
- Likely cause: DRIFT  4/80 checks failed — update src/identity.ts / rea-budget-matrix.ts / obligation-flooder.ts.

<details><summary>End of the job log</summary>

```
PASS  singleQueryValues                                symbol present
PASS  MAX_EXTERNAL_XREF_BYTES                          symbol present
PASS  ReferenceLimit                                   symbol present
PASS  ReconstructionObligationFamilies                 26 families  (src/application/ReconstructionObligationPolicies.ts)
PASS  AsarIntegrityDisclosure                          REA discloses unverified block integrity + unsupported algorithms (no new numeric cap)
DRIFT  4/80 checks failed — update src/identity.ts / rea-budget-matrix.ts / obligation-flooder.ts.
NOTE  19 of these limits are per-call defaults in this REA revision (…_DEFAULTS objects, schema defaults): a caller of REA can raise them. A match means BLA's payloads trip REA as it runs by default — not that they outl…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining bla!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
