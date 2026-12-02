---
inclusion: always
---

# Structure

## Planned layout

This is the initial proposal. Each part is created by its spec, and the spec may adjust names and boundaries; update this file when it does.

```
back-in-the-family/
  crates/
    sim-core/     # deterministic simulation: model, tick steps, event log, narrator, rules, TickInput, checksum
      src/        # params, names, values, events, world, opening, tick, economy, social, death,
                  # births, outsiders, invariants, context_builder, snapshot, replay, observations, story; llm/ unchanged
        narrator/    # mod.rs, chronicle.rs, patterns.rs, options.rs, salience.rs
        underworld/  # mod.rs, carry_over.rs, dreams.rs, ghosts.rs, hauntings.rs,
                     # joss.rs, magistrate.rs, nodes.rs, offerings.rs, player.rs, slots.rs
      tests/      # life_gen/, invariants.rs, history.rs, inputs.rs, opening.rs, properties.rs,
                  # replay.rs, context_builder.rs, snapshot.rs, source_guard.rs,
                  # underworld.rs, underworld_checker.rs, underworld_gen/;
                  # llm_gen/, llm_examples.rs, llm_properties.rs (llm-probe)
    sim-wasm/     # wasm-bindgen bindings: create world, step, submit input, read snapshot
    sim-cli/      # native headless runner: record/replay/snapshot, seed batches, measure
      src/auto_player.rs  # deterministic waiting-Soul input planner
      tests/auto_player.rs  batch_gate.rs
  worker-api/              # planned in slow-think: separate Decision_Worker and local test config
    src/                   # Worker entry and request/response validation
    tests/                 # fake binding and local runtime/router tests
    wrangler.jsonc         # source Worker config; not the assets-only web config
  web/                     # Svelte 5 + Vite TypeScript front end (web-shell spec)
    index.html
    vite.config.ts
    wrangler.jsonc          # the existing Cloudflare Static Assets config; unchanged until hosted rollout approval
    playwright.config.ts
    tsconfig.app.json tsconfig.worker.json tsconfig.node.json
    package.json  pnpm-lock.yaml   # pnpm pinned via packageManager + mise.toml
    src/
      App.svelte  main.ts          # page and entry; main.ts installs the harness only with ?harness=1
      main/       # Main_Thread: sim-client.ts (worker client), ui-state.ts (reducer + formatters),
                  #   bridge.ts, harness.ts, player-copy.ts, calendar.ts, temporary-pace.ts,
                  #   life-journal.ts, journal-templates.ts, operation-state.ts, key-scene.ts, scene-queue.ts
      ui/         # LifeSurface, KeyScene, ScenePicture, LifeJournal, OpeningIdentity, PeopleCard,
                  #   identity/choice/Underworld application files, OperationDocument and optional TownView
      art/        # sprites.ts, life-view-atlas.ts, stage-paint.ts: shared atlas and original large-stage pixel art
      worker/     # Sim_Worker: sim.worker.ts, controller.ts, decision-bridge.ts, tps.ts; read-only StoryBatch delivery
      shared/     # Worker_Protocol: protocol.ts, story.ts, operation-state.ts, decision.ts, seed.ts, speeds.ts
    assets/       # ASSETS.json, selected crop/provenance registry and full CC0 package licenses
    public/assets/ # three selected life-view PNG atlases; copied into dist/assets
    scripts/      # typecheck.ts, check-deploy.ts (size/identity/boundary), preview.ts (Local_Preview)
    tests/
      unit/       # node:test + fast-check property tests (controller, bridge, ui-state, seed, tps, check-deploy)
      smoke/      # @playwright/test against web/dist: fixture.spec.ts, responsive.spec.ts, global-setup.ts
    dist/         # Deploy_Directory: the only static files deployed by the existing assets-only path
  eval/           # LLM probe (llm-probe spec): imported locked cards, prompt templates, runner, results
    cards/        # the locked Card_Set, Manifest (hash pinned in the runner); never edited, locked and blind files never opened
    probe/        # Probe_Runner: Node + TypeScript, own package.json and pnpm-lock.yaml (own frozen install)
      src/        # CLI (cli.ts), manifest, cards, run/ingest/derive/report/ledger/budget, adapters/, browser/
      page/       # Probe_Page for the in-browser runtimes (WebLLM, transformers.js); built and served by `probe page-serve`
      templates/  # frozen prompt templates: decision.v1, synthesis.v1, decision.system_one.v1, aggregation.perm_avg.v1
      tests/      # unit/ : node:test + fast-check (Properties of the probe design)
      scripts/    # typecheck.ts, prompt-diagnosis.ts
      combinations.json  approvals.json  runtime-libraries.json
    results/      # Results written by the runner; committed except budget/ and bundles/ (gitignored)
      dev/ locked/ derived/ external/ preflight/ smoke/   # per-run files; derived/ = perm_avg Derived_Runs; external/ = External_References
      ledger.jsonl  exclusions.jsonl  failures.jsonl  invalid-dev-runs.json
      budget/     # Workers AI Request_Budget counter (gitignored)
  fixtures/
    parity/       # golden native/WASM replay files (three pairwise plus seedU-underworld.replay.json)
                  # and seed1-pairwise.snapshot-500.json, the native Snapshot at tick 500
    configs/      # world config JSON used to record them
    grading/      # golden grading files (dev, System One, perm_avg) generated from the Dev_Cards by sim-cli; checked by Rust and probe tests (regenerate on purpose with scripts/regen-grading-golden.sh)
  scripts/        # gates.sh, wasm-build.sh, web-build.sh, measure-wasm.*, regen-fixtures.sh, regen-grading-golden.sh, check-wasm-bindgen.sh, check-pnpm-version.sh
  docs/
    kiro-log.md   # evidence log of Kiro usage
    tick-granularity.md          # measurement and design comparison behind the 1-day tick
    sim-core-skeleton-audit.md   # requirement-by-requirement audit of spec 1
    web-shell-audit.md           # requirement-by-requirement audit of spec 2
    llm-probe.md                 # the probe Report (generated by `probe report`; section 9 texts are the Author's)
    llm-probe-audit.md           # requirement-by-requirement audit of spec 3
    life-sim-audit.md            # requirement-by-requirement audit of spec 4
    first-playable-audit.md      # requirement-by-requirement audit of spec 6
  .cargo/         # config.toml: wasm32 test runner
  .github/
    workflows/
      deploy.yml  # Deploy_Workflow: run gates on push to main, deploy web/dist to Cloudflare when green
  Cargo.toml      # workspace manifest
  rust-toolchain.toml  # pinned Rust version, components and wasm32 target
  mise.toml       # pinned project tools: wasm-bindgen-cli, Node
  .kiro/
    steering/  specs/
```

## Modules and boundaries

| Module | Lives in | Owns | Must not |
|---|---|---|---|
| life-sim | sim-core | Residents, households, relationships (numeric axes + tags), debts, property and inheritance, births and deaths, long-term mood and stress | Read anything outside the model; know about the player UI |
| underworld | `sim-core/src/underworld/` (`mod.rs`, `carry_over.rs`, `dreams.rs`, `ghosts.rs`, `hauntings.rs`, `joss.rs`, `magistrate.rs`, `nodes.rs`, `offerings.rs`, `player.rs`, `slots.rs`) | Waiting Souls, joss ledger, dreams, hauntings, Bribes, slots, rebirth and frozen decision nodes | Give ghosts direct control of living residents |
| Auto_Player and batch | `sim-cli/src/auto_player.rs`, `sim-cli/src/batch.rs`; `sim-cli/tests/auto_player.rs`, `batch_gate.rs` | Deterministic waiting-Soul inputs, passive life-sim acceptance and Devoted underworld reachability reporting | Change simulation state outside recorded inputs |
| soul-identity | sim-core | Soul ID vs body identity, the one-soul-one-place invariant, carry-over rules | Let a soul exist in two places |
| event log | sim-core | Append-only events with participants, `caused_by` pointers, magnitude and tags; the single source of truth for history | Be edited after writing |
| narrator | sim-core | Pattern library that scans new events and their one-hop neighbors, produces nodes with concrete stakes (who, how much, by when), frequency budget, soul-centred salience | Interrupt without at least two defensible options |
| rules / options | sim-core | Closed option sets, legality, effect bounds, the rules default for every node | Depend on LLM availability |
| slow-think (planned) | `sim-core` + `sim-wasm` + `web` + `worker-api/` | Rust: rules, default with personality priors, frozen context and validation. Sim_Worker: one pending decision, deadline/session budget, checked inputs and fallback. Decision_Worker: strictly bounded request/response and at most one native binding call. No S or in-browser model | Change the frozen probe seam, let unvalidated output reach the simulation, or use a trial config in the hosted path |
| scenes | web | Life-first scene context and current actions; finite pictures for five actual Player_Node families and the player's own death/rebirth, static template Dream; event-bound historical identity and optional picture performances | Compute outcomes, invent historical ages, or gate current actions on a picture performance |
| web-shell | web | Loading the WASM into the Sim_Worker and owning the only `WasmSim`; the Worker_Protocol; run/pause/step and Speed; showing tick, checksum and ticks-per-second; the Web_Build into `web/dist` and the GitHub Actions deploy. LifeSurface is primary; TownView is optional. The replay gallery and settings page remain later scopes | Mutate simulation state except through the Worker_Protocol; load the WASM on the Main_Thread |

## Dependency direction

```
web (scenes, shell, LLM adapter) ──> sim-wasm ──> sim-core
sim-cli ──────────────────────────────────────> sim-core
eval runner ──> sim-core (context rendering + validation) and the LLM adapter
```

`sim-core` has no dependency on rendering, networking, threads, clocks, or the browser.

## Historical Spec planning order (before Spec 8)

1. `sim-core-skeleton`: workspace, tick loop, `TickInput`, checksum, replay check, native-vs-WASM checksum test, tick granularity measurement.
2. `web-shell`: minimal page that loads the WASM and shows tick and checksum; deploy target.
3. `llm-probe`: runner for the locked evaluation cards (closed-set decision and fact synthesis), latency, size and cold-start measurements for the candidate runtimes.
4. `life-sim` (with the soul-identity core): done.
5. `underworld` (thin; target 2026-11-15): `sim-core` plus `sim-cli` and Snapshot extensions, no UI. Joss paper, offerings, dreams, hauntings, bribes as appeals, birth slots, rebirth with a small carry-over, and the decision-node convention (frozen context, rule-generated closed set, rules default with personality priors, an external choice taken from `TickInput` when present) with two nodes, `dream_interpretation` and `magistrate_ruling`. No model call.
6. First playable version: **accepted and audited locally** (2026-11-20; [final audit](../../docs/first-playable-audit.md)), within the Author's window extended through 2026-11-22 (2026-11-19 ruling). Spec 6 was pushed to `main` as `223cbf3`; GitHub Actions run `44713611315` completed successfully on 2026-11-20, including the gates-and-deploy job, and the deployed site is reachable. The last confirmed production version is Spec 6. The slice provides the rules-only Narrator and Player_Node loop, paid Rebuilt_Body Set/Adjust Customization, clock pacing and the interactive advancement gate, Town_View, four template scenes and panels, batch reporting, and the recorded playthrough and its browser Smoke_Test. Spec 6 makes no model calls and adds no UI controls for haunting or Bribes. The C4 decision is `change` (2026-11-19): keep the placeholder `SpriteSet`, no third-party media, and an empty `web/assets/ASSETS.json`. Rebuilt_Body's unique benefit is control over named Traits, not a claim of overall superiority; Carry_Over is shared by all paths.
7. `slow-think` (Spec 7; planning draft started 2026-11-20): Workers AI `clef` inside the existing closed Decision_Node sets, with recorded same-tick choices and Rules_Default fallback, plus the Decision_Worker and self-contained artifact branch. The disposable Deploy-button trial remains a STOP requiring explicit Author approval before any branch push, temporary Worker or live inference call. No S and no UI redesign.
8. `life-in-view` (Spec 8): **functionally complete / visual-experience unaccepted / superseded by Spec 9**. The Author's completed personal playtest gives R15.9/task 5.4 functional acceptance PASS and visual/experience acceptance FAIL. Delivery `b0965db96b2a42609b25b2371822eac42852e5ab`, runtime `bdc8bbd7388eef09d11db307f793a98c2ab791dc`, three-file Spec and C1–C5 evidence remain unchanged historical records; no internal Spec 8 rework or retroactive full PASS.
9. `life-unfolds` (Spec 9): **basically complete; LU-P1 accepted by the Author**. Final local repair `6b692f5` has clean technical re-review; copy, retained memorials, modern portraits and complete certificate/scenes are delivered. Historical failures and Spec 8/C1–C5 remain unchanged. Any further authorized polish remains local; LU-P2 and named both-site publication are still separate. [Requirements](../specs/life-unfolds/requirements.md), [design](../specs/life-unfolds/design.md), [tasks](../specs/life-unfolds/tasks.md).
10. `obituary` (Spec10): **approved for local implementation after the Author's five revisions**. Own-player death only: complete read-only death-time kin summary, judge Llama3.3-70B-FP8-Fast40–110-word narration sharing existing40UTC-day10-session admission, exact public/failure origin templates, memory-only ledger and hash-bound sidecar export. No browser import/replay playback/viewer, IndexedDB or change to core replay.rs. Local beforeDecember1; publication and at most10 real calibration/validation calls still require named LU-P2 approval; prompt edits require Author confirmation. [Requirements](../specs/obituary/requirements.md), [design](../specs/obituary/design.md), [tasks](../specs/obituary/tasks.md).

## Current Spec 9 + Spec 10 delivery and release

- Spec 7 functionality/public delivery and the separate Judge release are accepted. Spec 8 (`life-in-view`) is functionally complete, visually/experientially unaccepted and superseded; keep its original C1–C5 evidence and split acceptance.
- Spec 9 (`life-unfolds`) delivers human copy/Start/calendar/pace, a complete factual notebook with bounded rendering, eight large scene families and usable people/Underworld files. LU-P1 and the confirmed modern-portrait expansion are accepted at reviewed repair `6b692f5`.
- Spec 10 (`obituary`) adds an observation-only complete death-time kin summary, frozen life-owned facts, exact public/failure templates, one-shot Judge narration, memory-only historical cards and a sidecar bound to unchanged replay bytes. Native per-category PersonID uniqueness retains distinct people with identical model-visible names/relations. Narration never owns tick/scene/input control or alters World/RNG/checksum/replay v5.
- Runtime baseline `582932444c1632880b0cd2480aad21778d33b6c3` passes independent review. Named LU-P2 authorization covers both existing sites through green-main static and dependent checked-Judge CI, with the existing publisher, stable namespace/Secret/counters and disabled→check→enabled policy. Real validation is serial, cumulatively at most ten authorized calls within the existing 40/UTC-day and 10/session-lifetime pool; exhaustion with missing proof requires an Author decision, not skipped verification or unauthorized calls. Prompt changes require confirmation for later deaths only.
- Spec 9/10 v4 is published and technically verified at source `05794477dab0504fbfd207d0ffa346761512b507`: full main46128864365/1 and checked Judge46130496953/1 both succeed. Public template/zero-model export and real Judge paragraph/native replay-sidecar proof pass; late words remain under the original life after legal rebirth and Skip does not advance ticks. Cumulative real calls3/10, daily/session allowance37/7 at2026-11-28T09:34:52Z; earlier v2/v3 quality failures and the failed Native gate run stay historical. Final Author wording experience is pending, not self-declared acceptance. Exact versions, artifact identities, original words and factual summary are in [the release audit](../../docs/life-unfolds-lu-p2.md), with approved [Life Unfolds tasks](../specs/life-unfolds/tasks.md) and [Obituary tasks](../specs/obituary/tasks.md).

## Historical next steps (2026-11-20; spec 6 accepted and production deployed)

- Spec 1 (`sim-core-skeleton`) is done: gates pass from a clean build, and the audit is in `docs/sim-core-skeleton-audit.md`. Known open item from it: the weekly half of the tick measurement can only be re-run at commit `bac46e3`.
- Spec 2 (`web-shell`) is **fully done, including the live deploy.** The `web/` app, the Web_Build (`scripts/web-build.sh` → `web/dist`), the Type_Check / Unit_Tests / Smoke_Test gates, the `wrangler.jsonc` Static Assets config and `.github/workflows/deploy.yml` are all in place; gates pass from a clean build and in CI; and the audit is in `docs/web-shell-audit.md`. The site is live at <https://back-in-the-family.2290698778.workers.dev> (first deploy of commit `76ab0bb`, 2026-11-05). The Deploy_Workflow is **enabled**: a push to `main` runs the gates and, when they pass, deploys `web/dist` to Cloudflare Workers Static Assets automatically. The Cloudflare secrets (`CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`) and the repo variable `DEPLOY_ENABLED=true` are set. The "ask before any deploy" spirit still holds for manual or out-of-band deploys, but pushing green commits to `main` now deploys on its own — merge to `main` deliberately.
- Spec 3 (`llm-probe`) is done, audited (`docs/llm-probe-audit.md`) and deployed: commit `b121253` was pushed to `main` and CI run `42751453227` deployed it on 2026-11-10. The Report is `docs/llm-probe.md`; no Combination passed the Thresholds, and its recommendation was Rules_Default for both task types. The Author decided on 2026-11-10 (see the tech.md "LLM runtime" row and `docs/kiro-log.md`): D = Rules_Default plus Workers AI clef picking inside the rule-generated closed set (not Threshold-passing; an informed choice, to be validated in the slow-think spec with in-simulation metrics), S = rules only, a generative LLM for presentation text only, no in-browser LLM.
- Spec 4 (`life-sim`) is **done** (2026-11-11): the thin life simulation and soul-identity core replace the skeleton model in `sim-core`; the Context_Builder and the Snapshot are in; the 80-year acceptance batch runs in `scripts/gates.sh`; the Params are calibrated (births 1,000/100 ppm). The arrival ratio R17.8 (`outsiders <= births`) is the hard target; `outsiders <= births / 3` is reported only (Author, 2026-11-11, audit). Audited in `docs/life-sim-audit.md`; pushed to `main` and deployed by CI run `43134392006` on 2026-11-12.
- Spec 5 (`underworld`) is **done** (2026-11-16): the underworld mechanics, Auto_Player, passive and Devoted batches, checker tests and native/WASM underworld replay fixture are in place; audited in `docs/underworld-audit.md` (task 13.1, follow-ups 14.1 and 15.1). Gate time: task 15.1 (Author, option B) added `[profile.dev.package.sim-core] opt-level = 2` to the workspace `Cargo.toml` (debug assertions and overflow checks stay on) and raised the CI `timeout-minutes` from 45 to 60; `scripts/gates.sh` from a clean build fell from 1,258 s to 377 s with byte-identical batch output. Pushed to `main` and deployed by CI run `43789626782` on 2026-11-16 (about 10 minutes).
- Spec 7 planning started after local Spec 6 acceptance. The Spec 6 `main` push (`223cbf3`) passed the existing gates and deploy workflow in GitHub Actions run `44713611315`; the deployed site is reachable. The later slow-think work, B-direction interface redesign and presentation-text layer remain separate scopes.
- Hooks were tried and removed on 2026-11-04 (output never reached the agent; see `docs/kiro-log.md`); `sim-cli batch` runs as a step in `scripts/gates.sh`. When a later spec changes tick logic, regenerate the fixtures on purpose (`scripts/regen-fixtures.sh`) and say so in the commit.

## Historical Spec 7 boundaries at its C5 checkpoint

This records the earlier local C5 review stop, before the separate permanent public-delivery grant. Its implementation and evidence are documented in `docs/slow-think-audit.md`; the later accepted Spec 7 publication/delivery and unchanged own-account entry are recorded in the root README. It is not the current Spec 8 status or new release authority.

- `worker-api/` owns the same-origin Decision_Worker, generated binding types and fake/runtime checks. `tests/runtime/hosted-candidate.test.ts` consumes checked assets and the Worker bundle only after both builds; pre-build unit tests require no prior build outputs.
- `scripts/check-decision-contract.ts` and `scripts/tests/decision-contract.test.ts` hold Node-only frozen mapping/parity checks outside the frontend tree. Web_Build checks the frozen bytes before Vite; the full-web eval import guard remains unchanged.
- `scripts/prepare-gates.sh` prepares the complete fixed public SDK cache separately from offline gates. The existing artifact source/metadata pins and private thirteen-entry license closure bind the checked prebuilt tree; no publisher rebuild or Rust dependency is needed by the independent Node consumer.
- Source inference and the independent hosted candidate remain disabled with the explicit 16,384-byte policy. Both permanent publisher guards remain false, no permanent ref/button is authorized, and C5 grants no push, deploy, hosted switch or release activation.

## Spec 8 Functional Delivery — Visual Unaccepted, Superseded

- `ui/LifeSurface.svelte` keeps scene context, current choices/Underworld actions and recorded results in the primary reading lane; identity/relationships and an initially collapsed town map are secondary. Historical scenes do not hide or delay current actions.
- `main/key-scene.ts`, `ui/KeyScene.svelte` and `ui/ScenePicture.svelte` present the five actual Player_Node families (family death, inheritance, debt due, feud, life stage) and the player's own death/rebirth with finite optional performances, Skip and reduced motion. Dream remains static template text.
- `ui/UnderworldPanel.svelte` exposes Dream intents, decimal-u64 Bribe, eligible connected Haunt targets, all three rebirth paths, shared Carry_Over and paid Rebuilt_Body Set/Adjust customization. Current World resources/eligibility and admission/application/rejection results stay distinct.
- Historical lifecycle scenes retain event body/name/origin. Only biological Birth establishes historical age zero and infant art; other lifecycle events preserve unknown historical age instead of borrowing current age. Current Soul/body/Waiting identity remains separately authoritative.
- Selected CC0 pack crops and original project art are registered in `web/assets/`; full source notices/licenses and the established artifact `NOTICE` remain intact. Existing dependency pins, default-off public/generic inference, private judge gating/counters and own-account deployment policies are unchanged.

LV-C1–LV-C4 and independent C5 technical/visual review remain historical accepted evidence at delivery `b0965db96b2a42609b25b2371822eac42852e5ab`, runtime `bdc8bbd7388eef09d11db307f793a98c2ab791dc`. The Author's later personal trial settles R15.9/task 5.4 as **functional PASS / visual-experience FAIL**: functionally complete, visually unaccepted, superseded by Spec 9, not full Spec 8 PASS or an execution fault. Preserve `.kiro/specs/life-in-view/` and C1–C5 records without rewriting them. The owned preview service is stopped after the trial. No publication/model/cloud authority follows.

## Approved Spec 9 Structure and Release Boundary

Spec 9's copy/interaction/memorial/portrait work is delivered and LU-P1 accepted. Its historical evidence and all legal operations remain unchanged. Approved Spec 10 adds own-death narration and its read-only complete kin observer, not new rules. One IntegrationOwner coordinates shared App/reducer/Worker/presentation edits with authorized local polish; no new art approval or persistence/replay-player work is introduced.

The final Spec 9 local repair is6b692f5 with clean technical review/basic-completion acceptance. Retain ordinary/judge/native/art/license evidence and original failures; combined-source checks are Spec 10/LU-P2 prerequisites. The authorized native observation now supplies complete death-time family lists without changing canonical state. No-heir/saturation-ambiguous estate valuation is still unavailable, not a fabricated zero.

Remain non-main until named combined LU-P2 publication approval; deploy both frontends through existing green-main static/dependent-judge CI. Preserve JUDGE_CODE, DO namespace/pool/counters,40UTC-day10-session caps, inference policy and Clef decision behavior. Narration shares those counters; ordinary login/page-load/CI makes zero AI calls. At most10 real narration calibration/validation calls require a separate clause in the same LU-P2 grant, with prompt changes confirmed by the Author. Local implementation approval grants neither push nor real inference.


> **Published status (2026-11-28):** Combined LU-P2 publication and live v4 verification subsequently completed on `main` (`0579447` / `0ffd65d`; full release record in `docs/life-unfolds-lu-p2.md`).
