# Contribution Report

Generated: 2026-12-26  |  Data since: 2025-07-01

## Summary

### Q4 2026 (Oct–Dec 2026)

| Repo | PRs opened | PRs merged | Issues opened | Issues closed |
|------|----------:|----------:|-------------:|-------------:|
| AeneasVerif/aeneas | 24 | 18 | 9 | 2 |
| AeneasVerif/charon | 1 | 1 | 3 | 2 |
| verus-lang/verus | 11 | 11 | 12 | 9 |
| **Total** | **36** | **30** | **24** | **13** |

### Q3 2026 (Jul–Sep 2026)

| Repo | PRs opened | PRs merged | Issues opened | Issues closed |
|------|----------:|----------:|-------------:|-------------:|
| AeneasVerif/aeneas | 24 | 13 | 10 | 4 |
| AeneasVerif/charon | 1 | 0 | 4 | 4 |
| verus-lang/verus | 27 | 27 | 10 | 9 |
| leanprover-community/mathlib4 | 2 | 1 | 0 | 0 |
| **Total** | **54** | **41** | **24** | **17** |

### Q2 2026 (Apr–Jun 2026)

| Repo | PRs opened | PRs merged | Issues opened | Issues closed |
|------|----------:|----------:|-------------:|-------------:|
| AeneasVerif/aeneas | 20 | 15 | 12 | 6 |
| AeneasVerif/charon | 3 | 3 | 3 | 3 |
| leanprover/cslib | 2 | 0 | 0 | 0 |
| verus-lang/verus | 14 | 13 | 2 | 2 |
| **Total** | **39** | **31** | **17** | **11** |

### Q1 2026 (Jan–Mar 2026)

| Repo | PRs opened | PRs merged | Issues opened | Issues closed |
|------|----------:|----------:|-------------:|-------------:|
| AeneasVerif/aeneas | 9 | 8 | 8 | 8 |
| AeneasVerif/charon | 0 | 0 | 3 | 3 |
| verus-lang/verus | 21 | 18 | 12 | 10 |
| leanprover-community/mathlib4 | 3 | 3 | 1 | 1 |
| **Total** | **33** | **29** | **24** | **22** |

### Q4 2025 (Oct–Dec 2025)

| Repo | PRs opened | PRs merged | Issues opened | Issues closed |
|------|----------:|----------:|-------------:|-------------:|
| AeneasVerif/aeneas | 0 | 0 | 2 | 2 |
| AeneasVerif/charon | 0 | 0 | 2 | 2 |
| verus-lang/verus | 4 | 4 | 0 | 0 |
| **Total** | **4** | **4** | **4** | **4** |

## Q4 2026 (Oct–Dec 2026)

### AeneasVerif/aeneas

PRs: **24 opened** · 18 merged · 1 closed  |  Issues: **9 opened** · 2 closed

**Pull requests:**

- [#1595 bump toolchain to v4.36.0](https://github.com/AeneasVerif/aeneas/pull/1595) — mpenciak — merged
- [#1567 Add doc for std lib models](https://github.com/AeneasVerif/aeneas/pull/1567) — oliver-butterley — merged
- [#1547 Update to leanprover/lean4 v4.36.0 rc2](https://github.com/AeneasVerif/aeneas/pull/1547) — oliver-butterley — merged
- [#1495 Cache in ci for lean builds](https://github.com/AeneasVerif/aeneas/pull/1495) — oliver-butterley — merged
- [#1489 Change `get_target` from axiom to opaque](https://github.com/AeneasVerif/aeneas/pull/1489) — oliver-butterley — merged
- [#1488 Improve performance of Lean scripts used in CI](https://github.com/AeneasVerif/aeneas/pull/1488) — oliver-butterley — merged
- [#1487 Add a model of `Vec::is_empty`](https://github.com/AeneasVerif/aeneas/pull/1487) — oliver-butterley — merged
- [#1486 Add a model of `IntoIterator for &mut [T; N]`](https://github.com/AeneasVerif/aeneas/pull/1486) — oliver-butterley — merged
- [#1485 Add a model of `core::array::from_fn`](https://github.com/AeneasVerif/aeneas/pull/1485) — oliver-butterley — merged
- [#1484 Add a model of `Result::map`](https://github.com/AeneasVerif/aeneas/pull/1484) — oliver-butterley — merged
- [#1483 Add a model of `div_ceil`](https://github.com/AeneasVerif/aeneas/pull/1483) — oliver-butterley — merged
- [#1482 Add a model of the blanket `impl Borrow<T> for T`](https://github.com/AeneasVerif/aeneas/pull/1482) — oliver-butterley — merged
- [#1476 Lean CI: fail on warnings](https://github.com/AeneasVerif/aeneas/pull/1476) — oliver-butterley — merged
- [#1475 Change `core.fmt.Formatter` to `opaque`](https://github.com/AeneasVerif/aeneas/pull/1475) — oliver-butterley — merged
- [#1449 Update Charon + fix error message](https://github.com/AeneasVerif/aeneas/pull/1449) — mpenciak — merged
- [#1416 Add @[expose] to `toStr`](https://github.com/AeneasVerif/aeneas/pull/1416) — oliver-butterley — merged
- [#1402 Replace #assert with #guard](https://github.com/AeneasVerif/aeneas/pull/1402) — oliver-butterley — merged
- [#1401 Remove duplicate of `core` in 3 identifiers](https://github.com/AeneasVerif/aeneas/pull/1401) — oliver-butterley — merged
- [#1568 Modularize the file layout of the extraction](https://github.com/AeneasVerif/aeneas/pull/1568) — mpenciak — open
- [#1565 Multi crate translation](https://github.com/AeneasVerif/aeneas/pull/1565) — oliver-butterley — open
- [#1564 Update emit json](https://github.com/AeneasVerif/aeneas/pull/1564) — oliver-butterley — open
- [#1563 Allows `step` to prove preconditions which are specifications](https://github.com/AeneasVerif/aeneas/pull/1563) — oliver-butterley — open
- [#1555 AeneasSpec (hacky ideas)](https://github.com/AeneasVerif/aeneas/pull/1555) — oliver-butterley — open
- [#1561 multi crate draft](https://github.com/AeneasVerif/aeneas/pull/1561) — oliver-butterley — closed

**Issues:**

- [#1566 Feature request: Preserve the length of `&mut [T]` arguments in extracted trait methods and opaque functions](https://github.com/AeneasVerif/aeneas/issues/1566) — astefano — open
- [#1560 Feature request: Clickable hyperlinks in translations](https://github.com/AeneasVerif/aeneas/issues/1560) — mkovaxx — open
- [#1463 Bug: Uncaught `Invalid_argument "Can't get the list of fields of this adt"` when code builds a variant of an opaque enum](https://github.com/AeneasVerif/aeneas/issues/1463) — astefano — open
- [#1462 Bug: `There should be no bottoms in the value` on `if true { panic!() }`](https://github.com/AeneasVerif/aeneas/issues/1462) — astefano — open
- [#1459 Bug: Internal error in `simplify_loop_output_conts` when code after a loop reads one field of a tuple loop variable](https://github.com/AeneasVerif/aeneas/issues/1459) — astefano — open
- [#1458 Bug: Lean backend: references to crate-level items lose the crate prefix and can resolve to a same-named definition in a module](https://github.com/AeneasVerif/aeneas/issues/1458) — astefano — open
- [#1450 Bug: `[CONST; N]` repeat of a non-`Copy` type](https://github.com/AeneasVerif/aeneas/issues/1450) — oliver-butterley — open
- [#1461 Feature request: support no-retag copies of `&mut` places from elaborated and optimized MIR (the default for dependency crates)](https://github.com/AeneasVerif/aeneas/issues/1461) — astefano — closed
- [#1415 Bug: toStr needs @[expose]](https://github.com/AeneasVerif/aeneas/issues/1415) — oliver-butterley — closed

### AeneasVerif/charon

PRs: **1 opened** · 1 merged · 0 closed  |  Issues: **3 opened** · 2 closed

**Pull requests:**

- [#1534 fix: Point `generated_from_span` at the generating macro](https://github.com/AeneasVerif/charon/pull/1534) — mpenciak — merged

**Issues:**

- [#1505 Feature request: Export the crate root in the LLBC output](https://github.com/AeneasVerif/charon/issues/1505) — mpenciak — open
- [#1730 Bug: Missing lifetime argument when referencing a promoted constant inside a closure](https://github.com/AeneasVerif/charon/issues/1730) — mkovaxx — closed
- [#1538 Bug: `--preset=aeneas --monomorphize` skips the check that rejects `--monomorphize` with `--index-to-function-calls`](https://github.com/AeneasVerif/charon/issues/1538) — astefano — closed

### verus-lang/verus

PRs: **11 opened** · 11 merged · 0 closed  |  Issues: **12 opened** · 9 closed

**Pull requests:**

- [#3350 [CI] feat: optimize release archive size](https://github.com/verus-lang/verus/pull/3350) — mkovaxx — merged
- [#3348 [ci] fix: add MacOS allow gatekeeper script to release archives](https://github.com/verus-lang/verus/pull/3348) — mkovaxx — merged
- [#3346 [makefile] fix: make `build-vstd` depend on `install`](https://github.com/verus-lang/verus/pull/3346) — mkovaxx — merged
- [#3294 [rust_verify] fix: ensure emitted dep-info is correct](https://github.com/verus-lang/verus/pull/3294) — mkovaxx — merged
- [#3289 [rust_verify] fix: add Verus version to `rust_verify -vV` output](https://github.com/verus-lang/verus/pull/3289) — mkovaxx — merged
- [#3281 [cargo-verus] feat: add Verus version to Cargo metadata hash](https://github.com/verus-lang/verus/pull/3281) — mkovaxx — merged
- [#3237 Revert "[verus] refactor: depend on `rust_verify` explicitly"](https://github.com/verus-lang/verus/pull/3237) — mkovaxx — merged
- [#3206 [verus] refactor: depend on `rust_verify` explicitly](https://github.com/verus-lang/verus/pull/3206) — mkovaxx — merged
- [#3129 vstd: add u128 instances of the shift and mask lemmas in bits.rs](https://github.com/verus-lang/verus/pull/3129) — astefano — merged
- [#3122 [verus] fix: `verus --version` no longer needs local `vstd`](https://github.com/verus-lang/verus/pull/3122) — mkovaxx — merged
- [#3105 [vargo] feat: deprecate Vargo](https://github.com/verus-lang/verus/pull/3105) — mkovaxx — merged

**Issues:**

- [#3347 [makefile] feat: add `test-*` tasks](https://github.com/verus-lang/verus/issues/3347) — mkovaxx — open
- [#3280 [ci] refactor: use `cargo make` tasks in workflows](https://github.com/verus-lang/verus/issues/3280) — mkovaxx — open
- [#3120 `[x; N]` for a `#[derive(Copy)]` struct fails to verify depending on item order; the struct's `Copy` trait-bound fact is asserted only after the function's query](https://github.com/verus-lang/verus/issues/3120) — astefano — open
- [#3349 [ci] feat: optimize release archive contents](https://github.com/verus-lang/verus/issues/3349) — mkovaxx — closed
- [#3291 [cargo-verus] feat: revise `trusted_crates` in a workspace](https://github.com/verus-lang/verus/issues/3291) — mkovaxx — closed
- [#3290 [rust_verify] fix: correct dep-info emitted by `rust_verify`](https://github.com/verus-lang/verus/issues/3290) — mkovaxx — closed
- [#3288 [rust_verify] fix: include Verus version in `rust_verify -vV` output](https://github.com/verus-lang/verus/issues/3288) — mkovaxx — closed
- [#3287 [cargo-verus] fix: include Verus version in Cargo's metadata hash](https://github.com/verus-lang/verus/issues/3287) — mkovaxx — closed
- [#3283 [cargo-verus] fix: increase robustness of build caching](https://github.com/verus-lang/verus/issues/3283) — mkovaxx — closed
- [#3130 vstd: bits.rs has no u128 instances of lemma_shl_is_mul and related lemmas](https://github.com/verus-lang/verus/issues/3130) — astefano — closed
- [#3121 [verus] bug: `verus --version` fails without `vstd` etc.](https://github.com/verus-lang/verus/issues/3121) — mkovaxx — closed
- [#3061 Reference operands can select the wrong operator impl or cause `codegen_select_candidate failed`](https://github.com/verus-lang/verus/issues/3061) — astefano — closed

## Q3 2026 (Jul–Sep 2026)

### AeneasVerif/aeneas

PRs: **24 opened** · 13 merged · 2 closed  |  Issues: **10 opened** · 4 closed

**Pull requests:**

- [#1318 Regenerate `LeanKeywords.ml`](https://github.com/AeneasVerif/aeneas/pull/1318) — oliver-butterley — merged
- [#1317 Disable style linters in generated files](https://github.com/AeneasVerif/aeneas/pull/1317) — oliver-butterley — merged
- [#1315 regenerate ExtractBuiltinLean.ml](https://github.com/AeneasVerif/aeneas/pull/1315) — mpenciak — merged
- [#1305 Add CI to confirm ExtractBuiltinLean.ml and LeanKeywords.ml are current](https://github.com/AeneasVerif/aeneas/pull/1305) — oliver-butterley — merged
- [#1299 Add ci check for  `tests/lean/lakefile.lean`](https://github.com/AeneasVerif/aeneas/pull/1299) — oliver-butterley — merged
- [#1296 Add regression test for Region ID fix](https://github.com/AeneasVerif/aeneas/pull/1296) — mpenciak — merged
- [#1294 Correctly choose `num_domains` for parallel work](https://github.com/AeneasVerif/aeneas/pull/1294) — oliver-butterley — merged
- [#1268 doc: add docstring to #decompose command](https://github.com/AeneasVerif/aeneas/pull/1268) — mpenciak — merged
- [#1263 Fix sort order in tests/lean/script.sh](https://github.com/AeneasVerif/aeneas/pull/1263) — oliver-butterley — merged
- [#1254 Fix a bug with the namespacing of external items for the emit-json feature](https://github.com/AeneasVerif/aeneas/pull/1254) — oliver-butterley — merged
- [#1230  Migrate Aeneas to the Lean module system](https://github.com/AeneasVerif/aeneas/pull/1230) — oliver-butterley — merged
- [#1220 add test: for over vec of slices](https://github.com/AeneasVerif/aeneas/pull/1220) — oliver-butterley — merged
- [#1203 Add issue templates](https://github.com/AeneasVerif/aeneas/pull/1203) — oliver-butterley — merged
- [#1325 add an `lake exe summarize` command](https://github.com/AeneasVerif/aeneas/pull/1325) — mpenciak — open
- [#1314 Fix translation of iterators over arrays .](https://github.com/AeneasVerif/aeneas/pull/1314) — mpenciak — open
- [#1270 Trait inst notation](https://github.com/AeneasVerif/aeneas/pull/1270) — mpenciak — open
- [#1269 Go-to-Rust-Def](https://github.com/AeneasVerif/aeneas/pull/1269) — mpenciak — open
- [#1262 Add instances so `plausible` (property based testing) works with Aeneas objects](https://github.com/AeneasVerif/aeneas/pull/1262) — oliver-butterley — open
- [#1255 Add lsp info for impl_def](https://github.com/AeneasVerif/aeneas/pull/1255) — oliver-butterley — open
- [#1237 add api for slice/vec/array](https://github.com/AeneasVerif/aeneas/pull/1237) — oliver-butterley — open
- [#1236 add `spec_refl`](https://github.com/AeneasVerif/aeneas/pull/1236) — oliver-butterley — open
- [#1224 Minimize the generic parameters of globals/constants](https://github.com/AeneasVerif/aeneas/pull/1224) — oliver-butterley — open
- [#1313 Add prepass to keep track of lifetime argument in function signature](https://github.com/AeneasVerif/aeneas/pull/1313) — mpenciak — closed
- [#1185 feat: Multi-file extraction.](https://github.com/AeneasVerif/aeneas/pull/1185) — mpenciak — closed

**Issues:**

- [#1247 Bug:  `impl_def` does not register declaration ranges, so generated trait instances are invisible to go-to-definition and to environment-walking tools](https://github.com/AeneasVerif/aeneas/issues/1247) — astefano — open
- [#1223 Bug: join of loan values at a control-flow merge is not sufficiently precise](https://github.com/AeneasVerif/aeneas/issues/1223) — oliver-butterley — open
- [#1222 Bug: `Iterator::try_for_each` causes Aeneas to abort with "Internal error"](https://github.com/AeneasVerif/aeneas/issues/1222) — oliver-butterley — open
- [#1195 Bug: Aeneas has hard crash related to certain GATs](https://github.com/AeneasVerif/aeneas/issues/1195) — oliver-butterley — open
- [#1193 Bug: trait method of a reference-parameterized trait passed to `.map` is "Unimplemented"](https://github.com/AeneasVerif/aeneas/issues/1193) — oliver-butterley — open
- [#1192 Bug: second loop zipping two mutable slice iterators](https://github.com/AeneasVerif/aeneas/issues/1192) — oliver-butterley — open
- [#1332 Bug: Missing several per-platform build artifacts in recent releases](https://github.com/AeneasVerif/aeneas/issues/1332) — oliver-butterley — closed
- [#1248 Bug: `translation.json` `lean_name` for opaque functions carries the crate namespace prefix, but the emitted declaration in `FunsExternal_Template.lean` does not](https://github.com/AeneasVerif/aeneas/issues/1248) — astefano — closed
- [#1207 Bug: returning `impl Iterator + '_` whose closure derefs a captured reference: "Internal error"](https://github.com/AeneasVerif/aeneas/issues/1207) — oliver-butterley — closed
- [#1206 Bug: `for` loop with conditional `break` and code after it: "Could not match the contexts"](https://github.com/AeneasVerif/aeneas/issues/1206) — oliver-butterley — closed

### AeneasVerif/charon

PRs: **1 opened** · 0 merged · 1 closed  |  Issues: **4 opened** · 4 closed

**Pull requests:**

- [#1349 feat: generalize pre/postcondition attributes to associated functions](https://github.com/AeneasVerif/charon/pull/1349) — mkovaxx — closed

**Issues:**

- [#1403 Bug: Mismatched trait clause when using `--preset=aeneas --translate-all-methods`](https://github.com/AeneasVerif/charon/issues/1403) — oliver-butterley — closed
- [#1376 Bug: Closure types get erased lifetime arguments in function signatures](https://github.com/AeneasVerif/charon/issues/1376) — mpenciak — closed
- [#1348 Feature request: generalize pre/postcondition attributes](https://github.com/AeneasVerif/charon/issues/1348) — mkovaxx — closed
- [#1346 Bug: `iter_crate_with_span`/`map_crate_with_span` doesn't track the item environment for type decls](https://github.com/AeneasVerif/charon/issues/1346) — mpenciak — closed

### verus-lang/verus

PRs: **27 opened** · 27 merged · 0 closed  |  Issues: **10 opened** · 9 closed

**Pull requests:**

- [#2976 [cargo-verus] feat: `trusted_crates`](https://github.com/verus-lang/verus/pull/2976) — mkovaxx — merged
- [#2973 [cargo-verus] fix: unbreak toolchains tests](https://github.com/verus-lang/verus/pull/2973) — mkovaxx — merged
- [#2916 [cargo-verus-toolchains] feat: consolidate `external-deps.toml` and `consts.rs`](https://github.com/verus-lang/verus/pull/2916) — mkovaxx — merged
- [#2883 [cargo-verus] feat: `cargo verus fmt`](https://github.com/verus-lang/verus/pull/2883) — mkovaxx — merged
- [#2881 [CI] feat: Release and Verita flows use Cargo instead of Vargo](https://github.com/verus-lang/verus/pull/2881) — mkovaxx — merged
- [#2870 [cargo-verus] feat: `new` subcommand infers `vstd` version](https://github.com/verus-lang/verus/pull/2870) — mkovaxx — merged
- [#2848 Revert "[CI] feat: release flows and Verita use Cargo to build Verus"](https://github.com/verus-lang/verus/pull/2848) — mkovaxx — merged
- [#2847 [CI] feat: release flows and Verita use Cargo to build Verus](https://github.com/verus-lang/verus/pull/2847) — mkovaxx — merged
- [#2846 [toolchains] fix: remove testing manifest file](https://github.com/verus-lang/verus/pull/2846) — mkovaxx — merged
- [#2829 [CI] feat: the Release flow adds a new toolchain manifest](https://github.com/verus-lang/verus/pull/2829) — mkovaxx — merged
- [#2828 [cargo-verus] feat: partial verification needs `focus` mode](https://github.com/verus-lang/verus/pull/2828) — mkovaxx — merged
- [#2826 [rust_verify] fix: `rerun-if-changed` paths in `build.rs`](https://github.com/verus-lang/verus/pull/2826) — mkovaxx — merged
- [#2821 [cargo-verus] fix: silence the "nothing to verify" warning when building only `vstd`](https://github.com/verus-lang/verus/pull/2821) — mkovaxx — merged
- [#2807 docs: update `BUILD.md` with info on the Cargo-only build](https://github.com/verus-lang/verus/pull/2807) — mkovaxx — merged
- [#2804 [verus] feat: look for concrete components instead of `verus-root`](https://github.com/verus-lang/verus/pull/2804) — mkovaxx — merged
- [#2796 [CI] feat: `release.yml` performs a clean build](https://github.com/verus-lang/verus/pull/2796) — mkovaxx — merged
- [#2794 [cargo-verus] fix: mitigate known caching issue](https://github.com/verus-lang/verus/pull/2794) — mkovaxx — merged
- [#2793 [bump_crate_versions] refactor: ensure absolute paths](https://github.com/verus-lang/verus/pull/2793) — mkovaxx — merged
- [#2711 [cargo-verus-toolchains] refactor: expose versioning affordances](https://github.com/verus-lang/verus/pull/2711) — mkovaxx — merged
- [#2710 [cargo-verus] refactor: make `current_dir` input to `plan_execution` mandatory](https://github.com/verus-lang/verus/pull/2710) — mkovaxx — merged
- [#2706 [cargo-verus] feat: CLI lists the `--release` flag](https://github.com/verus-lang/verus/pull/2706) — mkovaxx — merged
- [#2686 build: use Cargo instead of Vargo](https://github.com/verus-lang/verus/pull/2686) — mkovaxx — merged
- [#2668 [toolchains] CI: create toolchain manifest in the Rolling Release flow](https://github.com/verus-lang/verus/pull/2668) — mkovaxx — merged
- [#2653 workspace: centralize deps](https://github.com/verus-lang/verus/pull/2653) — mkovaxx — merged
- [#2652 [CI] refactor: turn build logic into a reusable component](https://github.com/verus-lang/verus/pull/2652) — mkovaxx — merged
- [#2646 fix: pin version in cargo-verus vstd test](https://github.com/verus-lang/verus/pull/2646) — mkovaxx — merged
- [#2632 [cargo-verus] docs: improve instructions about migrating an existing project](https://github.com/verus-lang/verus/pull/2632) — mkovaxx — merged

**Issues:**

- [#2635 `cargo verus new` should detect running inside a workspace](https://github.com/verus-lang/verus/issues/2635) — mkovaxx — open
- [#2967 [cargo-verus] feat: trusted crates in `[package.metadata.verus]`](https://github.com/verus-lang/verus/issues/2967) — mkovaxx — closed
- [#2827 [cargo-verus] feat: restrict `--verify-module` & co. to `focus` mode](https://github.com/verus-lang/verus/issues/2827) — mkovaxx — closed
- [#2806 bug: `--verify-module` interferes with full `verus verify`](https://github.com/verus-lang/verus/issues/2806) — mkovaxx — closed
- [#2803 [verus] feat: check for components instead of `verus-root` to validate the installation](https://github.com/verus-lang/verus/issues/2803) — mkovaxx — closed
- [#2795 [CI] feat: the Release flow performs a clean build](https://github.com/verus-lang/verus/issues/2795) — mkovaxx — closed
- [#2764 [cargo-verus] feat: `cargo verus new` should use the auto-detected `vstd` version](https://github.com/verus-lang/verus/issues/2764) — mkovaxx — closed
- [#2759 [bump_crate_versions] refactor: canonicalize all paths in `main`](https://github.com/verus-lang/verus/issues/2759) — mkovaxx — closed
- [#2758 [cargo-verus] feat: `cargo verus fmt`](https://github.com/verus-lang/verus/issues/2758) — mkovaxx — closed
- [#2730 consolidate Z3 version tracking](https://github.com/verus-lang/verus/issues/2730) — mkovaxx — closed

### leanprover-community/mathlib4

PRs: **2 opened** · 1 merged · 1 closed  |  Issues: **0 opened** · 0 closed

**Pull requests:**

- [#41876 feat (Linter/Header): add config for custom copyright](https://github.com/leanprover-community/mathlib4/pull/41876) — oliver-butterley — merged
- [#41859 WIP: config option for expectedLicense](https://github.com/leanprover-community/mathlib4/pull/41859) — oliver-butterley — closed

## Q2 2026 (Apr–Jun 2026)

### AeneasVerif/aeneas

PRs: **20 opened** · 15 merged · 4 closed  |  Issues: **12 opened** · 6 closed

**Pull requests:**

- [#1169 Avoid reserved keywords being used as a bare name](https://github.com/AeneasVerif/aeneas/pull/1169) — oliver-butterley — merged
- [#1161 Update paths written to translate.json](https://github.com/AeneasVerif/aeneas/pull/1161) — oliver-butterley — merged
- [#1131 Fix `Iterator` extraction](https://github.com/AeneasVerif/aeneas/pull/1131) — mpenciak — merged
- [#1103 Add `public` in the list of Lean keywords](https://github.com/AeneasVerif/aeneas/pull/1103) — oliver-butterley — merged
- [#1058 feat: Improve postcondition naming](https://github.com/AeneasVerif/aeneas/pull/1058) — mpenciak — merged
- [#1054 fix: `step*?` trace generation in `inferPost`  branches](https://github.com/AeneasVerif/aeneas/pull/1054) — mpenciak — merged
- [#1047 fix: Correctly destructure fvars based off shape of binding in step call](https://github.com/AeneasVerif/aeneas/pull/1047) — mpenciak — merged
- [#1045 fix: allow unit binds](https://github.com/AeneasVerif/aeneas/pull/1045) — mpenciak — merged
- [#1019 fix: Correctly flag used and unused variables](https://github.com/AeneasVerif/aeneas/pull/1019) — mpenciak — merged
- [#1009 Emit translation.json](https://github.com/AeneasVerif/aeneas/pull/1009) — oliver-butterley — merged
- [#997 fix: synthesize mvars in last do elem](https://github.com/AeneasVerif/aeneas/pull/997) — mpenciak — merged
- [#983 Update to Lean v4.30.0-rc2](https://github.com/AeneasVerif/aeneas/pull/983) — oliver-butterley — merged
- [#982 Update to Lean v4.29.1](https://github.com/AeneasVerif/aeneas/pull/982) — oliver-butterley — merged
- [#963 fix: `do` elab regressions](https://github.com/AeneasVerif/aeneas/pull/963) — mpenciak — merged
- [#918 feat: New `do` Elaborator](https://github.com/AeneasVerif/aeneas/pull/918) — mpenciak — merged
- [#1142 Deduplication of identifiers arising from traits](https://github.com/AeneasVerif/aeneas/pull/1142) — oliver-butterley — open
- [#1128 De-duplicate parent trait names](https://github.com/AeneasVerif/aeneas/pull/1128) — mpenciak — closed
- [#1120 Deduplication of identifiers arising from traits](https://github.com/AeneasVerif/aeneas/pull/1120) — oliver-butterley — closed
- [#981 Add release tag workflow for Lean updates.](https://github.com/AeneasVerif/aeneas/pull/981) — oliver-butterley — closed
- [#947 WIP: add many models extending the Aeneas standard library coverage](https://github.com/AeneasVerif/aeneas/pull/947) — oliver-butterley — closed

**Issues:**

- [#1124 Feature request: use `Types.lean` only for items from the current crate, move defintions related to other crates to other files](https://github.com/AeneasVerif/aeneas/issues/1124) — oliver-butterley — open
- [#1123 Improve the namespacing in `Types.lean` and `Funs.lean` for structure and axiom from foreign crates](https://github.com/AeneasVerif/aeneas/issues/1123) — oliver-butterley — open
- [#1051 Duplicate name when two supertraits are the same trait](https://github.com/AeneasVerif/aeneas/issues/1051) — oliver-butterley — open
- [#1046 FnOnce problem: `call_once` return type is `Result (closure state)` instead of `Result Unit`](https://github.com/AeneasVerif/aeneas/issues/1046) — oliver-butterley — open
- [#1043 Iterator trait impl generates `map :=` and `collect :=` fields](https://github.com/AeneasVerif/aeneas/issues/1043) — oliver-butterley — open
- [#920 scalar `Eq` generates `=` (Prop) instead of `==` (Bool) in Lean backend](https://github.com/AeneasVerif/aeneas/issues/920) — oliver-butterley — open
- [#1163 Lean keywords used as function names aren't escaped](https://github.com/AeneasVerif/aeneas/issues/1163) — oliver-butterley — closed
- [#1160 translate.json contains machine specific paths](https://github.com/AeneasVerif/aeneas/issues/1160) — oliver-butterley — closed
- [#1044 Tuple field assignment with opaque function generates `()` instead of second return value in loop body](https://github.com/AeneasVerif/aeneas/issues/1044) — oliver-butterley — closed
- [#1022 Regression with new do elaborator](https://github.com/AeneasVerif/aeneas/issues/1022) — oliver-butterley — closed
- [#903 `Ord` instance for local type placed in Funs.lean but referenced from Types.lean](https://github.com/AeneasVerif/aeneas/issues/903) — oliver-butterley — closed
- [#902 circular dependency between Types and TypesExternal](https://github.com/AeneasVerif/aeneas/issues/902) — oliver-butterley — closed

### AeneasVerif/charon

PRs: **3 opened** · 3 merged · 0 closed  |  Issues: **3 opened** · 3 closed

**Pull requests:**

- [#1104 feat: refactor Charon.toml to use Cargo.toml and add support for start_from, hide_marker_traits](https://github.com/AeneasVerif/charon/pull/1104) — oliver-butterley — merged
- [#1103 docs: clarify opacity semantics in what_charon_translates.md](https://github.com/AeneasVerif/charon/pull/1103) — oliver-butterley — merged
- [#1080 Docs: update `what_charon_translates.md`](https://github.com/AeneasVerif/charon/pull/1080) — oliver-butterley — merged

**Issues:**

- [#1298 Feature request: normalized paths also when source file is created during build](https://github.com/AeneasVerif/charon/issues/1298) — oliver-butterley — closed
- [#1270 Unexpected behaviour concerning traits when using -start-from-pub. Is this really intended?](https://github.com/AeneasVerif/charon/issues/1270) — oliver-butterley — closed
- [#1079 Docs: add clarification to `what_charon_translates.md`](https://github.com/AeneasVerif/charon/issues/1079) — oliver-butterley — closed

### leanprover/cslib

PRs: **2 opened** · 0 merged · 2 closed  |  Issues: **0 opened** · 0 closed

**Pull requests:**

- [#473 feat(Protocols): Key exchange protocols and Diffie-Hellman](https://github.com/leanprover/cslib/pull/473) — ChristianoBraga — closed
- [#472 feat(Protocols): Sigma protocols and Schnorr identification](https://github.com/leanprover/cslib/pull/472) — ChristianoBraga — closed

### verus-lang/verus

PRs: **14 opened** · 13 merged · 1 closed  |  Issues: **2 opened** · 2 closed

**Pull requests:**

- [#2584 [cargo-verus] feat: check verus and vstd compatibility](https://github.com/verus-lang/verus/pull/2584) — mkovaxx — merged
- [#2550 [cargo-verus] feat: toolchains](https://github.com/verus-lang/verus/pull/2550) — mkovaxx — merged
- [#2509 [rust_verify] fix: skip codegen when `--compile` is not set](https://github.com/verus-lang/verus/pull/2509) — mkovaxx — merged
- [#2494 [cargo-verus] feat: support forwarding verbosity settings to Cargo and Verus](https://github.com/verus-lang/verus/pull/2494) — mkovaxx — merged
- [#2493 misc: add settings for the Zed editor](https://github.com/verus-lang/verus/pull/2493) — mkovaxx — merged
- [#2490 [rust_verify_test] feat: use a temp dir as `target` dir to isolate `cargo` test runs](https://github.com/verus-lang/verus/pull/2490) — mkovaxx — merged
- [#2489 [cargo-verus] test: confirm expected behavior around package aliases](https://github.com/verus-lang/verus/pull/2489) — mkovaxx — merged
- [#2383 [cargo-verus] refactor: remove `fake-cargo` and update all tests](https://github.com/verus-lang/verus/pull/2383) — mkovaxx — merged
- [#2355 docs: document the `custom_err` attribute](https://github.com/verus-lang/verus/pull/2355) — mkovaxx — merged
- [#2351 refactor: rename `proof_note_custom_err` to `custom_err` for brevity](https://github.com/verus-lang/verus/pull/2351) — mkovaxx — merged
- [#2333 refactor: remove `custom_err` and `custom_req_err` attribute support](https://github.com/verus-lang/verus/pull/2333) — mkovaxx — merged
- [#2332 [cargo-verus] refactor: prepare to retire `fake-cargo`](https://github.com/verus-lang/verus/pull/2332) — mkovaxx — merged
- [#2311 [state_machines_macros] test: confirm `custom_err` behavior](https://github.com/verus-lang/verus/pull/2311) — mkovaxx — merged
- [#2572 fix: make vargo fmt happy](https://github.com/verus-lang/verus/pull/2572) — mkovaxx — closed

**Issues:**

- [#2571 `vargo fmt` wants `break;` to be `break ;`](https://github.com/verus-lang/verus/issues/2571) — mkovaxx — closed
- [#2354 docs: document consolidated `custom_err` attribute](https://github.com/verus-lang/verus/issues/2354) — mkovaxx — closed

## Q1 2026 (Jan–Mar 2026)

### AeneasVerif/aeneas

PRs: **9 opened** · 8 merged · 1 closed  |  Issues: **8 opened** · 8 closed

**Pull requests:**

- [#884 feat: `-version` arg for aeneas](https://github.com/AeneasVerif/aeneas/pull/884) — oliver-butterley — merged
- [#883 docs: add landing/contents page and a few updates](https://github.com/AeneasVerif/aeneas/pull/883) — oliver-butterley — merged
- [#881 fix: switch to using our own version of `TryThis`](https://github.com/AeneasVerif/aeneas/pull/881) — mpenciak — merged
- [#837 feat: Tactic to infer post conditions](https://github.com/AeneasVerif/aeneas/pull/837) — mpenciak — merged
- [#823 Add immutable theorems for Array and Slice indexing.](https://github.com/AeneasVerif/aeneas/pull/823) — ChristianoBraga — merged
- [#808 feat: show Rust visibility in Lean docstrings](https://github.com/AeneasVerif/aeneas/pull/808) — oliver-butterley — merged
- [#795 Make comment before def a proper `/--` docstring](https://github.com/AeneasVerif/aeneas/pull/795) — oliver-butterley — merged
- [#780 fix: check head is Std.WP.spec within tryMatch](https://github.com/AeneasVerif/aeneas/pull/780) — oliver-butterley — merged
- [#885 chore: replace custom List.slice  with upstream List.extract](https://github.com/AeneasVerif/aeneas/pull/885) — oliver-butterley — closed

**Issues:**

- [#816 Bug: Wrapping shifts (`OWrap`) produce undefined `U64.shr` / `U64.shl` in Lean output](https://github.com/AeneasVerif/aeneas/issues/816) — oliver-butterley — closed
- [#815 Bug: incorrect return type for globals referencing fallible globals](https://github.com/AeneasVerif/aeneas/issues/815) — oliver-butterley — closed
- [#784 Default trait methods from foreign crates generate duplicate opaque axioms, one for each local type](https://github.com/AeneasVerif/aeneas/issues/784) — oliver-butterley — closed
- [#778 `progress` timeout after a spec with expensive postconditions](https://github.com/AeneasVerif/aeneas/issues/778) — oliver-butterley — closed
- [#776 Bug:  `-all-computable` flag has no effect](https://github.com/AeneasVerif/aeneas/issues/776) — oliver-butterley — closed
- [#769 Spurious Aeneas warning on opaque types without region parameters](https://github.com/AeneasVerif/aeneas/issues/769) — oliver-butterley — closed
- [#767 Bug: name clash bug when struct constructor is passed as a function pointer](https://github.com/AeneasVerif/aeneas/issues/767) — oliver-butterley — closed
- [#765 Bug: Aeneas extraction regression: "Region ids should not be visited directly"](https://github.com/AeneasVerif/aeneas/issues/765) — oliver-butterley — closed

### AeneasVerif/charon

PRs: **0 opened** · 0 merged · 0 closed  |  Issues: **3 opened** · 3 closed

**Issues:**

- [#1068 Bug: very long run time and many errors extracting `spqr::kdf`](https://github.com/AeneasVerif/charon/issues/1068) — oliver-butterley — closed
- [#1065 Bug: Exponential slowdown translating `generic-array` with typenum (blocks RustCrypto crates)](https://github.com/AeneasVerif/charon/issues/1065) — oliver-butterley — closed
- [#1041 Bug: `reconstruct_fallible_operations` fails to promote shifts assigned through dereferenced pointers](https://github.com/AeneasVerif/charon/issues/1041) — oliver-butterley — closed

### verus-lang/verus

PRs: **21 opened** · 18 merged · 3 closed  |  Issues: **12 opened** · 10 closed

**Pull requests:**

- [#2286 feat: `proof_note_custom_err` attribute](https://github.com/verus-lang/verus/pull/2286) — mkovaxx — merged
- [#2278 [cargo-verus] test: run in CI](https://github.com/verus-lang/verus/pull/2278) — mkovaxx — merged
- [#2277 [cargo-verus] feat: option to control Verus arg forwarding](https://github.com/verus-lang/verus/pull/2277) — mkovaxx — merged
- [#2271 [guide] docs: document proof_note attributes](https://github.com/verus-lang/verus/pull/2271) — mkovaxx — merged
- [#2268 refactor: replace `custom_req_err` and `custom_err` with `proof_note_custom_err`](https://github.com/verus-lang/verus/pull/2268) — mkovaxx — merged
- [#2246 [builtin_macros] fix: handle `default_ensures` with return value pattern](https://github.com/verus-lang/verus/pull/2246) — mkovaxx — merged
- [#2233 feat: streamline `proof_note` syntax on `assert`/`assume` statements](https://github.com/verus-lang/verus/pull/2233) — mkovaxx — merged
- [#2226 feat: streamline `proof_note` syntax on `requires`/`ensures` clauses](https://github.com/verus-lang/verus/pull/2226) — mkovaxx — merged
- [#2202 misc: auto-add @mkovaxx as reviewer on PRs touching cargo-verus](https://github.com/verus-lang/verus/pull/2202) — mkovaxx — merged
- [#2199 [rust_verify] feat: JSON output has proof notes failing under `--no-cheating`](https://github.com/verus-lang/verus/pull/2199) — mkovaxx — merged
- [#2196 [rust_verify] feat: JSON output has obligation proof notes](https://github.com/verus-lang/verus/pull/2196) — mkovaxx — merged
- [#2182 [rust_verify] feat: JSON output has failed obligations (`proof_note`)](https://github.com/verus-lang/verus/pull/2182) — mkovaxx — merged
- [#2167 [rust_verify] feat: `proof_note` labels](https://github.com/verus-lang/verus/pull/2167) — mkovaxx — merged
- [#2158 [rust_verify] feat: `#[proof_note("label")]` attribute](https://github.com/verus-lang/verus/pull/2158) — mkovaxx — merged
- [#2134 feat: complex return value patterns](https://github.com/verus-lang/verus/pull/2134) — mkovaxx — merged
- [#2133 fix: Singular download in CI](https://github.com/verus-lang/verus/pull/2133) — mkovaxx — merged
- [#2098 [verus_syn] fix: relax parens around braces constraint](https://github.com/verus-lang/verus/pull/2098) — mkovaxx — merged
- [#2071 [cargo-verus] test: cases to detect metadata ingestion issues](https://github.com/verus-lang/verus/pull/2071) — mkovaxx — merged
- [#2162 [vir] feat: `ExprX::AssertAssume` has an optional `proof_note`](https://github.com/verus-lang/verus/pull/2162) — mkovaxx — closed
- [#2161 [vir] feat: `ExprX::WithProofNote` to carry a `proof_note` label](https://github.com/verus-lang/verus/pull/2161) — mkovaxx — closed
- [#2136 TEST; DO NOT MERGE](https://github.com/verus-lang/verus/pull/2136) — mkovaxx — closed

**Issues:**

- [#2157 feat: mode to require `proof_note` labels](https://github.com/verus-lang/verus/issues/2157) — mkovaxx — open
- [#2156 feat: enforce uniqueness of `proof_note` labels](https://github.com/verus-lang/verus/issues/2156) — mkovaxx — open
- [#2181 fix: eliminate `proof_note` attribute syntax quirks](https://github.com/verus-lang/verus/issues/2181) — mkovaxx — closed
- [#2155 feat: change `--no-cheating` mode not to fail fast](https://github.com/verus-lang/verus/issues/2155) — mkovaxx — closed
- [#2154 feat: JSON output labels of failed obligations (`proof_note`)](https://github.com/verus-lang/verus/issues/2154) — mkovaxx — closed
- [#2153 feat: JSON output labels of all obligations (`proof_note`)](https://github.com/verus-lang/verus/issues/2153) — mkovaxx — closed
- [#2152 feat: show proof obligation labels in error messages](https://github.com/verus-lang/verus/issues/2152) — mkovaxx — closed
- [#2151 feat: support `proof_note` labels](https://github.com/verus-lang/verus/issues/2151) — mkovaxx — closed
- [#2150 feat: Proof Obligation Labels](https://github.com/verus-lang/verus/issues/2150) — mkovaxx — closed
- [#2149 feat: relax grammar to allow omitting parens around blocks in specs](https://github.com/verus-lang/verus/issues/2149) — mkovaxx — closed
- [#2069 [cargo-verus] test: extend tests to cover multiple crates with the same name](https://github.com/verus-lang/verus/issues/2069) — mkovaxx — closed
- [#2068 [cargo-verus] refactor to allow end-to-end testing without running a child process](https://github.com/verus-lang/verus/issues/2068) — mkovaxx — closed

### leanprover-community/mathlib4

PRs: **3 opened** · 3 merged · 0 closed  |  Issues: **1 opened** · 1 closed

**Pull requests:**

- [#36966 chore: remove superfluous `clearExcept` call](https://github.com/leanprover-community/mathlib4/pull/36966) — oliver-butterley — merged
- [#36961 chore(AlgebraicGeometry): remove use of `clear*-` from `isClosedMap_iff_specializingMap`](https://github.com/leanprover-community/mathlib4/pull/36961) — oliver-butterley — merged
- [#36723 fix(`ClearExcept`): modify so that each `isAuxDecl` is retained](https://github.com/leanprover-community/mathlib4/pull/36723) — oliver-butterley — merged

**Issues:**

- [#36722 `ClearExcept` (`clear * -`) clears invisible auxiliary declarations (`isAuxDecl`) including recursive hypotheses](https://github.com/leanprover-community/mathlib4/issues/36722) — oliver-butterley — closed

## Q4 2025 (Oct–Dec 2025)

### AeneasVerif/aeneas

PRs: **0 opened** · 0 merged · 0 closed  |  Issues: **2 opened** · 2 closed

**Issues:**

- [#641 Bug: Error extracting function which could be extracted properly before the latest updates](https://github.com/AeneasVerif/aeneas/issues/641) — oliver-butterley — closed
- [#622 Extracted lean is missing some required parenthesis](https://github.com/AeneasVerif/aeneas/issues/622) — oliver-butterley — closed

### AeneasVerif/charon

PRs: **0 opened** · 0 merged · 0 closed  |  Issues: **2 opened** · 2 closed

**Issues:**

- [#956 Feature request: Support trait implementations in `--start-from`](https://github.com/AeneasVerif/charon/issues/956) — oliver-butterley — closed
- [#897 Bug: Machine specific comments in extracted code](https://github.com/AeneasVerif/charon/issues/897) — oliver-butterley — closed

### verus-lang/verus

PRs: **4 opened** · 4 merged · 0 closed  |  Issues: **0 opened** · 0 closed

**Pull requests:**

- [#2050 [cargo-verus] fix: arg forwarding](https://github.com/verus-lang/verus/pull/2050) — mkovaxx — merged
- [#2049 [cargo-verus] feat: `focus` subcommand](https://github.com/verus-lang/verus/pull/2049) — mkovaxx — merged
- [#2033 refactor: cargo-verus to use clap and reorganize internals](https://github.com/verus-lang/verus/pull/2033) — mkovaxx — merged
- [#2029 test: add integration tests for `cargo verus verify`](https://github.com/verus-lang/verus/pull/2029) — mkovaxx — merged
