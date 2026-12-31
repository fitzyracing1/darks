<!-- dark-draft: gary23w/f-ck_data_brokers -->
<!-- draft-state: ready -->
# Upstream issue draft: gary23w/f-ck_data_brokers

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/gary23w/f-ck_data_brokers/issues/new
- **Stars:** 14712 · **Generated:** 2026-12-31T12:37:59.785Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Find new data brokers" workflow failing on main since 2026-12-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Find new data brokers** workflow (`.github/workflows/update-brokers.yml`) on `main` has been failing since 2026-12-30. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/gary23w/f-ck_data_brokers/actions/runs/52928092318 — dark (conclusion: `failure`), 2026-12-31 08:03 UTC
- Dark since: 2026-12-30 18:34 UTC (first run of the current streak)
- Job / step: `update` → `Tests pass with the new list`
- Likely cause: FAILED (failures=2, skipped=2)

<details><summary>End of the job log</summary>

```
FAILED (failures=2, skipped=2)
Use the servers, ports, username and password shown by Proton Mail Bridge.
These passwords will be saved in your system password manager for this mailbox.
Use the servers, ports, username and password shown by Proton Mail Bridge.
Saved the mail settings. Run setup --mail clear to remove them.
Use the servers, ports, username and password shown by Proton Mail Bridge.
Use the servers, ports, username and password shown by Proton Mail Bridge.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining f-ck_data_brokers!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
