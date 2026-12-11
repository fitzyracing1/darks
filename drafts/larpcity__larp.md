<!-- dark-draft: larpcity/larp -->
<!-- draft-state: ready -->
# Upstream issue draft: larpcity/larp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/larpcity/larp/issues/new
- **Stars:** 16002 · **Generated:** 2026-12-11T18:40:52.476Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Radicle P2P Mirror" workflow failing on main since 2026-12-10
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Radicle P2P Mirror** workflow (`.github/workflows/radicle-mirror.yml`) on `main` has been failing since 2026-12-10. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/larpcity/larp/actions/runs/48837732060 — dark (conclusion: `failure`), 2026-12-11 17:34 UTC
- Dark since: 2026-12-10 00:40 UTC (first run of the current streak)
- Job / step: `mirror` → `Mirror branches and tags to Radicle`
- Likely cause: rad sync reached no seeds after 4 attempts

<details><summary>End of the job log</summary>

```
✓ Connecting to z6Mkjk1…BC5ZtBG@185.60.46.239:8776…
✓ Connecting to z6MkrLM…ocNYPm7@iris.radicle.network:8776…
✓ Connecting to z6Mkmqo…4ebScxo@rosa.radicle.network:8776…
✓ Connecting to z6MktgS…VZfU81Z@radicle.liw.fi:8776…
✓ Connecting to z6MkwVc…xcBvA22@bravo.seed.edwardh.dev:8776…
✓ Synced with 0 seed(s)
✗ Error: All seeds timed out, use `rad sync -v` to see the list of seeds
##[error]rad sync reached no seeds after 4 attempts
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining larp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
