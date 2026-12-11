<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 10048 · **Generated:** 2026-12-11T12:47:31.333Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Deploy Docs to GitHub Pages", "Publish Images")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Deploy Docs to GitHub Pages (`.github/workflows/deploy-docs.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/48720615003 — dark (conclusion: `failure`), 2026-12-11 05:25 UTC
- Dark since: 2026-12-10 01:35 UTC (first run of the current streak)
- Job / step: `Build Docusaurus` → `Build docs`
- Likely cause: ERR_PNPM_RECURSIVE_RUN_FIRST_FAIL  @aisoc/docs@0.0.1 build: 'docusaurus build'

<details><summary>End of the job log</summary>

```
  "reason": "Expected a closing tag for `<region>` (162:229-162:237) before the end of `tableData`",
  "ruleId": "end-tag-mismatch",
  "source": "mdast-util-mdx-jsx"
}
/home/runner/work/AiSOC/AiSOC/apps/docs:
 ERR_PNPM_RECURSIVE_RUN_FIRST_FAIL  @aisoc/docs@0.0.1 build: `docusaurus build`
Exit status 1
##[error]Process completed with exit code 1.
```

</details>

### Publish Images (`.github/workflows/publish-images.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/48720614982 — dark (conclusion: `failure`), 2026-12-11 05:25 UTC
- Dark since: 2026-12-11 05:25 UTC (first run of the current streak)
- Job / step: `connectors (amd64)` → `Run docker/metadata-action@dc802804100637a589fabce1cb79ff13a1411302`
- Likely cause: API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID 0497:133637:10B168:1B274F:6B1B93FB and timestamp 2026-12-11 06:11:07 UTC. For more on scraping GitHub and how it may affect

<details><summary>End of the job log</summary>

```
  "name": "builder-e7102833-e235-49a5-a163-470eec1d03d5",
  "driver": "docker-container",
  "lastActivity": "2026-12-11T06:11:01.000Z"
}
builder-e7102833-e235-49a5-a163-470eec1d03d50: v0.35.2
Logging into ghcr.io...
Login Succeeded!
##[error]API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID 0497:133637:10B168:1B274F:6B1B93FB and timestamp 2026-12-11 06:11:07 UTC. For more on scrapin…
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
