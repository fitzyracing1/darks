<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 38588 · **Generated:** 2026-12-05T12:38:43.768Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "iOS compile" workflow failing on main since 2026-12-05
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **iOS compile** workflow (`.github/workflows/ios-compile.yml`) on `main` has been failing since 2026-12-05. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/47502965316 — dark (conclusion: `failure`), 2026-12-05 09:11 UTC
- Dark since: 2026-12-05 08:09 UTC (first run of the current streak)
- Job / step: `engine` → `Drive other apps with the phone runner`
- Likely cause: tapping General didn't open it: 屏幕 s7｜com.apple.Preferences

<details><summary>End of the job log</summary>

```
[38] 元素 "Vertical scroll bar, 2 pages" = "0%"
[39] 元素 "Vertical scroll bar, 2 pages" = "0%"
[40] 元素 "Toolbar"
[41] 搜索框 "Search"
[42] 按钮 "Dictate"
[43] 图片 "Search"
[44] 按钮 "Dictate"
##[error]tapping General didn't open it: 屏幕 s7｜com.apple.Preferences
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
