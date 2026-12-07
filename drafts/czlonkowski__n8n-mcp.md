<!-- dark-draft: czlonkowski/n8n-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: czlonkowski/n8n-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/czlonkowski/n8n-mcp/issues/new
- **Stars:** 23354 · **Generated:** 2026-12-07T18:41:48.851Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Secret Scan" workflow failing on main since 2026-12-03
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Secret Scan** workflow (`.github/workflows/secret-scan.yml`) on `main` has been failing since 2026-12-03. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/czlonkowski/n8n-mcp/actions/runs/47134848857 — dark (conclusion: `failure`), 2026-12-03 15:08 UTC
- Dark since: 2026-12-03 15:08 UTC (first run of the current streak)
- Job / step: `secretlint` → `Install dependencies`
- Likely cause: npm error A complete log of this run can be found in: /home/runner/.npm/_logs/2026-12-03T15_08_56_719Z-debug-0.log

<details><summary>End of the job log</summary>

```
npm warn deprecated uuid@10.0.0: uuid@10 and below is no longer supported.  For ESM codebases, update to uuid@latest.  For CommonJS codebases, use uuid@11 (but be aware this version will likely be deprecated in 2028).
npm warn deprecated uuid@10.0.0: uuid@10 and below is no longer supported.  For ESM codebases, update to uuid@latest.  For CommonJS codebases, use uuid@11 (but be aware this version will likely be deprecated in 2028).
npm warn deprecated alasql@4.4.0: Please upgrade to 4.4.3 or later: https://github.com/AlaSQL/alasql/security/advisories/GHSA-67vj-hh8j-j94f
npm warn deprecated @langchain/community@1.1.27: This package has been deprecated. See https://github.com/langchain-ai/langchainjs-community/issues/61 for more info
npm error code EIDLETIMEOUT
npm error Idle timeout reached for host `registry.npmjs.org:443`
npm error A complete log of this run can be found in: /home/runner/.npm/_logs/2026-12-03T15_08_56_719Z-debug-0.log
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining n8n-mcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
