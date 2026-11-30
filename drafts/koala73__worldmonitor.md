<!-- dark-draft: koala73/worldmonitor -->
<!-- draft-state: ready -->
# Upstream issue draft: koala73/worldmonitor

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/koala73/worldmonitor/issues/new
- **Stars:** 91321 · **Generated:** 2026-11-30T00:57:41.669Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Railway Native Deploy Health", "Feed Validation")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Railway Native Deploy Health (`.github/workflows/railway-deploy-drift.yml`)

- Latest run on `main`: https://github.com/koala73/worldmonitor/actions/runs/46330414959 — dark (conclusion: `failure`), 2026-11-30 00:41 UTC
- Dark since: 2026-11-29 06:25 UTC (first run of the current streak)
- Job / step: `Railway native deployment health` → `Check Railway deployment configuration and drift`
- Likely cause: - seed-aaii-sentiment [BUILD_FAILED] the build for 2c289416e failed, so 2c89f5660 is still serving; nothing has built since, so run 'railway redeploy --service seed-aaii-sentiment --from-source' to rebuild at head

<details><summary>End of the job log</summary>

```
yarn: 1.22.22
Railway operational-config audit passed: live Railway configuration matches repository policy.
Read 93 service histories in 1 fleet page(s) (500 records), 0 direct fallback(s).
Deepened 1 service history read(s) the 50-record window could not settle (deep window 400): 1 reclassified, 0 failed, 0 unchanged.
Railway deploy-drift check: head=c621a6af2 source=--head vs-origin-main=exact grace=c621a6af2 services=93 {"CURRENT":34,"CURRENT_FOR_CLOSURE":58,"BUILD_FAILED":1}
Railway deploy-drift check found 1 service(s) with deployment or source-verification problems:
- seed-aaii-sentiment [BUILD_FAILED] the build for 2c289416e failed, so 2c89f5660 is still serving; nothing has built since, so run `railway redeploy --service seed-aaii-sentiment --from-source` to rebuild at head
##[error]Process completed with exit code 1.
```

</details>

### Feed Validation (`.github/workflows/feed-validation.yml`)

- Latest run on `main`: https://github.com/koala73/worldmonitor/actions/runs/46327527693 — dark (conclusion: `failure`), 2026-11-30 00:12 UTC
- Dark since: 2026-11-30 00:12 UTC (first run of the current streak)
- Job / step: `validate` → `Run npm run test:feeds:ci`
- Likely cause: The Reporter Lesotho                | fetch failed         | https://www.thereporter.co.ls/feed/

<details><summary>End of the job log</summary>

```
  Liechtensteiner Vaterland           | https://news.google.com/rss/search?q=site%3Avaterland.li+when%3A7d&hl=en-US&gl=US&ceid=US%3Aen
  Los Tiempos                         | https://news.google.com/rss/search?q=site%3Alostiempos.com+when%3A7d&hl=en-US&gl=US&ceid=US%3Aen
  RTP Notícias                        | https://www.rtp.pt/noticias/rss
  Reuters — Congo - Brazzaville       | https://news.google.com/rss/search?q=site%3Areuters.com+%28%22Congo-Brazzaville%22+OR+Brazzaville%29+when%3A30d&hl=en-US&gl=US&ceid=US%3Aen
  Reuters — St. Kitts & Nevis         | https://news.google.com/rss/search?q=site%3Areuters.com+%28%22St.+Kitts+%26+Nevis%22%29+when%3A30d&hl=en-US&gl=US&ceid=US%3Aen
  CP24                                | https://www.cp24.com/arc/outboundfeeds/sitemap-news/latest/
Summary: 1287 OK, 12 stale, 87 dead, 36 empty, 1 skipped
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining worldmonitor!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
