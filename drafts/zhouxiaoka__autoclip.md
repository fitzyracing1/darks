<!-- dark-draft: zhouxiaoka/autoclip -->
<!-- draft-state: ready -->
# Upstream issue draft: zhouxiaoka/autoclip

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/zhouxiaoka/autoclip/issues/new
- **Stars:** 24831 · **Generated:** 2026-12-22T12:39:26.553Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Certified Setup Nightly Probe" workflow failing on main since 2026-12-21
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Certified Setup Nightly Probe** workflow (`.github/workflows/certified-nightly-probe.yml`) on `main` has been failing since 2026-12-21. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/zhouxiaoka/autoclip/actions/runs/50881426276 — dark (conclusion: `failure`), 2026-12-21 19:32 UTC
- Dark since: 2026-12-21 19:32 UTC (first run of the current streak)
- Job / step: `certified-setup-probe` → `Run certified setup & sponsor live probe`
- Likely cause: | 'dashscope' | certified | 'qwen-plus' | '-' | **failed** | 1.02 | invalid_key / invalid_key / 401 |

<details><summary>End of the job log</summary>

```
| `deepseek` | certified | `deepseek-flash` | `-` | **passed** | 1.66 | - |
| `dashscope` | certified | `qwen-plus` | `-` | **failed** | 1.02 | invalid_key / invalid_key / 401 |
| `seed` | certified | `doubao-seed-2-1-lite-260915` | `-` | **skipped_no_key** | 0.00 | - |
| `apimart` | certified | `qwen3.8-flash` | `-` | **skipped_no_key** | 0.00 | - |
| `api88` | sponsor | `***` | `-` | **passed** | 1.94 | - |
| `infistar` | sponsor | `qwen3.8-flash` | `-` | **passed** | 3.50 | - |
| `cometapi` | sponsor | `deepseek-chat` | `-` | **skipped_no_key** | 0.00 | - |
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining autoclip!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
