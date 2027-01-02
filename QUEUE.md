# Queued for Joshua's approval

Upstream actions (issues, PRs, comments on other people's repos) are **never sent** by the crawler. They wait here until Joshua approves and sends them himself.

| dark | light now | proposed action | note | added |
|---|---|---|---|---|
| nukeop/nuclear#.github/workflows/ci.yml | ? | PR: chore: sync pnpm-lock.yaml with eslint-plugin-storybook 10.6.1 | CI dark: lockfile out of sync (ERR_PNPM_OUTDATED_LOCKFILE). Patch: patches/nukeop-nuclear-0001-sync-pnpm-lock.patch. Not sent; waits for Joshua. | 2026-10-13 |

Edit `queued.json` to add entries: `[{"key": "owner/repo#.github/workflows/ci.yml", "action": "PR: fix flaky test", "note": "...", "addedAt": "2026-10-13"}]`.

<!-- drafts:start -->
## Drafted upstream issues — awaiting Joshua's OK

Drafted after each crawl by `scripts/draft-upstream.mjs`, one per repo with dark workflows. **Nothing here is sent.** To approve one, change its `[ ]` to `[x]`; it is filed only when Joshua runs the manual **file-approved** workflow (typing the confirm word). Unchecked lines are never filed.

- [ ] public-apis/public-apis — CI: 2 workflows dark on master ("Tests of push & pull", "Validate links") — drafts/public-apis__public-apis.md
- [ ] openclaw/openclaw — CI: 2 workflows dark on main ("CI", "ClawSweeper Dispatch") — drafts/openclaw__openclaw.md — note: infra-class dark (runner/timeout/cancel) — lower value
- [ ] NousResearch/hermes-agent — CI: "Language pack catalog update" workflow not completing (runs skipped) on main since 2027-01-02 — drafts/NousResearch__hermes-agent.md — note: latest run was skipped, not failed — probably not worth filing
- [ ] react/react — CI: 2 workflows dark on main ("(DevTools) Regression Tests", "(Runtime) Release From CI") — drafts/react__react.md
- [ ] anomalyco/opencode — CI: 2 workflows dark on dev ("release", "bot-catalog-refresh") — drafts/anomalyco__opencode.md
- [ ] stablyai/orca — CI: "Sweep idle branch caches" workflow failing on main since 2027-01-02 — drafts/stablyai__orca.md
- [ ] n8n-io/n8n — CI: 3 workflows dark on master ("Security: Sync from Public", "Security: Sync Bundle Branches", "Test: Benchmark Nightly") — drafts/n8n-io__n8n.md
- [ ] tensorflow/tensorflow — CI: "Creates a GitHub Issue when a PR Rolled back via Commit to Master" workflow not completing (runs skipped) on master since 2026-10-13 — drafts/tensorflow__tensorflow.md — note: latest run was skipped, not failed — probably not worth filing
- [ ] f/prompts.chat — CI: "Update Contributors" workflow failing on main since 2026-12-01 — drafts/f__prompts.chat.md
- [ ] nextlevelbuilder/ui-ux-pro-max-skill — CI: 2 workflows dark on main ("Release", "Refresh upstream catalogs") — drafts/nextlevelbuilder__ui-ux-pro-max-skill.md
- [ ] twbs/bootstrap — CI: "Linkinator" workflow failing on main since 2027-01-01 — drafts/twbs__bootstrap.md
- [ ] huggingface/transformers — CI: 9 workflows dark on main ("Self-hosted runner (nightly-past-ci-caller)", "Build docker images (scheduled)", "Self-hosted runner (Intel Gaudi3 scheduled CI caller)", +6 more) — drafts/huggingface__transformers.md
- [ ] open-webui/open-webui — CI: "Release to PyPI" workflow failing on main since 2026-12-19 — drafts/open-webui__open-webui.md
- [ ] langflow-ai/langflow — CI: "GP Download Translations" workflow failing on main since 2026-12-29 — drafts/langflow-ai__langflow.md
- [ ] langchain-ai/langchain — CI: "⏰ Integration Tests" workflow failing on master since 2026-10-09 — drafts/langchain-ai__langchain.md
- [ ] D4Vinci/Scrapling — CI: "Tests" workflow failing on main since 2026-12-17 — drafts/D4Vinci__Scrapling.md
- [ ] google-gemini/gemini-cli — CI: "📋 Gemini Scheduled Issue Triage" workflow failing on main since 2026-11-11 — drafts/google-gemini__gemini-cli.md
- [ ] mvanhorn/last30days-skill — CI: 2 workflows dark on main ("Reddit canary", "Validate") — drafts/mvanhorn__last30days-skill.md
- [ ] storytold/photocraft — CI: 2 workflows dark on main ("Perf (nightly)", "FreeBSD") — drafts/storytold__photocraft.md
- [ ] headroomlabs-ai/headroom — CI: "PR Governance" workflow getting cancelled on main since 2026-12-30 — drafts/headroomlabs-ai__headroom.md — note: infra-class dark (runner/timeout/cancel) — lower value
- [ ] webpack/webpack — CI: "Github Actions" workflow getting cancelled on main since 2027-01-02 — drafts/webpack__webpack.md — note: infra-class dark (runner/timeout/cancel) — lower value
- [ ] zylon-ai/private-gpt — CI: "update-claude-specs" workflow failing on main since 2026-09-14 — drafts/zylon-ai__private-gpt.md
- [ ] DeusData/codebase-memory-mcp — CI: "Release" workflow failing on main since 2026-12-24 — drafts/DeusData__codebase-memory-mcp.md
- [ ] iamkun/dayjs — CI: "Lint & Unit Test" workflow failing on dev since 2026-12-09 — drafts/iamkun__dayjs.md
- [ ] mksglu/context-mode — CI: "ci" workflow failing on main since 2027-01-02 — drafts/mksglu__context-mode.md
- [ ] wrong-nebula/sculta — CI: "Release Static Linux Binaries & Sandbox Kit" workflow failing on main since 2026-12-23 — drafts/wrong-nebula__sculta.md
- [ ] anomalyco/blood — CI: 2 workflows dark on dev ("nightly", "ci") — drafts/anomalyco__blood.md
- [ ] babysor/UniThroat — CI: "Sync main to babysor/MockingBird" workflow not completing (runs skipped) on main since 2026-12-24 — drafts/babysor__UniThroat.md — note: latest run was skipped, not failed — probably not worth filing
- [ ] babysor/UniThroat — CI: "Sync main to babysor/MockingBird" workflow not completing (runs skipped) on main since 2026-12-24 — drafts/babysor__UniThroat.md — note: latest run was skipped, not failed — probably not worth filing
- [ ] github/github-mcp-server — CI: "Docker" workflow failing on main since 2026-12-25 — drafts/github__github-mcp-server.md
- [ ] Koimsurai/Arke — CI: "ci" workflow failing on main since 2026-12-28 — drafts/Koimsurai__Arke.md
- [ ] ReactiveX/rxjs — CI: 2 workflows dark on master ("Extended property fuzzing", "OSV vulnerability policy") — drafts/ReactiveX__rxjs.md
- [ ] yikart/AiToEarn — CI: "Build Web Image" workflow failing on main since 2026-12-30 — drafts/yikart__AiToEarn.md
- [ ] xerj-org/xerj — CI: 6 workflows dark on main ("Release", "CI", "Fresh-agent field report", +3 more) — drafts/xerj-org__xerj.md
- [ ] pascalorg/editor — CI: "CI" workflow failing on main since 2027-01-01 — drafts/pascalorg__editor.md
- [ ] ItsNotRexed/Leonida — CI: 2 workflows dark on main ("CI", "No Game Data") — drafts/ItsNotRexed__Leonida.md
- [ ] activepieces/activepieces — CI: "DAST (ZAP) — Staging" workflow failing on main since 2026-12-01 — drafts/activepieces__activepieces.md
- [ ] czlonkowski/n8n-mcp — CI: "Test Suite" workflow getting cancelled on main since 2026-12-23 — drafts/czlonkowski__n8n-mcp.md — note: infra-class dark (runner/timeout/cancel) — lower value
- [ ] rocketride-org/rocketride-server — CI: "OS Matrix — compile + test" workflow failing on develop since 2027-01-01 — drafts/rocketride-org__rocketride-server.md
- [ ] l0ng-ai/openidea — CI: "CI" workflow getting cancelled on main since 2026-12-01 — drafts/l0ng-ai__openidea.md — note: infra-class dark (runner/timeout/cancel) — lower value
- [ ] triggerdotdev/trigger.dev — CI: "🛡️ E2E Tests: Webapp Auth (full)" workflow failing on main since 2026-11-28 — drafts/triggerdotdev__trigger.dev.md
- [ ] open-metadata/OpenMetadata — CI: 2 workflows dark on main ("UI Bundle Budget Nightly", "monitor-slack-link") — drafts/open-metadata__OpenMetadata.md
- [ ] uuidjs/uuid — CI: "Browser" workflow failing on main since 2026-12-08 — drafts/uuidjs__uuid.md
- [ ] tonhowtf/omniget — CI: "Security" workflow failing on main since 2026-12-28 — drafts/tonhowtf__omniget.md
- [ ] DeadInternetStudios/100x-engineer-skill — CI: "audit-status" workflow failing on main since 2026-12-30 — drafts/DeadInternetStudios__100x-engineer-skill.md
- [ ] nvdriver/nvdriver — CI: "Build gate" workflow getting cancelled on master since 2027-01-02 — drafts/nvdriver__nvdriver.md — note: infra-class dark (runner/timeout/cancel) — lower value
- [ ] HKUDS/Game-Anything — CI: "Test" workflow failing on main since 2027-01-01 — drafts/HKUDS__Game-Anything.md
- [ ] 51bodila/all-uncensored-ai — CI: "End-to-end" workflow failing on main since 2026-12-14 — drafts/51bodila__all-uncensored-ai.md
- [ ] beenuar/AiSOC — CI: "README · onramp gates" workflow failing on main since 2027-01-02 — drafts/beenuar__AiSOC.md
- [ ] rddmwmddr/android-ad-cleaner — CI: 2 workflows dark on main ("triage-audit", "dependency-audit") — drafts/rddmwmddr__android-ad-cleaner.md
- [ ] qybaihe/bla — CI: "REA drift" workflow failing on main since 2026-12-28 — drafts/qybaihe__bla.md
- [ ] future-agi/omega — CI: 4 workflows dark on main ("Omega OSS CI", "Journeys", "Security scanning", +1 more) — drafts/future-agi__omega.md
- [ ] EL4CTEO/fast-anything — CI: "ci" workflow failing on main since 2026-12-30 — drafts/EL4CTEO__fast-anything.md
- [ ] nexu-io/opengame — CI: 4 workflows dark on main ("Motion release controls", "Release default cloud test environment", "DSH integration", +1 more) — drafts/nexu-io__opengame.md

### Not queued — upstream already has an open issue/PR

- firecrawl/firecrawl — drafts/firecrawl__firecrawl.md — open upstream: https://github.com/firecrawl/firecrawl/issues/5739
- langgenius/dify — drafts/langgenius__dify.md — open upstream: https://github.com/langgenius/dify/issues/50004
- pithings/unkernel — drafts/pithings__unkernel.md — open upstream: https://github.com/pithings/unkernel/issues/92

<details><summary>Resolved — lit again (145; drafts in drafts/resolved/, kept as history)</summary>

- ~~morluto/rea — CI: 2 workflows dark on main ("CodeQL production", "Release")~~ — drafts/resolved/morluto__rea.md — resolved 2026-12-30 (lit again)
- ~~freeCodeCamp/freeCodeCamp — CI: "i18n - Build Validation" workflow failing on main since 2026-12-11~~ — drafts/resolved/freeCodeCamp__freeCodeCamp.md — resolved 2026-12-12 (lit again)
- ~~vinta/awesome-python — CI: "Deploy Website" workflow failing on master since 2026-11-24~~ — drafts/resolved/vinta__awesome-python.md — resolved 2026-11-27 (lit again)
- ~~affaan-m/ECC — CI: "CI" workflow failing on main since 2026-12-28~~ — drafts/resolved/affaan-m__ECC.md — resolved 2026-12-29 (lit again)
- ~~TheAlgorithms/Python — CI: "hacktoberfest_prep" workflow failing on master since 2026-10-01~~ — drafts/resolved/TheAlgorithms__Python.md — resolved 2026-10-31 (lit again)
- ~~yt-dlp/yt-dlp — CI: "Release (nightly)" workflow not completing (runs skipped) on master since 2026-12-14~~ — drafts/resolved/yt-dlp__yt-dlp.md — resolved 2026-12-16 (lit again)
- ~~avelino/awesome-go — CI: "Check For Stale Repositories" workflow failing on main since 2026-12-27~~ — drafts/resolved/avelino__awesome-go.md — resolved 2026-12-30 (lit again)
- ~~microsoft/vscode — CI: "CSS Cascade-Order Scan" workflow failing on main since 2026-12-27~~ — drafts/resolved/microsoft__vscode.md — resolved 2026-12-28 (lit again)
- ~~ohmyzsh/ohmyzsh — CI: "Test and Deploy installer" workflow failing on master since 2026-12-02~~ — drafts/resolved/ohmyzsh__ohmyzsh.md — resolved 2026-12-16 (lit again)
- ~~Significant-Gravitas/AutoGPT — CI: 2 workflows dark on master ("Repo - Pull Request size and scope labels", "Community - Tell contributors about the Discord Contributor role")~~ — drafts/resolved/Significant-Gravitas__AutoGPT.md — resolved 2026-12-25 (lit again)
- ~~flutter/flutter — CI: "No Response" workflow failing on the default branch since 2026-10-14~~ — drafts/resolved/flutter__flutter.md — resolved 2026-11-12 (lit again)
- ~~clash-verge-rev/clash-verge-rev — CI: "Issue moderation" workflow failing on dev since 2027-01-01~~ — drafts/resolved/clash-verge-rev__clash-verge-rev.md — resolved 2027-01-01 (lit again)
- ~~farion1231/cc-switch — CI: "CI" workflow failing on main since 2026-12-14~~ — drafts/resolved/farion1231__cc-switch.md — resolved 2026-12-15 (lit again)
- ~~anthropics/claude-code — (all dark workflows already tracked upstream)~~ — drafts/resolved/anthropics__claude-code.md — resolved 2026-11-08 (lit again)
- ~~Comfy-Org/ComfyUI — CI: "Generate Pydantic Stubs from api.comfy.org" workflow failing on master since 2026-12-28~~ — drafts/resolved/Comfy-Org__ComfyUI.md — resolved 2027-01-02 (lit again)
- ~~Graphify-Labs/graphify — CI: "CI" workflow failing on v8 since 2026-11-23~~ — drafts/resolved/Graphify-Labs__graphify.md — resolved 2026-11-25 (lit again)
- ~~github/spec-kit — CI: "Deploy Documentation to Pages" workflow failing on main since 2026-11-09~~ — drafts/resolved/github__spec-kit.md — resolved 2026-11-10 (lit again)
- ~~iptv-org/iptv — CI: "update" workflow failing on master since 2026-11-30~~ — drafts/resolved/iptv-org__iptv.md — resolved 2026-12-01 (lit again)
- ~~vercel/next.js — CI: 2 workflows dark on canary ("Rspack Next.js production integration tests", "Rspack Next.js development integration tests")~~ — drafts/resolved/vercel__next.js.md — resolved 2026-11-30 (lit again)
- ~~microsoft/PowerToys — CI: "Publish Dev Docs Website" workflow failing on main since 2026-10-06~~ — drafts/resolved/microsoft__PowerToys.md — resolved 2026-12-15 (lit again)
- ~~microsoft/TypeScript — CI: "CI" workflow failing on main since 2026-12-08~~ — drafts/resolved/microsoft__TypeScript.md — resolved 2026-12-09 (lit again)
- ~~tailwindlabs/tailwindcss — CI: "Integration Tests" workflow failing on main since 2026-12-09~~ — drafts/resolved/tailwindlabs__tailwindcss.md — resolved 2027-01-02 (lit again)
- ~~koala73/worldmonitor — CI: "Railway Native Deploy Health" workflow failing on main since 2026-12-30~~ — drafts/resolved/koala73__worldmonitor.md — resolved 2026-12-31 (lit again)
- ~~sveltejs/svelte — CI: "CI" workflow failing on main since 2026-11-20~~ — drafts/resolved/sveltejs__svelte.md — resolved 2026-11-21 (lit again)
- ~~ruvnet/ruflo — CI: "CI/CD Pipeline" workflow failing on main since 2027-01-01~~ — drafts/resolved/ruvnet__ruflo.md — resolved 2027-01-01 (lit again)
- ~~vitejs/vite — CI: "CI" workflow failing on main since 2026-12-24~~ — drafts/resolved/vitejs__vite.md — resolved 2026-12-24 (lit again)
- ~~Ebony-Vinyl/dsh-our-free-model — CI: "test" workflow failing on main since 2026-11-14~~ — drafts/resolved/Ebony-Vinyl__dsh-our-free-model.md — resolved 2026-11-18 (lit again)
- ~~ccch1mneyyy/dsh-Go — CI: 2 workflows dark on main ("iOS compile", "CI")~~ — drafts/resolved/ccch1mneyyy__dsh-Go.md — resolved 2026-12-23 (lit again)
- ~~upstash/context7 — CI: "Test" workflow failing on master since 2026-12-21~~ — drafts/resolved/upstash__context7.md — resolved 2026-12-22 (lit again)
- ~~ChromeDevTools/chrome-devtools-mcp — CI: "Compile and run tests" workflow failing on main since 2026-12-28~~ — drafts/resolved/ChromeDevTools__chrome-devtools-mcp.md — resolved 2026-12-29 (lit again)
- ~~socketio/socket.io — CI: "CI (socket.io-client))" workflow failing on main since 2026-12-01~~ — drafts/resolved/socketio__socket.io.md — resolved 2026-12-03 (lit again)
- ~~storytold/craft-anything — CI: "FreeBSD" workflow failing on main since 2026-12-25~~ — drafts/resolved/storytold__craft-anything.md — resolved 2026-12-29 (lit again)
- ~~vuejs/core — CI: "ci" workflow failing on main since 2026-11-20~~ — drafts/resolved/vuejs__core.md — resolved 2026-11-20 (lit again)
- ~~prettier/prettier — CI: "Dev Package Test" workflow failing on main since 2026-12-13~~ — drafts/resolved/prettier__prettier.md — resolved 2026-12-18 (lit again)
- ~~Niko1221/Strata — CI: 2 workflows dark on main ("Checks", "Minimal serving runtime")~~ — drafts/resolved/Niko1221__Strata.md — resolved 2026-11-23 (lit again)
- ~~reactive-resume/reactive-resume — CI: "Mobile release" workflow failing on main since 2026-12-23~~ — drafts/resolved/reactive-resume__reactive-resume.md — resolved 2026-12-27 (lit again)
- ~~walidboulanouar/freefall — CI: "CI" workflow failing on main since 2026-12-29~~ — drafts/resolved/walidboulanouar__freefall.md — resolved 2026-12-29 (lit again)
- ~~jestjs/jest — CI: "Node CI" workflow getting cancelled on main since 2027-01-01~~ — drafts/resolved/jestjs__jest.md — resolved 2027-01-01 (lit again)
- ~~colinhacks/zod — CI: "Refresh the ISO 4217 currency list" workflow failing on main since 2026-11-02~~ — drafts/resolved/colinhacks__zod.md — resolved 2026-11-09 (lit again)
- ~~microsoft/playwright-mcp — CI: "CI" workflow failing on main since 2026-11-30~~ — drafts/resolved/microsoft__playwright-mcp.md — resolved 2026-12-02 (lit again)
- ~~yetone/magpie — CI: "Test" workflow failing on main since 2026-11-18~~ — drafts/resolved/yetone__magpie.md — resolved 2026-11-22 (lit again)
- ~~bytedance/UI-TARS-desktop — CI: "Scorecard supply-chain security" workflow failing on main since 2026-09-14~~ — drafts/resolved/bytedance__UI-TARS-desktop.md — resolved 2026-11-09 (lit again)
- ~~DayuanJiang/next-ai-draw-io — CI: "Publish DSH plugin" workflow failing on main since 2026-10-31~~ — drafts/resolved/DayuanJiang__next-ai-draw-io.md — resolved 2026-11-28 (lit again)
- ~~t8y2/dbx — CI: "Daily Beta Release" workflow failing on main since 2027-01-01~~ — drafts/resolved/t8y2__dbx.md — resolved 2027-01-02 (lit again)
- ~~NandhaKishorM/laya — CI: "Security" workflow failing on main since 2026-11-05~~ — drafts/resolved/NandhaKishorM__laya.md — resolved 2026-11-06 (lit again)
- ~~feder-cr/Jobs_Applier_AI_Agent — CI: "release" workflow failing on main since 2026-12-28~~ — drafts/resolved/feder-cr__Jobs_Applier_AI_Agent.md — resolved 2026-12-28 (lit again)
- ~~oraios/serena — CI: 2 workflows dark on main ("Scorecard supply-chain security", "Build and Push Docker Images")~~ — drafts/resolved/oraios__serena.md — resolved 2026-12-23 (lit again)
- ~~KnifeLemon/Filee — CI: "CI" workflow getting cancelled on main since 2026-11-27~~ — drafts/resolved/KnifeLemon__Filee.md — resolved 2026-11-28 (lit again)
- ~~sequelize/sequelize — CI: "auto-update PRs & label conflicts" workflow failing on main since 2026-10-31~~ — drafts/resolved/sequelize__sequelize.md — resolved 2026-12-25 (lit again)
- ~~PrefectHQ/fastmcp — CI: "Conformance pin check" workflow failing on main since 2026-12-28~~ — drafts/resolved/PrefectHQ__fastmcp.md — resolved 2026-12-29 (lit again)
- ~~anefzaoui/misterdownloadmanager — CI: 2 workflows dark on main ("CI", "CodeQL")~~ — drafts/resolved/anefzaoui__misterdownloadmanager.md — resolved 2026-12-30 (lit again)
- ~~eslint/eslint — CI: "Test Ecosystem Plugins" workflow failing on main since 2027-01-01~~ — drafts/resolved/eslint__eslint.md — resolved 2027-01-02 (lit again)
- ~~Automattic/mongoose — CI: 2 workflows dark on master ("Encryption Tests", "Test")~~ — drafts/resolved/Automattic__mongoose.md — resolved 2026-10-21 (lit again)
- ~~rollup/rollup — CI: "CI" workflow failing on master since 2026-12-23~~ — drafts/resolved/rollup__rollup.md — resolved 2026-12-28 (lit again)
- ~~gelenmedya/rustyfiles — CI: "Fuzz" workflow failing on main since 2026-12-29~~ — drafts/resolved/gelenmedya__rustyfiles.md — resolved 2026-12-29 (lit again)
- ~~zhouxiaoka/autoclip — CI: "Ingest app feedback" workflow failing on main since 2026-12-27~~ — drafts/resolved/zhouxiaoka__autoclip.md — resolved 2026-12-27 (lit again)
- ~~tiann/iDroid — CI: 2 workflows dark on main ("GPU patches", "APK")~~ — drafts/resolved/tiann__iDroid.md — resolved 2026-12-31 (lit again)
- ~~1Panel-dev/MaxKB — CI: "sync2gitee" workflow failing on v2 since 2026-09-14~~ — drafts/resolved/1Panel-dev__MaxKB.md — resolved 2026-12-07 (lit again)
- ~~mochajs/mocha — CI: 2 workflows dark on main ("Reusable npm script runner", "Tests")~~ — drafts/resolved/mochajs__mocha.md — resolved 2026-11-04 (lit again)
- ~~HuhDept/WinRust — CI: "build" workflow getting cancelled on main since 2027-01-02~~ — drafts/resolved/HuhDept__WinRust.md — resolved 2027-01-02 (lit again)
- ~~storytold/pdfcraft — CI: "FreeBSD" workflow failing on main since 2026-11-29~~ — drafts/resolved/storytold__pdfcraft.md — resolved 2026-12-04 (lit again)
- ~~Droid-Deck/DroidDeck — CI: "Build APK" workflow failing on main since 2026-11-22~~ — drafts/resolved/Droid-Deck__DroidDeck.md — resolved 2026-11-22 (lit again)
- ~~ersinkoc/phonebox — CI: "build" workflow failing on main since 2026-12-30~~ — drafts/resolved/ersinkoc__phonebox.md — resolved 2026-12-31 (lit again)
- ~~LewisOrton/tailremote — CI: "CI Checks" workflow failing on main since 2026-12-26~~ — drafts/resolved/LewisOrton__tailremote.md — resolved 2026-12-31 (lit again)
- ~~tangency-labs/solidcraft — CI: 2 workflows dark on main ("CI", "Fillet rig")~~ — drafts/resolved/tangency-labs__solidcraft.md — resolved 2026-12-07 (lit again)
- ~~apify/apify-mcp-server — CI: "CI (master)" workflow failing on master since 2026-12-09~~ — drafts/resolved/apify__apify-mcp-server.md — resolved 2026-12-10 (lit again)
- ~~kajisho5/ffmpeg-skill — CI: "tests" workflow failing on main since 2027-01-01~~ — drafts/resolved/kajisho5__ffmpeg-skill.md — resolved 2027-01-02 (lit again)
- ~~storytold/filmcraft — CI: "Release" workflow failing on main since 2026-11-28~~ — drafts/resolved/storytold__filmcraft.md — resolved 2026-11-29 (lit again)
- ~~erkamyaman/rust-anything — CI: "CI" workflow getting cancelled on main since 2027-01-01~~ — drafts/resolved/erkamyaman__rust-anything.md — resolved 2027-01-02 (lit again)
- ~~storytold/wordcraft — CI: "CI" workflow failing on main since 2026-12-05~~ — drafts/resolved/storytold__wordcraft.md — resolved 2026-12-06 (lit again)
- ~~libracoder/kiri — CI: "UI tests" workflow getting cancelled on main since 2026-12-24~~ — drafts/resolved/libracoder__kiri.md — resolved 2026-12-24 (lit again)
- ~~nukeop/nuclear — CI: "CI" workflow failing on master since 2026-11-03~~ — drafts/resolved/nukeop__nuclear.md — resolved 2026-11-04 (lit again)
- ~~robbietilton/Compositor — CI: "Verify" workflow failing on main since 2026-10-24~~ — drafts/resolved/robbietilton__Compositor.md — resolved 2026-10-26 (lit again)
- ~~microsoft/mcp-for-beginners — CI: "Sample validation" workflow failing on main since 2026-12-10~~ — drafts/resolved/microsoft__mcp-for-beginners.md — resolved 2026-12-13 (lit again)
- ~~googleapis/mcp-toolbox — CI: "Schedule Reporter" workflow failing on main since 2027-01-01~~ — drafts/resolved/googleapis__mcp-toolbox.md — resolved 2027-01-02 (lit again)
- ~~seedds/nxnative — CI: 2 workflows dark on main ("tests", "lint-c")~~ — drafts/resolved/seedds__nxnative.md — resolved 2026-12-07 (lit again)
- ~~xpzouying/xiaohongshu-mcp — CI: "Test" workflow failing on main since 2026-11-22~~ — drafts/resolved/xpzouying__xiaohongshu-mcp.md — resolved 2026-11-25 (lit again)
- ~~rokartur/rscode — CI: 2 workflows dark on main ("Publish Extensions", "CI")~~ — drafts/resolved/rokartur__rscode.md — resolved 2027-01-01 (lit again)
- ~~MODSetter/SurfSense — CI: "Apple Notarization Credentials" workflow failing on main since 2026-11-16~~ — drafts/resolved/MODSetter__SurfSense.md — resolved 2026-11-30 (lit again)
- ~~storytold/lightcraft — CI: "FreeBSD" workflow failing on main since 2026-12-01~~ — drafts/resolved/storytold__lightcraft.md — resolved 2026-12-05 (lit again)
- ~~larpcity/larp — CI: "CI" workflow getting cancelled on main since 2026-12-13~~ — drafts/resolved/larpcity__larp.md — resolved 2026-12-13 (lit again)
- ~~liketrek/TREK — CI: "Security Scan" workflow failing on main since 2026-11-25~~ — drafts/resolved/liketrek__TREK.md — resolved 2026-11-28 (lit again)
- ~~spree/spree — CI: "Backend (MySQL)" workflow failing on main since 2026-12-26~~ — drafts/resolved/spree__spree.md — resolved 2026-12-28 (lit again)
- ~~anomalyco/rune — CI: "Linux and Windows tests" workflow failing on dev since 2026-12-17~~ — drafts/resolved/anomalyco__rune.md — resolved 2027-01-02 (lit again)
- ~~casdoor/casdoor — CI: "Build" workflow failing on master since 2026-12-02~~ — drafts/resolved/casdoor__casdoor.md — resolved 2026-12-02 (lit again)
- ~~gary23w/f-ck_data_brokers — CI: "Find new data brokers" workflow failing on main since 2026-12-30~~ — drafts/resolved/gary23w__f-ck_data_brokers.md — resolved 2026-12-31 (lit again)
- ~~microsoft/FreeHand — CI: "CI" workflow failing on main since 2026-12-24~~ — drafts/resolved/microsoft__FreeHand.md — resolved 2026-12-25 (lit again)
- ~~modelcontextprotocol/typescript-sdk — CI: "Release" workflow failing on main since 2026-10-22~~ — drafts/resolved/modelcontextprotocol__typescript-sdk.md — resolved 2026-10-23 (lit again)
- ~~ccfos/nightingale — CI: "test" workflow failing on main since 2026-11-13~~ — drafts/resolved/ccfos__nightingale.md — resolved 2026-11-14 (lit again)
- ~~OpenByteInc/QuantDinger — CI: "Backend CI" workflow failing on main since 2026-10-26~~ — drafts/resolved/OpenByteInc__QuantDinger.md — resolved 2026-10-27 (lit again)
- ~~amosblomqvist/learnharness — CI: "CI" workflow failing on main since 2026-11-26~~ — drafts/resolved/amosblomqvist__learnharness.md — resolved 2026-11-28 (lit again)
- ~~Ray-lea/Argus — CI: 2 workflows dark on main ("Package", "Nightly")~~ — drafts/resolved/Ray-lea__Argus.md — resolved 2026-12-11 (lit again)
- ~~Lee-xeo/Claude-Cage — CI: "Three-platform checks and test packages" workflow failing on main since 2026-12-25~~ — drafts/resolved/Lee-xeo__Claude-Cage.md — resolved 2026-12-25 (lit again)
- ~~shihabal3amri/DiPlay — CI: "Android checks" workflow failing on main since 2026-10-24~~ — drafts/resolved/shihabal3amri__DiPlay.md — resolved 2026-10-27 (lit again)
- ~~storytold/vectorcraft — CI: 2 workflows dark on main ("SonarCloud", "Affinity 3 corpus")~~ — drafts/resolved/storytold__vectorcraft.md — resolved 2026-12-01 (lit again)
- ~~RoutineMiku/apkstart — CI: "Release" workflow failing on main since 2026-11-13~~ — drafts/resolved/RoutineMiku__apkstart.md — resolved 2026-12-13 (lit again)
- ~~kingcharleslzy-ai/dsh-purge — CI: "Publish plugin market" workflow failing on master since 2026-11-23~~ — drafts/resolved/kingcharleslzy-ai__dsh-purge.md — resolved 2026-11-24 (lit again)
- ~~BeehiveInnovations/pal-mcp-server — CI: "Semantic Release" workflow failing on main since 2026-11-23~~ — drafts/resolved/BeehiveInnovations__pal-mcp-server.md — resolved 2026-12-23 (lit again)
- ~~horizon-rust/horizon — CI: "checks" workflow getting cancelled on main since 2026-11-18~~ — drafts/resolved/horizon-rust__horizon.md — resolved 2026-11-24 (lit again)
- ~~CursorTouch/Windows-MCP — CI: "Tests" workflow failing on main since 2026-11-17~~ — drafts/resolved/CursorTouch__Windows-MCP.md — resolved 2026-11-18 (lit again)
- ~~0xJacky/nginx-ui — CI: "E2E ACME" workflow failing on the default branch since 2026-10-15~~ — drafts/resolved/0xJacky__nginx-ui.md — resolved 2026-10-16 (lit again 2026-10-16: https://github.com/0xJacky/nginx-ui/actions/runs/38956900281; backfilled from past crawls)
- ~~modelcontextprotocol/inspector — CI: "SDK Watch" workflow failing on main since 2026-12-17~~ — drafts/resolved/modelcontextprotocol__inspector.md — resolved 2026-12-21 (lit again)
- ~~wrong-nebula/forma — CI: "CI" workflow failing on main since 2026-12-06~~ — drafts/resolved/wrong-nebula__forma.md — resolved 2026-12-07 (lit again)
- ~~jub0t/Concat — CI: "CI" workflow failing on main since 2026-10-21~~ — drafts/resolved/jub0t__Concat.md — resolved 2026-10-24 (lit again)
- ~~mcp-use/mcp-use — CI: "Sync inspector subfolder to mcp-use/inspector" workflow failing on main since 2026-12-02~~ — drafts/resolved/mcp-use__mcp-use.md — resolved 2026-12-15 (lit again)
- ~~jonathanmuller/NoModem — CI: "release cell_scan" workflow failing on main since 2026-12-17~~ — drafts/resolved/jonathanmuller__NoModem.md — resolved 2026-12-24 (lit again)
- ~~zortos293/Lichii — CI: 2 workflows dark on nx2 ("release-binaries", "build-check")~~ — drafts/resolved/zortos293__Lichii.md — resolved 2026-12-09 (lit again)
- ~~wangzan101/Mika — CI: "CI" workflow failing on main since 2026-12-02~~ — drafts/resolved/wangzan101__Mika.md — resolved 2026-12-03 (lit again)
- ~~LNPANDY/NX2Apple — CI: "Sync upstream" workflow failing on main since 2026-12-15~~ — drafts/resolved/LNPANDY__NX2Apple.md — resolved 2026-12-19 (lit again)
- ~~mobile-next/mobile-mcp — CI: "Build" workflow failing on main since 2026-11-07~~ — drafts/resolved/mobile-next__mobile-mcp.md — resolved 2026-11-11 (lit again)
- ~~HeyPuter/everything — CI: "Browser tests" workflow failing on main since 2026-12-04~~ — drafts/resolved/HeyPuter__everything.md — resolved 2026-12-05 (lit again)
- ~~openfilm/openfilm — CI: "release" workflow failing on main since 2026-12-06~~ — drafts/resolved/openfilm__openfilm.md — resolved 2026-12-07 (lit again)
- ~~saadkamal/opensky — CI: "CI" workflow failing on main since 2026-12-30~~ — drafts/resolved/saadkamal__opensky.md — resolved 2027-01-01 (lit again)
- ~~wonderwhy-er/DesktopCommanderMCP — CI: "Codespell" workflow failing on main since 2026-11-03~~ — drafts/resolved/wonderwhy-er__DesktopCommanderMCP.md — resolved 2026-11-05 (lit again)
- ~~Gentleman-Programming/gentle-ai — CI: "Windows Full Suite" workflow failing on main since 2026-12-30~~ — drafts/resolved/Gentleman-Programming__gentle-ai.md — resolved 2026-12-31 (lit again)
- ~~awslabs/mcp — CI: "trivy" workflow failing on main since 2026-12-18~~ — drafts/resolved/awslabs__mcp.md — resolved 2026-12-21 (lit again)
- ~~mdiri-ai/SoduWork — CI: "Source checks" workflow getting cancelled on main since 2026-12-03~~ — drafts/resolved/mdiri-ai__SoduWork.md — resolved 2026-12-04 (lit again)
- ~~Fei-Craft/DS-Bot — CI: "Nightly Release" workflow failing on main since 2026-12-03~~ — drafts/resolved/Fei-Craft__DS-Bot.md — resolved 2026-12-06 (lit again)
- ~~xberg-io/xberg — CI: 7 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations", +4 more)~~ — drafts/resolved/xberg-io__xberg.md — resolved 2026-12-29 (lit again)
- ~~modelcontextprotocol/modelcontextprotocol — CI: "Publish spec release" workflow not completing (runs skipped) on main since 2026-09-28~~ — drafts/resolved/modelcontextprotocol__modelcontextprotocol.md — resolved 2026-11-08 (lit again)
- ~~homarr-labs/dashboard-icons — CI: "Main CI" workflow failing on main since 2026-12-01~~ — drafts/resolved/homarr-labs__dashboard-icons.md — resolved 2026-12-30 (lit again)
- ~~DEEIX-AI/Winc — CI: "CI" workflow failing on dev since 2026-12-30~~ — drafts/resolved/DEEIX-AI__Winc.md — resolved 2026-12-31 (lit again)
- ~~vercel-labs/ui — CI: "Release" workflow failing on main since 2026-12-18~~ — drafts/resolved/vercel-labs__ui.md — resolved 2026-12-26 (lit again)
- ~~Minireel/HGhub — CI: "Build iOS IPA" workflow failing on main since 2026-11-16~~ — drafts/resolved/Minireel__HGhub.md — resolved 2026-11-16 (lit again)
- ~~4lwayz/portwatch-vi — CI: "Lab scoring" workflow failing on main since 2026-12-11~~ — drafts/resolved/4lwayz__portwatch-vi.md — resolved 2026-12-11 (lit again)
- ~~alesha-pro/llm.asm — CI: "CI" workflow getting cancelled on main since 2026-12-17~~ — drafts/resolved/alesha-pro__llm.asm.md — resolved 2026-12-19 (lit again)
- ~~storytold/effectcraft — CI: "Release" workflow getting cancelled on main since 2026-11-16~~ — drafts/resolved/storytold__effectcraft.md — resolved 2026-11-17 (lit again)
- ~~isaacs/node-glob — CI: "CI" workflow failing on main since 2026-12-26~~ — drafts/resolved/isaacs__node-glob.md — resolved 2026-12-27 (lit again)
- ~~ly05010419/MacNativeGames — CI: "Source regressions" workflow failing on main since 2026-12-07~~ — drafts/resolved/ly05010419__MacNativeGames.md — resolved 2026-12-07 (lit again)
- ~~Gentleman-Programming/engram — CI: "Stable release gap audit" workflow failing on main since 2026-11-09~~ — drafts/resolved/Gentleman-Programming__engram.md — resolved 2026-12-13 (lit again)
- ~~yetone/alma — CI: "Tests" workflow getting cancelled on main since 2026-12-30~~ — drafts/resolved/yetone__alma.md — resolved 2026-12-31 (lit again)
- ~~webiny/webiny-js — CI: 2 workflows dark on next ("Rebuild Global Cache ("dev" branch)", "Push")~~ — drafts/resolved/webiny__webiny-js.md — resolved 2026-12-30 (lit again)
- ~~crmne/spotifast — CI: 2 workflows dark on the default branch ("CI", "Docs")~~ — drafts/resolved/crmne__spotifast.md — resolved 2026-10-14 (lit again 2026-10-14: https://github.com/crmne/spotifast/actions/runs/38514072197; backfilled from past crawls)
- ~~storytold/cadcraft — CI: "CI" workflow failing on main since 2026-11-08~~ — drafts/resolved/storytold__cadcraft.md — resolved 2026-11-11 (lit again)
- ~~firecrawl/firecrawl-mcp-server — CI: 2 workflows dark on main ("Publish Package", "Deploy Images to GHCR")~~ — drafts/resolved/firecrawl__firecrawl-mcp-server.md — resolved 2026-10-28 (lit again)
- ~~BrowserMCP/mcp — CI: "CI" workflow failing on main since 2026-10-27~~ — drafts/resolved/BrowserMCP__mcp.md — resolved 2026-10-29 (lit again)
- ~~qingjian-team/qingjian — CI: "ci" workflow failing on main since 2026-10-20~~ — drafts/resolved/qingjian-team__qingjian.md — resolved 2026-10-21 (lit again)
- ~~kucherenko/jscpd — CI: "Nightly audit" workflow failing on the default branch since 2026-10-17~~ — drafts/resolved/kucherenko__jscpd.md — resolved 2026-10-18 (lit again 2026-10-18: https://github.com/kucherenko/jscpd/actions/runs/39103608037; backfilled from past crawls)
- ~~amagine-ai/Amagine3D — CI: "CI" workflow failing on the default branch since 2026-10-14~~ — drafts/resolved/amagine-ai__Amagine3D.md — resolved 2026-10-15 (lit again 2026-10-15: https://github.com/amagine-ai/Amagine3D/actions/runs/38678072831; backfilled from past crawls)
- ~~expressjs/body-parser — CI: "ci" workflow getting cancelled on master since 2026-10-28~~ — drafts/resolved/expressjs__body-parser.md — resolved 2026-11-02 (lit again)
- ~~babel/babel-loader — (all dark workflows already tracked upstream)~~ — drafts/resolved/babel__babel-loader.md — resolved 2026-12-06 (lit again)
- ~~modelcontextprotocol/rust-sdk — CI: "Triage" workflow not completing (runs skipped) on main since 2026-09-15~~ — drafts/resolved/modelcontextprotocol__rust-sdk.md — resolved 2026-10-27 (lit again)
- ~~modelcontextprotocol/php-sdk — CI: "conformance-weekly" workflow failing on main since 2026-10-05~~ — drafts/resolved/modelcontextprotocol__php-sdk.md — resolved 2026-11-16 (lit again)
- ~~prisma/prisma-cli — CI: "Test" workflow failing on main since 2026-12-24~~ — drafts/resolved/prisma__prisma-cli.md — resolved 2026-12-31 (lit again)
- ~~fitzyracing1/darks-relit-demo — CI: "light" workflow failing on the default branch since 2026-10-13~~ — drafts/resolved/fitzyracing1__darks-relit-demo.md — resolved 2026-10-13 (lit again 2026-10-13: https://github.com/fitzyracing1/darks-relit-demo/actions/runs/38477851629; backfilled from past crawls)

</details>
<!-- drafts:end -->
