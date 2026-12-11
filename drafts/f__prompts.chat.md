<!-- dark-draft: f/prompts.chat -->
<!-- draft-state: ready -->
# Upstream issue draft: f/prompts.chat

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/f/prompts.chat/issues/new
- **Stars:** 179833 · **Generated:** 2026-12-11T12:47:31.333Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Update Contributors", "Build and Publish Docker Image")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Update Contributors (`.github/workflows/update-contributors.yml`)

- Latest run on `main`: https://github.com/f/prompts.chat/actions/runs/48704078016 — dark (conclusion: `failure`), 2026-12-11 03:12 UTC
- Dark since: 2026-12-01 03:14 UTC (first run of the current streak)
- Job / step: `update-contributors` → `Run contributor generation script`
- Likely cause: Error: Script failed with exit code 1

<details><summary>End of the job log</summary>

```
  File "/opt/hostedtoolcache/Python/3.15.2/x64/lib/python3.15/re/__init__.py", line 379, in _compile_template
    return _sre.template(pattern, _parser.parse_template(repl, pattern))
                                  ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^
  File "/opt/hostedtoolcache/Python/3.15.2/x64/lib/python3.15/re/_parser.py", line 1060, in parse_template
    raise s.error('bad escape %s' % this, len(this)) from None
re.PatternError: bad escape \x at position 19516 (line 241, column 48)
Error: Script failed with exit code 1
##[error]Process completed with exit code 1.
```

</details>

### Build and Publish Docker Image (`.github/workflows/docker-publish.yml`)

- Latest run on `main`: https://github.com/f/prompts.chat/actions/runs/48765503321 — dark (conclusion: `failure`), 2026-12-11 10:38 UTC
- Dark since: 2026-12-11 10:38 UTC (first run of the current streak)
- Job / step: `build-and-push` → `Build and push Docker image`
- Likely cause: buildx failed with: ERROR: failed to build: failed to solve: process "/bin/sh -c npm run build" did not complete successfully: exit code: 1

<details><summary>End of the job log</summary>

```
  47 | >>> RUN npm run build
  48 |
  49 |     # ---- Stage 4: Runner ----
--------------------
ERROR: failed to build: failed to solve: process "/bin/sh -c npm run build" did not complete successfully: exit code: 1
builder-11301db8-5ecf-4ee4-82e4-013d057ff3b5/builder-11301db8-5ecf-4ee4-82e4-013d057ff3b50/t4g449y9je8nhj8ujfj4voztr
Build summary supported!
##[error]buildx failed with: ERROR: failed to build: failed to solve: process "/bin/sh -c npm run build" did not complete successfully: exit code: 1
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining prompts.chat!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
