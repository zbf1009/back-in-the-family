<p align="center">
  <img src="docs/assets/github-banner.png" alt="Back in the Family — Born here. Die here. Repeat." width="100%" />
</p>

<p align="center">
  <strong>A deterministic reincarnation life-sim in Rust &amp; WebAssembly, with sparse AI at narrow, verifiable seams.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/zbf1009/back-in-the-family?style=for-the-badge&labelColor=0A0A0A&color=666662" alt="License: Apache-2.0" /></a>
  <img src="https://img.shields.io/badge/RUST-1.99_%E2%86%92_WASM-FF5500?style=for-the-badge&logo=rust&logoColor=white&labelColor=0A0A0A" alt="Rust to WebAssembly" />
  <img src="https://img.shields.io/badge/SVELTE_5-TYPESCRIPT-0A0A0A?style=for-the-badge&logo=svelte&logoColor=FF5500&labelColor=333333" alt="Svelte 5 and TypeScript" />
  <img src="https://img.shields.io/badge/CLOUDFLARE-WORKERS_AI-0A0A0A?style=for-the-badge&logo=cloudflare&logoColor=FF5500&labelColor=333333" alt="Cloudflare Workers AI" />
</p>

<p align="center">
  <a href="https://back-in-the-family.2290698778.workers.dev">Play Online</a> ·
  <a href="https://youtu.be/8kBnMgjfPtY">Watch Demo (2:56)</a> ·
  <a href="#deploy-to-cloudflare">Deploy to Cloudflare</a> ·
  <a href="docs/llm-probe.md">Eval Benchmark</a> ·
  <a href="LICENSE">Apache-2.0</a>
</p>

---

*Born here. Die here. Repeat.*

After a Halloween filing error at the local branch of the Underworld Bureau, everyone who dies in this small American town can only be reincarnated back into the town's own newborns. You live a life, accumulate debts, favors, and grudges, pass away, spend joss paper at your Underworld desk to haunt or send dreams to the living, and come back in a new body among neighbors who still remember who you used to be.

Underneath the game is a simulation architecture experiment: instead of putting a language model behind every villager, **deterministic Rust code owns world state, rules, and legality**, and hosted AI enters only at two narrow seams where judgment or prose actually adds something—while keeping exported replays bit-exact with zero model calls.

## Try It

- **Live web build (rules-only, zero model calls):** <https://back-in-the-family.2290698778.workers.dev>
- **3-minute walkthrough video:** <https://youtu.be/8kBnMgjfPtY>
- **To replay the town from the demo video:** expand **Advanced** before pressing **Start**, set seed `208` and Town size `50`.

The public site runs purely as static assets in a browser Web Worker (`Rules_Default` for NPC choices and deterministic obituary templates). A separate code-gated deployment enables live Cloudflare Workers AI (`@cf/cloudflare/clef` and `@cf/meta/llama-3.3-70b-instruct-fp8-fast`) behind a Durable Object rate limiter, or you can deploy your own copy on Cloudflare below and opt in on your own account.

## Architecture

```text
  Deterministic Core (crates/sim-core -> WebAssembly, 1 tick = 1 day)
  Pure-integer Rust · Counter PRNG · 15-step daily loop · Causal EventLog · BLAKE3 checksum
        |                                                      |
        | Sparse NPC choice (dream / bribe):                   | Player death only:
        | frozen recent history + 3 legal options              | read-only closed fact summary
        v                                                      v
  Decision Model (Workers AI clef)                     Generative LLM (Llama 3.3 70B)
  Picks 1 option ID from the closed set                Writes one 40-110 word obituary
        |                                                      |
        | Validated locally -> recorded as                     | Checked by lexical guard ->
        | TickInput alongside player actions                   | kept outside the checksum
        v                                                      v
  Bit-exact native & browser replay                    SHA-256-bound presentation sidecar
  (0 model calls on replay)                            (template fallback when AI is off)
```

- **Deterministic core (`sim-core`):** Plain Rust structs (no ECS) running at 1 tick = 1 simulated day. Floating-point arithmetic, unordered maps, threads, clocks, and standard RNG crates are banned via `clippy.toml` and source-scanner tests. Random rolls are pure functions of `(seed, entity_id, stream_tag, tick, index)`. Living and dead residents are distinct enum variants, every soul occupies a single map slot, and every event folds into a rolling BLAKE3 checksum that matches bit for bit across native Rust and `wasm32`.
- **Sparse decision seam (`worker-api` + `@cf/cloudflare/clef`):** When your ghost sends a dream or bribes the Magistrate, the core freezes a compact slice of recent history and computes a closed set of three legal options with bounded effects. The Worker asks `clef` for one ID; the browser validates it locally in WASM and records it as a normal `Choose` input. Replaying an exported `.replay.json` reproduces every daily checksum without calling any model. Timeouts, errors, or exhausted quotas fall back seamlessly to `Rules_Default`.
- **Read-only obituary seam (`@cf/meta/llama-3.3-70b-instruct-fp8-fast`):** On player death, a read-only observer hands closed recorded life facts to Llama 3.3 70B to draft a local-paper obituary. A lexical validator blocks invented names, causes of death, jobs, or unmodeled claims; failures fall back to deterministic templates. Presentation text never enters simulation state or checksums and exports as a SHA-256-bound sidecar file.

## Model Evaluation (`eval/probe/`)

Before wiring any model into the game, candidate local and hosted runtimes were evaluated against a locked benchmark of 142 scenario cards (`34` dev, `108` locked, `172` shuffled option-order pairs; keys locked before any model ran). Full methodology, commands, and numbers live in [`docs/llm-probe.md`](docs/llm-probe.md).

| Runtime / Model | Option-order flip rate (172 shuffled pairs) | Notes |
|---|---|---|
| WebLLM Qwen3.5 0.8B (in-browser) | `47.1%` (`81/172`) | High positional sensitivity |
| WebLLM Qwen3.5 2B (in-browser) | `41.9%` (`72/172`) | Still heavily order-dependent |
| Workers AI Gemma 26B | `20.9%` (`36/172`) | Moderate positional flips |
| DeepSeek reasoning reference | `19.8%` (`34/172`) | Strongest plausibility, still flips on reorder |
| **Workers AI `clef` (27B)** | **`0.0%` (`0/172`)** | **`85%` acceptable, `0` illegal outputs** |

Because `clef` achieved zero order flips and zero illegal outputs while remaining weak on subtle single-trait contrast pairs (`4/15`), deterministic rules keep ownership of option legality, effect bounds, and personality priors, while `clef` chooses safely inside the closed set.

> Note: License URLs for `@cf/cloudflare/clef` and `@cf/cloudflare/clef-flash` were not published on their model pages at audit time (`docs/llm-probe-audit.md`); no third-party license claim is made for those hosted endpoints.

## Repository Layout

| Path | Role |
|---|---|
| `crates/sim-core` | Pure-integer deterministic simulation engine, canonical encoding, BLAKE3 checksums, replay DTOs, `proptest` suites |
| `crates/sim-wasm` | `wasm-bindgen` bridge and native-vs-WASM parity tests |
| `crates/sim-cli` | Headless runner for recording, bit-exact replay verification, snapshots, 80-year batch checks, and timing |
| `web/` | Svelte 5 + TypeScript browser app running WASM inside a dedicated Web Worker, plus unit and Playwright smoke tests |
| `worker-api/` | Cloudflare Worker serving static assets and bounded `/api/decision` & `/api/obituary` endpoints (plus Durable Object judge gate) |
| `eval/` | Locked 142-card benchmark (`eval/cards/`) and browser/hosted evaluation harness (`eval/probe/`) |
| `fixtures/` | Golden v5 parity replays and grading fixtures |
| `.kiro/` | Steering rules (`.kiro/steering/`) and 11 specification directories (`.kiro/specs/`) |
| `docs/` | Architecture notes, evaluation report (`llm-probe.md`), milestone audits, and full development log (`kiro-log.md`) |

## Quick Start

Prerequisites (tested on Linux):
- [`rustup`](https://rustup.rs) — reads `rust-toolchain.toml` (Rust `1.99.1`, `rustfmt`, `clippy`, `wasm32-unknown-unknown`)
- [`mise`](https://mise.jdx.dev) — reads `mise.toml` (`wasm-bindgen-cli 0.2.130`, Node `26.7.0`, `pnpm 10.33.1`)
- System Google Chrome (only needed for the Playwright smoke tests; no browser is downloaded)

### Run the web app locally (no Cloudflare account needed)

```sh
mise install
mise exec -- pnpm --dir web install --frozen-lockfile
scripts/web-build.sh
mise exec -- pnpm --dir web run preview   # http://localhost:4173
```

### Headless CLI & replay verification

```sh
cargo run -p sim-cli -- record --seed 1 --ticks 2000 --random-inputs 120 --out /tmp/run.replay.json
cargo run -p sim-cli -- replay /tmp/run.replay.json          # exits 0 and prints "ok <path>"
cargo run -p sim-cli -- batch --seeds 1..=20 --ticks 2000    # invariants + round-trip verification
cargo run --release -p sim-cli -- measure                    # native timing for one 80-year life (29,200 ticks)
```

You can also export any browser playthrough from **Technical details → Export replay** and verify it locally with `sim-cli replay world-1.replay.json`.

### Full quality gates

```sh
scripts/gates.sh
```

Runs formatting, dependency bans (`rand`/`getrandom` forbidden in `sim-core`), native + `wasm32` Clippy, all Rust/WASM/web/worker/probe unit and property tests (100+ `proptest` and `fast-check` properties), 80-year headless batch checks, production Web/Worker builds, offline deployment-artifact verification, and Playwright browser smoke tests.

## Deploy to Cloudflare

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/zbf1009/back-in-the-family/tree/cloudflare-deploy)

The button imports the CI-published `cloudflare-deploy` artifact branch (prebuilt `dist/`, `worker.js`, `LICENSE`, `NOTICE`, and pinned Wrangler config—no Rust or Vite build required):

- **Branch / ref:** `cloudflare-deploy` (pick a new Worker name in your copied repo)
- **Root directory:** `/` with an **empty application build command**
- **Environment variables:** `NODE_VERSION=26.7.0`, `PNPM_VERSION=10.33.1`
- **Deploy command:** `pnpm exec wrangler deploy`

Copied deployments start with `INFERENCE_ENABLED: "false"` and `MAX_REQUEST_BYTES: "16384"`, playable immediately in rules-only mode (`Rules_Default` + template obituaries). Enabling Workers AI is an explicit opt-in on your own Cloudflare account; keep in mind that direct endpoint requests consume your account's Workers AI quota. Full artifact verification and transport notes are documented in [`docs/slow-think-audit.md`](docs/slow-think-audit.md).

## Development Process & Docs

Built for **Kiroween 2026 (Frankenstein category)** using a spec-first workflow organized into 11 specs under [`.kiro/specs/`](.kiro/specs/) and three always-loaded steering files under [`.kiro/steering/`](.kiro/steering/). Specs 1–3 were designed and executed end-to-end in Kiro CLI; from Spec 4 onward, leaf implementation continued under the same `.kiro/` specifications, steering prohibitions, and automated gates using an auxiliary terminal workbench (`omp`).

- [`docs/kiro-log.md`](docs/kiro-log.md) — chronological engineering log (spec reviews, fault injections, hook experiments, and tool handoffs)
- [`docs/llm-probe.md`](docs/llm-probe.md) — locked 142-card model evaluation report
- [`docs/tick-granularity.md`](docs/tick-granularity.md) — daily vs. weekly tick benchmark
- [`docs/development-roadmap.md`](docs/development-roadmap.md) & `docs/*-audit.md` — milestone audits and release records

## Prior work disclosure

- **Design notes.** The game concept was sketched in private notes before the
  submission period began. No code, assets, or text from those notes are in
  this repository.
- **Research consulted for ideas only, no code used:** *Talk of the Town*
  (James Ryan, *Curating Simulated Storyworlds*, 2018), *Neighborly*
  (Johnson-Bey et al., IEEE CoG 2022), and *Felt* (Kreminski et al.).
- **Verifiable history.** This repository started empty; its first commit
  contains only the license, this README, and `.gitignore`. All code was
  written during the Kiroween 2026 submission period and can be traced
  through the commit history.

## Third-party libraries and assets

<details>
<summary>Rust workspace dependencies (<code>Cargo.lock</code>)</summary>

The Name_List in `crates/sim-core/src/names.rs` is the project's own: written for this project, Apache-2.0 (same as the repository). It is not third-party data.
The Magistrate's name in `crates/sim-core/src/underworld/magistrate.rs` is also the project's own, not third-party data. The underworld implementation added no new third-party package; the only Rust lockfile change adds the already-listed `proptest` as a `sim-cli` test dependency.

| Name | Version | License | Used for |
|---|---|---|---|
| [`blake3`](https://crates.io/crates/blake3) (feature `pure`, default features off) | 1.8.7 | CC0-1.0 OR Apache-2.0 OR Apache-2.0 WITH LLVM-exception | Per-tick state checksum in `sim-core` (first 8 bytes of the BLAKE3 hash of the canonical encoding) |
| [`serde`](https://crates.io/crates/serde) (feature `derive`) | 1.0.229 | MIT OR Apache-2.0 | Replay file (de)serialization in `sim-core`, confined to the DTO types in `replay.rs` |
| [`serde_json`](https://crates.io/crates/serde_json) | 1.0.154 | MIT OR Apache-2.0 | Replay file JSON reading and writing in `sim-core`; reads the `--config` file in `sim-cli` |
| [`serde_core`](https://crates.io/crates/serde_core) | 1.0.229 | MIT OR Apache-2.0 | Transitive (`serde`, `serde_json`): serde's core traits |
| [`serde_derive`](https://crates.io/crates/serde_derive) | 1.0.229 | MIT OR Apache-2.0 | Transitive (`serde`): derive macros, build-time only |
| [`proc-macro2`](https://crates.io/crates/proc-macro2) | 1.0.107 | MIT OR Apache-2.0 | Transitive (`serde_derive`): proc-macro support, build-time only |
| [`quote`](https://crates.io/crates/quote) | 1.0.47 | MIT OR Apache-2.0 | Transitive (`serde_derive`): code generation, build-time only |
| [`syn`](https://crates.io/crates/syn) | 3.0.9 | MIT OR Apache-2.0 | Transitive (`serde_derive`): Rust parser, build-time only |
| [`unicode-ident`](https://crates.io/crates/unicode-ident) | 1.0.27 | (MIT OR Apache-2.0) AND Unicode-3.0 | Transitive (`proc-macro2`, `syn`): identifier tables, build-time only |
| [`itoa`](https://crates.io/crates/itoa) | 1.0.18 | MIT OR Apache-2.0 | Transitive (`serde_json`): integer formatting |
| [`memchr`](https://crates.io/crates/memchr) | 2.8.3 | Unlicense OR MIT | Transitive (`serde_json`): byte search |
| [`zmij`](https://crates.io/crates/zmij) | 1.0.23 | MIT | Transitive (`serde_json`): number formatting |
| [`arrayvec`](https://crates.io/crates/arrayvec) | 0.7.8 | MIT OR Apache-2.0 | Transitive (`blake3`): fixed-capacity vectors |
| [`cfg-if`](https://crates.io/crates/cfg-if) | 1.0.5 | MIT OR Apache-2.0 | Transitive (`blake3`): conditional compilation macro |
| [`constant_time_eq`](https://crates.io/crates/constant_time_eq) | 0.4.2 | CC0-1.0 OR MIT-0 OR Apache-2.0 | Transitive (`blake3`): constant-time comparison |
| [`cpufeatures`](https://crates.io/crates/cpufeatures) | 0.3.1 | MIT OR Apache-2.0 | Transitive (`blake3`): CPU feature detection |
| [`proptest`](https://crates.io/crates/proptest) | 1.12.0 | MIT OR Apache-2.0 | Dev/test only: property-based tests in `sim-core/tests/properties.rs` (generates test inputs; never used by the simulation) |
| [`rand`](https://crates.io/crates/rand) | 0.10.3 | MIT OR Apache-2.0 | Dev/test only; transitive (`proptest`): random test-input generation |
| [`rand_core`](https://crates.io/crates/rand_core) | 0.10.1 | MIT OR Apache-2.0 | Dev/test only; transitive (`rand`, `chacha20`, `getrandom`, `rand_xorshift`) |
| [`rand_xorshift`](https://crates.io/crates/rand_xorshift) | 0.5.0 | MIT OR Apache-2.0 | Dev/test only; transitive (`proptest`) |
| [`chacha20`](https://crates.io/crates/chacha20) | 0.10.2 | MIT OR Apache-2.0 | Dev/test only; transitive (`proptest`) |
| [`core_detect`](https://crates.io/crates/core_detect) | 1.0.0 | MIT/Apache-2.0 | Dev/test only; transitive (`proptest`) |
| [`getrandom`](https://crates.io/crates/getrandom) | 0.4.3 | MIT OR Apache-2.0 | Dev/test only; transitive (`rand`, `tempfile`) |
| [`bit-set`](https://crates.io/crates/bit-set) | 0.11.1 | Apache-2.0 OR MIT | Dev/test only; transitive (`proptest`) |
| [`bit-vec`](https://crates.io/crates/bit-vec) | 0.10.1 | Apache-2.0 OR MIT | Dev/test only; transitive (`bit-set`) |
| [`bitflags`](https://crates.io/crates/bitflags) | 2.13.2 | MIT OR Apache-2.0 | Dev/test only; transitive (`proptest`, `rustix`) |
| [`num-traits`](https://crates.io/crates/num-traits) | 0.2.19 | MIT OR Apache-2.0 | Dev/test only; transitive (`proptest`) |
| [`regex-syntax`](https://crates.io/crates/regex-syntax) | 0.8.11 | MIT OR Apache-2.0 | Dev/test only; transitive (`proptest`): regex-based string strategies |
| [`rusty-fork`](https://crates.io/crates/rusty-fork) | 0.3.1 | MIT/Apache-2.0 | Dev/test only; transitive (`proptest`): forked test runs |
| [`wait-timeout`](https://crates.io/crates/wait-timeout) | 0.2.1 | MIT/Apache-2.0 | Dev/test only; transitive (`rusty-fork`) |
| [`quick-error`](https://crates.io/crates/quick-error) | 1.2.3 | MIT/Apache-2.0 | Dev/test only; transitive (`rusty-fork`) |
| [`fnv`](https://crates.io/crates/fnv) | 1.0.7 | Apache-2.0 / MIT | Dev/test only; transitive (`rusty-fork`) |
| [`tempfile`](https://crates.io/crates/tempfile) | 3.27.0 | MIT OR Apache-2.0 | Dev/test only; transitive (`rusty-fork`) |
| [`fastrand`](https://crates.io/crates/fastrand) | 2.5.0 | Apache-2.0 OR MIT | Dev/test only; transitive (`tempfile`) |
| [`once_cell`](https://crates.io/crates/once_cell) | 1.21.4 | MIT OR Apache-2.0 | Dev/test only; transitive (`tempfile`) |
| [`errno`](https://crates.io/crates/errno) | 0.3.14 | MIT OR Apache-2.0 | Dev/test only; transitive (`rustix`) |
| [`rustix`](https://crates.io/crates/rustix) | 1.1.6 | Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT | Dev/test only; transitive (`tempfile`) |
| [`linux-raw-sys`](https://crates.io/crates/linux-raw-sys) | 0.12.1 | Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT | Dev/test only; transitive (`rustix`), Linux only |
| [`unarray`](https://crates.io/crates/unarray) | 0.1.4 | MIT OR Apache-2.0 | Dev/test only; transitive (`proptest`) |
| [`r-efi`](https://crates.io/crates/r-efi) | 6.0.0 | MIT OR Apache-2.0 OR LGPL-2.1-or-later | Dev/test only; transitive (`getrandom`), UEFI targets only; used under MIT OR Apache-2.0 |
| [`windows-sys`](https://crates.io/crates/windows-sys) | 0.61.2 | MIT OR Apache-2.0 | Dev/test only; transitive (`errno`, `rustix`, `tempfile`), Windows only |
| [`windows-link`](https://crates.io/crates/windows-link) | 0.2.1 | MIT OR Apache-2.0 | Dev/test only; transitive (`windows-sys`), Windows only |
| [`wasm-bindgen`](https://crates.io/crates/wasm-bindgen) | 0.2.130 | MIT OR Apache-2.0 | Rust/JavaScript bindings in `sim-wasm` (exact pin `=0.2.130`; the CLI from `mise.toml` must match). Compiled for the host too, but only meaningful on wasm32 |
| [`wasm-bindgen-macro`](https://crates.io/crates/wasm-bindgen-macro) | 0.2.130 | MIT OR Apache-2.0 | Transitive (`wasm-bindgen`): `#[wasm_bindgen]` proc macro, build-time only |
| [`wasm-bindgen-macro-support`](https://crates.io/crates/wasm-bindgen-macro-support) | 0.2.130 | MIT OR Apache-2.0 | Transitive (`wasm-bindgen-macro`): macro implementation, build-time only |
| [`wasm-bindgen-shared`](https://crates.io/crates/wasm-bindgen-shared) | 0.2.130 | MIT OR Apache-2.0 | Transitive (`wasm-bindgen`): schema shared with the CLI |
| [`bumpalo`](https://crates.io/crates/bumpalo) | 3.20.3 | MIT OR Apache-2.0 | Transitive (`wasm-bindgen-macro-support`): arena allocator, build-time only |
| [`rustversion`](https://crates.io/crates/rustversion) | 1.0.23 | MIT OR Apache-2.0 | Transitive (`wasm-bindgen`): rustc version cfgs, build-time only |
| [`wasm-bindgen-test`](https://crates.io/crates/wasm-bindgen-test) | 0.3.80 | MIT OR Apache-2.0 | Dev/test only: `sim-wasm/tests/parity.rs`, run natively and in Node via `wasm-bindgen-test-runner` |
| [`wasm-bindgen-test-macro`](https://crates.io/crates/wasm-bindgen-test-macro) | 0.3.80 | MIT OR Apache-2.0 | Dev/test only; transitive (`wasm-bindgen-test`): `#[wasm_bindgen_test]` proc macro |
| [`wasm-bindgen-test-shared`](https://crates.io/crates/wasm-bindgen-test-shared) | 0.2.130 | MIT OR Apache-2.0 | Dev/test only; transitive (`wasm-bindgen-test`): shared with the test runner |
| [`js-sys`](https://crates.io/crates/js-sys) | 0.3.107 | MIT OR Apache-2.0 | Dev/test only; transitive (`wasm-bindgen-test`, `wasm-bindgen-futures`): JavaScript built-in bindings (wasm32 targets) |
| [`wasm-bindgen-futures`](https://crates.io/crates/wasm-bindgen-futures) | 0.4.80 | MIT OR Apache-2.0 | Dev/test only; transitive (`wasm-bindgen-test`): async test support (wasm32 targets) |
| [`minicov`](https://crates.io/crates/minicov) | 0.3.8 | Apache-2.0/MIT | Dev/test only; transitive (`wasm-bindgen-test`): coverage runtime (wasm32 targets) |
| [`nu-ansi-term`](https://crates.io/crates/nu-ansi-term) | 0.50.3 | MIT | Dev/test only; transitive (`wasm-bindgen-test`): coloured test output |
| [`cast`](https://crates.io/crates/cast) | 0.3.0 | MIT OR Apache-2.0 | Dev/test only; transitive (`wasm-bindgen-test`): checked numeric casts |
| [`oorandom`](https://crates.io/crates/oorandom) | 11.1.5 | MIT | Dev/test only; transitive (`wasm-bindgen-test`): test-order shuffling (not used by the simulation) |
| [`libm`](https://crates.io/crates/libm) | 0.2.16 | MIT | Dev/test only; transitive (`wasm-bindgen-test`, `num-traits`): math routines |
| [`walkdir`](https://crates.io/crates/walkdir) | 2.5.0 | Unlicense/MIT | Dev/test only; transitive (`minicov`): directory walking |
| [`same-file`](https://crates.io/crates/same-file) | 1.0.6 | Unlicense/MIT | Dev/test only; transitive (`walkdir`) |
| [`winapi-util`](https://crates.io/crates/winapi-util) | 0.1.11 | Unlicense OR MIT | Dev/test only; transitive (`same-file`): Windows helpers |
| [`futures-util`](https://crates.io/crates/futures-util) | 0.3.34 | MIT OR Apache-2.0 | Dev/test only; transitive (`js-sys`) |
| [`futures-core`](https://crates.io/crates/futures-core) | 0.3.34 | MIT OR Apache-2.0 | Dev/test only; transitive (`futures-util`) |
| [`futures-task`](https://crates.io/crates/futures-task) | 0.3.34 | MIT OR Apache-2.0 | Dev/test only; transitive (`futures-util`) |
| [`pin-project-lite`](https://crates.io/crates/pin-project-lite) | 0.2.17 | Apache-2.0 OR MIT | Dev/test only; transitive (`futures-util`, `tokio`) |
| [`slab`](https://crates.io/crates/slab) | 0.4.12 | MIT | Dev/test only; transitive (`futures-util`) |
| [`tokio`](https://crates.io/crates/tokio) | 1.54.1 | MIT | Dev/test only; transitive (`wasm-bindgen-futures`): appears in the dev-dependency tree; not used by the simulation |
| [`cc`](https://crates.io/crates/cc) | 1.11.0 | MIT OR Apache-2.0 | Build-time only; transitive (`blake3`, `minicov`): C compiler driver for build scripts |
| [`find-msvc-tools`](https://crates.io/crates/find-msvc-tools) | 0.1.15 | MIT OR Apache-2.0 | Build-time only; transitive (`cc`) |
| [`shlex`](https://crates.io/crates/shlex) | 2.0.1 | MIT OR Apache-2.0 | Build-time only; transitive (`cc`) |
| [`autocfg`](https://crates.io/crates/autocfg) | 1.5.1 | Apache-2.0 OR MIT | Build-time only; transitive (`num-traits`) |
| [`libc`](https://crates.io/crates/libc) | 0.2.191 | MIT OR Apache-2.0 | Transitive (`cpufeatures`, `errno`, `getrandom`): C library bindings (native only) |
| [`borsh`](https://crates.io/crates/borsh) | 1.8.1 | MIT OR Apache-2.0 | Lockfile only, not compiled: optional dependency of `bit-vec` (feature off); `cargo tree --workspace --target all` does not list it |
| [`borsh-derive`](https://crates.io/crates/borsh-derive) | 1.8.1 | Apache-2.0 | Lockfile only, not compiled; transitive (`borsh`) |
| [`bytes`](https://crates.io/crates/bytes) | 1.12.1 | MIT | Lockfile only, not compiled; transitive (`borsh`) |
| [`cfg_aliases`](https://crates.io/crates/cfg_aliases) | 0.2.2 | MIT | Lockfile only, not compiled; transitive (`borsh`) |
| [`proc-macro-crate`](https://crates.io/crates/proc-macro-crate) | 3.5.0 | MIT OR Apache-2.0 | Lockfile only, not compiled; transitive (`borsh-derive`) |
| [`toml_edit`](https://crates.io/crates/toml_edit) | 0.25.18+spec-1.1.0 | MIT OR Apache-2.0 | Lockfile only, not compiled; transitive (`proc-macro-crate`) |
| [`toml_datetime`](https://crates.io/crates/toml_datetime) | 1.1.2+spec-1.1.0 | MIT OR Apache-2.0 | Lockfile only, not compiled; transitive (`toml_edit`) |
| [`toml_parser`](https://crates.io/crates/toml_parser) | 1.1.5+spec-1.1.0 | MIT OR Apache-2.0 | Lockfile only, not compiled; transitive (`toml_edit`) |
| [`winnow`](https://crates.io/crates/winnow) | 1.0.4 | MIT | Lockfile only, not compiled; transitive (`toml_edit`, `toml_parser`) |
| [`indexmap`](https://crates.io/crates/indexmap) | 2.14.2 | Apache-2.0 OR MIT | Lockfile only, not compiled; transitive (`toml_edit`) |
| [`hashbrown`](https://crates.io/crates/hashbrown) | 0.17.1 | MIT OR Apache-2.0 | Lockfile only, not compiled; transitive (`indexmap`) |
| [`equivalent`](https://crates.io/crates/equivalent) | 1.0.3 | Apache-2.0 OR MIT | Lockfile only, not compiled; transitive (`indexmap`) |

The Rust rows match `Cargo.lock` (versions) and the crates' manifests (SPDX strings), checked on 2026-11-10. Nothing in the `llm-probe` spec added a Rust dependency; the twelve "lockfile only" rows were missing from this table and are the optional `borsh` branch of `bit-vec`.

More entries are added here as libraries and assets arrive.

</details>

### Selected life-view artwork

| Name | Version | License | Used for |
|---|---|---|---|
| [RPG Urban Pack](https://kenney.nl/assets/rpg-urban-pack) | 1.0 (package license) | CC0-1.0 | Six modern adult bases, three attributed elder modifications and selected outdoor tiles in `assets/life-view-urban.png` |
| [Roguelike RPG Pack](https://kenney.nl/assets/roguelike-rpg-pack) | 1.0 (official page; package notice gives no version) | CC0-1.0 | Selected interior/document/grave tiles and an attributed lit-candle modification in `assets/life-view-roguelike.png` |
| [Character portrait kit](https://opengameart.org/content/character-portrait-kit) | Source posted March 22, 2018; no package version supplied | CC-BY-4.0 | 96 manually adapted modern adult/elder cells within `assets/life-portraits.png`; original baby/child/neutral/unknown-age cells are separately licensed project work |

Kenney's full package notices and the complete CC0 terms are retained in
[`web/assets/licenses/`](web/assets/licenses/) and the established
[`worker-api/artifact-deploy/NOTICE`](worker-api/artifact-deploy/NOTICE).
The wholly original children, infant, neutral unknown-age figure, props and
markers in `assets/life-view-original.png` are project work under Apache-2.0.
The [asset registry](web/assets/README.md) records exact deployed paths,
selected rectangles, hashes and modification lineage. No font files or
unselected art packs are distributed; attribution does not imply endorsement.

The portrait atlas adapts **Dezra's Dragons**' [Character portrait kit](https://opengameart.org/content/character-portrait-kit).
The creator requires credit to **Dezra's Dragons** and a link to the
[OpenGameArt profile](https://opengameart.org/users/dezrasdragons). This project
selects [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/), including its
[full legal terms and disclaimer](web/assets/licenses/CC-BY-4.0.txt); the source's
other offered licenses are not selected. The adapted cells crop and assemble
female/male torso/head components, remove opaque gray ground, paint modern
clothing, map skin/hair to stable ID-bound natural palettes and add elder facial
lines and modern spectacles. These adaptations remain CC-BY 4.0, not CC0 or
the project's code license. The 264 hand-drawn baby/child/neutral/unknown-age cells
and original frame rails are Apache-2.0 project work; no kit pixels are copied into
those original cells. [Exact crops, drawing commands, palettes and cell hashes](web/assets/portrait-pool-provenance.json),
[source attribution notice](web/assets/licenses/character-portrait-kit-NOTICE.txt)
and the existing distribution NOTICE retain provenance. `/credits.html` supplies
accessible source, creator-profile, license and modification records. Attribution
implies no endorsement or additional downstream restrictions. Author-approved
local art expansion does not authorize publication.

<details>
<summary>Web app (<code>web/</code>) and eval probe (<code>eval/probe/</code>) dependencies (<code>pnpm-lock.yaml</code>)</summary>

### Web app (`web/`) dependencies

Resolved versions are from the committed `web/pnpm-lock.yaml`; licenses are the SPDX identifiers on the npm registry. All ten are dev dependencies. Transitive packages whose code reaches the Deploy_Directory are added from the build report in task 4; so far only `svelte` is bundled (`web/.bundle-report.json`), so `wrangler` is a dev/deploy tool and is not part of `web/dist`.

| Name | Version | License | Used for |
|---|---|---|---|
| [`svelte`](https://www.npmjs.com/package/svelte) | 5.57.3 | MIT | Main_Thread UI framework; the only direct dependency whose runtime code is bundled into `web/dist` |
| [`vite`](https://www.npmjs.com/package/vite) | 8.3.5 | MIT | Dev server and the Web_Build bundler |
| [`@sveltejs/vite-plugin-svelte`](https://www.npmjs.com/package/@sveltejs/vite-plugin-svelte) | 7.3.1 | MIT | Compiles `.svelte` files under Vite (build-time only) |
| [`svelte-check`](https://www.npmjs.com/package/svelte-check) | 4.7.8 | MIT | Type_Check of `.svelte` and `.ts` files (dev/gate only) |
| [`typescript`](https://www.npmjs.com/package/typescript) | 6.0.3 | Apache-2.0 | `tsc` type check and the peer compiler for `svelte-check` (dev/gate only); pinned to 6.x because `svelte-check` 4.7.8 does not accept TypeScript 7 |
| [`@types/node`](https://www.npmjs.com/package/@types/node) | 26.6.6 | MIT | Node type declarations for scripts, configs and tests (dev/gate only) |
| [`@playwright/test`](https://www.npmjs.com/package/@playwright/test) | 1.64.1 | Apache-2.0 | Browser Smoke_Test driver using the system Chrome (dev/gate only; no browser download) |
| [`fast-check`](https://www.npmjs.com/package/fast-check) | 4.10.2 | MIT | Property-based testing in the web Unit_Tests (dev/test only) |
| [`wrangler`](https://www.npmjs.com/package/wrangler) | 4.157.0 | MIT OR Apache-2.0 | Deploy `web/dist` to Cloudflare Workers Static Assets (dev/deploy only). NOT bundled into `web/dist`; the Deploy_Workflow runs `pnpm exec wrangler deploy` from `web/` |
| [`yaml`](https://www.npmjs.com/package/yaml) | 2.8.1 | ISC | Structured source-lock selection and Artifact_Check validation (checker/dev only); not an application runtime dependency or a public deploy root |

The exact YAML [official tarball](https://registry.npmjs.org/yaml/-/yaml-2.8.1.tgz) was verified against `sha512-lcYcMxX2PO9XMGvAJkJ3OsNMw+/7FKes7/hgerGUYWIoWu5j/+YQqcZr5JnPZWzOsEBgMbSbiSTn/dv/69Mkpw==`. Its [manifest](https://registry.npmjs.org/yaml/2.8.1) and packaged [ISC license](https://github.com/eemeli/yaml/blob/1dc3c3ba06971613d0bcb772da4711ca25343dac/LICENSE) were inspected: built-in TypeScript types, Node >=14.6, no runtime dependencies and no install/preinstall/postinstall/prepare lifecycle script.



### Probe_Runner (`eval/probe/`) dependencies

Resolved versions are from the committed `eval/probe/pnpm-lock.yaml`; licenses are the SPDX identifiers on the npm registry. TypeScript, `@types/node`, `fast-check`, Vite and Playwright are dev dependencies pinned to the same versions as `web/`. The in-browser runtimes are used only by the Probe_Page and its adapters; none of these packages is in `web/`. Playwright drives the system Chrome and downloads no browser (`PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1`).

| Name | Version | License | Used for |
|---|---|---|---|
| [`typescript`](https://www.npmjs.com/package/typescript) | 6.0.3 | Apache-2.0 | `tsc` type check of the Probe_Runner (dev/gate only) |
| [`@types/node`](https://www.npmjs.com/package/@types/node) | 26.6.6 | MIT | Node type declarations for the Probe_Runner and its tests (dev/gate only) |
| [`fast-check`](https://www.npmjs.com/package/fast-check) | 4.10.2 | MIT | Property-based testing in the Probe_Runner unit tests (dev/test only) |
| [`@mlc-ai/web-llm`](https://www.npmjs.com/package/@mlc-ai/web-llm) | 0.2.87 | Apache-2.0 | WebLLM in-browser runtime for the Probe_Page |
| [`@huggingface/transformers`](https://www.npmjs.com/package/@huggingface/transformers) | 4.3.2 | Apache-2.0 | transformers.js in-browser runtime for the Probe_Page |
| [`@huggingface/transformers-structured-output`](https://www.npmjs.com/package/@huggingface/transformers-structured-output) | 4.3.2 | Apache-2.0 | Constrained (structured) generation for transformers.js (no dependencies) |
| [`vite`](https://www.npmjs.com/package/vite) | 8.3.5 | MIT | Builds and serves the Probe_Page (dev only) |
| [`@playwright/test`](https://www.npmjs.com/package/@playwright/test) | 1.64.1 | Apache-2.0 | Browser driver on the system Chrome (dev only) |

Transitive packages that matter for the Probe_Page or carry a non-permissive license (versions from `eval/probe/pnpm-lock.yaml`; licenses read from the installed `package.json` files on Linux x64, where 66 packages are installed in total; all of the rest are MIT, ISC, BSD-3-Clause, Apache-2.0 or `MIT OR CC0-1.0`). None of these is in `web/` or in `web/dist`:

| Name | Version | License | Used for |
|---|---|---|---|
| `onnxruntime-web` | 1.31.0-dev.20260914-8d85527a0 | MIT | Transitive (`@huggingface/transformers`): the ONNX Runtime Web build that runs the transformers.js models in the Probe_Page |
| `onnxruntime-common` | 1.31.0-dev.20260911-2a43ec07e and 1.30.0 | MIT | Transitive (`onnxruntime-web`, `onnxruntime-node`) |
| `onnxruntime-node` | 1.30.0 | MIT | Transitive (`@huggingface/transformers`): declared by transformers.js for Node; not loaded in the browser page |
| `@huggingface/jinja` | 0.5.11 | MIT | Transitive (`@huggingface/transformers`): chat-template rendering |
| `@huggingface/tokenizers` | 0.2.0 | Apache-2.0 | Transitive (`@huggingface/transformers`): tokenizers |
| `sharp` | 0.35.5 | Apache-2.0 | Transitive (`@huggingface/transformers`): Node image processing; not used by the probe |
| `@img/sharp-libvips-linux-x64` | 1.3.4 | LGPL-3.0-or-later | Transitive (`sharp`): prebuilt native library for Linux x64, installed by pnpm for this platform only; dev machine only, never linked into or served with any build output |
| `protobufjs` (and its `@protobufjs/*` helpers), `flatbuffers`, `long`, `guid-typescript`, `platform` | 7.6.6 (BSD-3-Clause), 25.9.23 (Apache-2.0), 5.3.2 (Apache-2.0), 1.0.9 (ISC), 1.3.6 (MIT) | as listed | Transitive (`onnxruntime-web`): protobuf and flatbuffer parsing, 64-bit integers, GUIDs |
| `loglevel` | 1.9.2 | MIT | Transitive (`@mlc-ai/web-llm`): logging |
| `lightningcss` (and `lightningcss-linux-x64-gnu`) | 1.33.0 | MPL-2.0 | Transitive (`vite`, in both `web/` and `eval/probe/`): CSS tooling at build time only; not modified, not bundled |

Development tools (not linked into any build output): `wasm-bindgen-cli` 0.2.130 (MIT OR Apache-2.0), Node.js 26.7.0 (MIT) and `pnpm` 10.33.1 (MIT), all pinned in `mise.toml`.

</details>

## License

Code is licensed under the [Apache License 2.0](LICENSE). The license does not grant rights to the project name (see section 6 of the license).
