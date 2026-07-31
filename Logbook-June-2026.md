# Logbook — June 2026

> **Week of Monday 15th** — Kicks off epic [#10][i10], the WASM cross-compilation
> effort: audits every direct library dependency for wasm32-wasi portability and
> clears the first blocker by swapping `memory` for the `ram` fork under
> `arch(wasm32)`.

## Sunday 21st

### WASM cross-compile epic (PV)

Issue: [#10][i10]

- Merged [A1: document WASM dependency portability #17][17] — adds the dependency portability audit and `docs/architecture/wasm-portability.md`
- Closed [#11][i11] — A1 — WASM dependency portability audit
- Merged [A2: use ram for wasm32 bytearray support #18][18] — swaps `memory` for `ram` under `arch(wasm32)` to unblock `ByteArrayAccess`
- Closed [#12][i12] — A2 — memory → ram under arch(wasm32)

> **Week of Monday 22nd** — Closes out epic [#10][i10] in a single day: adds the
> wasm cabal project, an `int-cast` workaround, a smoke executable, and CI gating,
> then trims test-only dependencies out of the main library. Immediately pivots
> into epic [#25][i25] — a stdin/stdout coin-selection contract, a
> PureScript/Halogen SPA running the wasm binary in-browser, GitHub Pages
> deployment, and a public announcement — landing all five children by Tuesday.
> The week closes with CI migrating onto the CF ARC self-hosted
> `nix-enabled-runners` fleet, and two follow-on epics scoped for next month:
> typed JS/Rust bindings ([#38][i38]) and a feasibility spike ([#39][i39]).

## Monday 22nd

### WASM cross-compile epic (PV)

Issue: [#10][i10]

- Merged [A3: add cabal-wasm.project #19][19] — pins a patched `ram` fork for wasm32-wasi builds
- Closed [#13][i13] — A3 — cabal-wasm.project
- Merged [A3b: port int-cast for wasm32-wasi #21][21] — works around `int-cast`'s `HTYPE_SIG_ATOMIC_T` via a project-only ghc-options flag
- Closed [#20][i20] — A3b — port int-cast for wasm32-wasi (HTYPE_SIG_ATOMIC_T)
- Merged [A4: WASM smoke executable #22][22] — adds a deterministic `coin-select-smoke` executable with byte-identical native/wasm output
- Closed [#14][i14] — A4 — WASM smoke executable
- Merged [A5: gate wasm smoke in CI #23][23] — adds a `wasm` CI job building and running the smoke under wasmtime
- Closed [#15][i15] — A5 — CI: wasm build + wasmtime smoke
- Merged [A-trim: move generator test helpers into sublibrary #24][24] — moves test/law helpers into a `gens` sublibrary, drops hspec/QuickCheck from the main library
- Closed [#16][i16] — A-trim — move .Gen/Test.Laws into an internal sublibrary
- Closed [#10][i10] — Epic: cross-compile cardano-coin-selection to wasm32-wasi

### Browser wasm coin selection epic (PV)

Issue: [#25][i25]

- Merged [S1: add text stdin coin selection executable #32][32] — lean text stdin/stdout contract for the SPA boundary
- Closed [#27][i27] — S1 — JSON/stdin selection executable (native + wasm)
- Merged [S2: scaffold PureScript SPA with wasm loader #33][33] — PureScript/Halogen scaffold embedding `coin-select.wasm`
- Closed [#28][i28] — S2 — SPA scaffold + wasm loader
- Merged [S3: SPA interactive UI #34][34] — editable UTxO pool, preset scenarios, selection highlighting
- Closed [#29][i29] — S3 — SPA interactive UI

## Tuesday 23rd

### Browser wasm coin selection epic (PV)

Issue: [#25][i25]

- Merged [S4: Pages deploy + CI for the SPA #35][35] — deploys the SPA under GitHub Pages `/demo/`, adds a web CI job
- Closed [#30][i30] — S4 — Pages deploy + CI for the SPA
- Merged [docs: add browser run instructions #36][36] — README/MkDocs instructions for running the hosted demo
- Closed [#26][i26] — R1 — tagged release + coin-select-smoke.wasm asset
- Merged [docs: announce browser wasm coin selection #37][37] — publishes `docs/browser-wasm.md` and an announcement draft
- Closed [#31][i31] — A1 — announcement writeup
- Closed [#25][i25] — Epic: advertise wasm coin-selection — browser SPA + release + announcement

## Friday 26th

### CI infrastructure (PV)

- Merged [ci: migrate to nix-enabled-runners #40][40] — points CI at the CF ARC self-hosted `nix-enabled-runners` fleet

[17]: https://github.com/cardano-foundation/cardano-coin-selection/pull/17
[18]: https://github.com/cardano-foundation/cardano-coin-selection/pull/18
[19]: https://github.com/cardano-foundation/cardano-coin-selection/pull/19
[21]: https://github.com/cardano-foundation/cardano-coin-selection/pull/21
[22]: https://github.com/cardano-foundation/cardano-coin-selection/pull/22
[23]: https://github.com/cardano-foundation/cardano-coin-selection/pull/23
[24]: https://github.com/cardano-foundation/cardano-coin-selection/pull/24
[32]: https://github.com/cardano-foundation/cardano-coin-selection/pull/32
[33]: https://github.com/cardano-foundation/cardano-coin-selection/pull/33
[34]: https://github.com/cardano-foundation/cardano-coin-selection/pull/34
[35]: https://github.com/cardano-foundation/cardano-coin-selection/pull/35
[36]: https://github.com/cardano-foundation/cardano-coin-selection/pull/36
[37]: https://github.com/cardano-foundation/cardano-coin-selection/pull/37
[40]: https://github.com/cardano-foundation/cardano-coin-selection/pull/40
[i10]: https://github.com/cardano-foundation/cardano-coin-selection/issues/10
[i11]: https://github.com/cardano-foundation/cardano-coin-selection/issues/11
[i12]: https://github.com/cardano-foundation/cardano-coin-selection/issues/12
[i13]: https://github.com/cardano-foundation/cardano-coin-selection/issues/13
[i14]: https://github.com/cardano-foundation/cardano-coin-selection/issues/14
[i15]: https://github.com/cardano-foundation/cardano-coin-selection/issues/15
[i16]: https://github.com/cardano-foundation/cardano-coin-selection/issues/16
[i20]: https://github.com/cardano-foundation/cardano-coin-selection/issues/20
[i25]: https://github.com/cardano-foundation/cardano-coin-selection/issues/25
[i26]: https://github.com/cardano-foundation/cardano-coin-selection/issues/26
[i27]: https://github.com/cardano-foundation/cardano-coin-selection/issues/27
[i28]: https://github.com/cardano-foundation/cardano-coin-selection/issues/28
[i29]: https://github.com/cardano-foundation/cardano-coin-selection/issues/29
[i30]: https://github.com/cardano-foundation/cardano-coin-selection/issues/30
[i31]: https://github.com/cardano-foundation/cardano-coin-selection/issues/31
[i38]: https://github.com/cardano-foundation/cardano-coin-selection/issues/38
[i39]: https://github.com/cardano-foundation/cardano-coin-selection/issues/39
