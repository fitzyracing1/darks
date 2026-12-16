<!-- dark-draft: nextlevelbuilder/ui-ux-pro-max-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: nextlevelbuilder/ui-ux-pro-max-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/issues/new
- **Stars:** 164145 · **Generated:** 2026-12-16T00:52:06.672Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("Release", "Refresh upstream catalogs", "Smoke test data", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/actions/runs/49622943104 — dark (conclusion: `failure`), 2026-12-15 19:05 UTC
- Dark since: 2026-10-03 16:05 UTC (first run of the current streak)
- Job / step: `Semantic release` → `Run aggregate offline data gate`
- Likely cause: Invalid threshold manifest:

<details><summary>End of the job log</summary>

```
        "typo": 5
      }
    }
  }
}
Invalid threshold manifest:
- runtimeFingerprint does not match canonical runtime/data
##[error]Process completed with exit code 1.
```

</details>

### Refresh upstream catalogs (`.github/workflows/refresh-catalogs.yml`)

- Latest run on `main`: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/actions/runs/49205863506 — dark (conclusion: `failure`), 2026-12-14 03:30 UTC
- Dark since: 2026-10-05 03:42 UTC (first run of the current streak)
- Job / step: `Build review-only catalog candidates` → `Report refresh validation failure`
- Likely cause: A catalog candidate failed validation; inspect the uploaded review artifact.

<details><summary>End of the job log</summary>

```
Finished uploading artifact content to blob storage!
SHA256 digest of uploaded artifact zip is 2539216a3bd84eadd5701815d00e792a8e660c34106bc211dcff452944488746
Finalizing artifact upload
Artifact catalog-refresh-review-49205863506.zip successfully finalized. Artifact ID 16713853548
Artifact catalog-refresh-review-49205863506 has been successfully uploaded! Final size is 144149 bytes. Artifact ID is 16713853548
Artifact download URL: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/actions/runs/49205863506/artifacts/16713853548
A catalog candidate failed validation; inspect the uploaded review artifact.
##[error]Process completed with exit code 1.
```

</details>

### Smoke test data (`.github/workflows/smoke-stacks.yml`)

- Latest run on `main`: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/actions/runs/49622942859 — dark (conclusion: `failure`), 2026-12-15 19:05 UTC
- Dark since: 2026-12-15 19:05 UTC (first run of the current streak)
- Job / step: `smoke` → `Run aggregate offline data gate`
- Likely cause: Invalid threshold manifest:

<details><summary>End of the job log</summary>

```
        "typo": 5
      }
    }
  }
}
Invalid threshold manifest:
- runtimeFingerprint does not match canonical runtime/data
##[error]Process completed with exit code 1.
```

</details>

### Tests (`.github/workflows/tests.yml`)

- Latest run on `main`: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/actions/runs/49622942582 — dark (conclusion: `failure`), 2026-12-15 19:05 UTC
- Dark since: 2026-12-15 19:05 UTC (first run of the current streak)
- Job / step: `pytest` → `Run aggregate offline data gate`
- Likely cause: }

<details><summary>End of the job log</summary>

```
        "retrieval": 38,
        "routing": 3,
        "typo": 5
      }
    }
  }
}
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ui-ux-pro-max-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
