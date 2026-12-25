<!-- dark-draft: gelenmedya/rustyfiles -->
<!-- draft-state: ready -->
# Upstream issue draft: gelenmedya/rustyfiles

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/gelenmedya/rustyfiles/issues/new
- **Stars:** 21159 · **Generated:** 2026-12-25T06:43:14.180Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "Fuzz" workflow getting cancelled on main since 2026-12-25
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Fuzz** workflow (`.github/workflows/fuzz.yml`) on `main` has been getting cancelled since 2026-12-25. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/gelenmedya/rustyfiles/actions/runs/51715153174 — dark (conclusion: `cancelled`), 2026-12-25 03:12 UTC
- Dark since: 2026-12-25 03:12 UTC (first run of the current streak)
- Job / step: `kani` → `Kani`
- Likely cause: The job has exceeded the maximum execution time of 30m0s

<details><summary>End of the job log</summary>

```
Runtime Post-process: 1.2338e-05s
Solving with CaDiCaL 3.0.0
21313 variables, 112668 clauses
SAT checker: instance is SATISFIABLE
Runtime Solver: 0.106309s
Runtime decision procedure: 0.129798s
Running propositional reduction
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rustyfiles!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
