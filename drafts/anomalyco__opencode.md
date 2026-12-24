<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 235681 · **Generated:** 2026-12-24T00:50:04.555Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "bot-nix-hashes" workflow getting cancelled on dev since 2026-12-23
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **bot-nix-hashes** workflow (`.github/workflows/bot-nix-hashes.yml`) on `dev` has been getting cancelled since 2026-12-23. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/51453359234 — dark (conclusion: `cancelled`), 2026-12-23 22:28 UTC
- Dark since: 2026-12-23 17:41 UTC (first run of the current streak)
- Job / step: `hash-desktop` → `Compute desktop FOD hashes`
- Likely cause: The job has exceeded the maximum execution time of 15m0s

<details><summary>End of the job log</summary>

```
copying path '/nix/store/avadqw2dc2rp2jwrqaxzs6axpzbv161s-curl-8.23.0' from 'https://cache.nixos.org'...
copying path '/nix/store/j6qp3gawk6imbz7pb9gf8fpp567bwk4m-krb5-1.22.2' from 'https://cache.nixos.org'...
copying path '/nix/store/4q4a27ysx2hzsf2s087whf57jlwr5ki3-curl-8.23.0-bin' from 'https://cache.nixos.org'...
copying path '/nix/store/28vqrjzavcaqnfi4gqmlxf8z9ahsz7fj-libssh2-1.11.1-dev' from 'https://cache.nixos.org'...
copying path '/nix/store/pxkdrmcv58apapi0s5c9nkfff0bnqmp0-krb5-1.22.2-dev' from 'https://cache.nixos.org'...
copying path '/nix/store/h743c71ybic8af95jsd0kvch8k70ia31-curl-8.23.0-dev' from 'https://cache.nixos.org'...
building '/nix/store/7rja6wbs8r6r7ba8yqdsf77cgbqk12aa-zig-x86_64-linux-0.17.0.tar.xz.drv'...
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
