---
type: backlog
summary: The one list of open work on the Rust core crate. Each entry has a priority, a status, what is known and what is still missing. docs/ROADMAP.md puts the entries in release order.
---

# Backlog

[`ROADMAP.md`](ROADMAP.md) orders these entries into releases.

- **Priority.** Now: in the next release. Next: in the two releases after it. Later:
  everything else.
- **Numbers.** An entry keeps its number and never moves. A finished entry is removed; git
  history keeps it.
- **Sources.** Two drafts from 2026 are named under Source: an improvement roadmap (April)
  and a release roadmap (July). Neither was committed. Their open items were carried into
  this file on 2026-12-08, after each was checked against `main`.
- **Decisions.** A line under "What is still missing" that names the maintainer is a
  decision nobody has made yet. Do not assume its answer.

## B1 · `NaN` on flat or non-positive input in three functions

- Priority: Now
- Status: open
- Date: 2026-12-08
- Release: 1.4.0
- Source: `docs/2_0_PLAN.md` → "NaN/inf audit", sites 1, 2 and 9; the July draft

### What is known
- `momentum_indicators::single::stochastic_oscillator` returns `NaN` when the window's
  maximum equals its minimum (site 1).
- `momentum_indicators::single::williams_percent_r` returns `NaN` on flat OHLC input
  (site 2).
- `basic_indicators::bulk::log` returns `NaN` for a non-positive price: it checks only that
  the input is not empty. `single::log_difference` already rejects such a price (site 9).
- The plan classes all three as bug fixes, so they do not need to wait for 2.0.
- The Chande Momentum Oscillator already returns `0.0` on flat input.

### What is still missing
- The maintainer's choice for sites 1 and 2: `0.0` on flat input (the plan's
  recommendation) or an `Err`.
- Whether the rustdoc note for site 8 lands with the site 9 fix, as the plan suggests (B10).

## B2 · Release automation

- Priority: Now
- Status: open
- Date: 2026-12-08
- Release: 1.4.0
- Source: the April draft, tasks 6.1 and 6.2, and its review; the July draft

### What is known
- Releases are cut by hand. The repo has no release configuration.
- Two tools were compared:
  - `cargo-release`: one local command bumps the version, tags, pushes and publishes. It
    adds no GitHub Action.
  - `release-plz`: a workflow opens a pull request with the version bump and changelog. It
    needs a workflow file and registry and GitHub tokens stored as repository secrets.
- The April draft recommended `cargo-release`. With either tool, nothing is published
  without the maintainer.
- The review asked for a package dry-run (`cargo package --list` or
  `cargo publish --dry-run`) among the release checks. CI has none.
- The renamed crate's releases are tagged `vX.Y.Z` (`v1.0.0`, `v1.2.0`, `v1.2.1`, `v1.2.2`
  and `v1.3.0`), and the changelog links use that form. The old `rust_ti` releases are
  tagged `rust_ti-vX.Y.Z`.
- Until 2026-12-10 both crates shared the `v` form. 21 old tags held names the renamed
  crate needs, `v1.4.0` and `v2.0.0` among them, and `v1.2.0` and `v1.2.1` pointed at
  `rust_ti` code. That day the old tags were renamed, `rust_ti-v1.3.0` was added, and
  `v1.2.0` and `v1.2.1` were put on the commits the two crates.io releases were built from.
- The 24 tags made that day are signed, and each is dated as the commit it marks, because
  GitHub orders its lists of releases and tags by tag date. Each tag's message gives the
  day the tag was made.

### What is still missing
- The maintainer's choice of tool.
- For `release-plz`: the secrets.

## B3 · The seven deprecated functions point at their 2.0 migration

- Priority: Now
- Status: open
- Date: 2026-12-08
- Release: 1.4.0
- Source: the July draft; `docs/2_0_PLAN.md` → "Deprecated function inventory"

### What is known
- Seven functions carry `#[deprecated(since = "1.0.0")]`: six momentum wrappers
  (`signal_line`, `slow_stochastic` and `slowest_stochastic`, each in `single` and `bulk`)
  and `volatility_indicators::bulk::volatility_system`.
- The six momentum notes give the replacement: apply a moving average to the output of the
  underlying indicator. The `volatility_system` note says only that the function is not
  commonly used.
- No note names 2.0 as the release that removes the function.
- The README names the four concepts in a note under "Available Indicators" and links the
  plan.

### What is still missing
- New note text for the seven attributes, naming 2.0 and the plan.
- Whether the README needs a table of the seven functions as well as its note.

## B4 · Coverage reporting

- Priority: Now
- Status: open
- Date: 2026-12-08
- Release: 1.4.0, only if the maintainer approves it
- Source: the April draft, task 1.8, and its review; the July draft

### What is known
- CI has no coverage job.
- The proposal is `cargo-llvm-cov` writing an lcov report.
- Uploading the report to Codecov needs a third-party Action. `AGENTS.md` allows one only
  with the maintainer's approval.
- The review rated coverage as visibility, below the property tests and golden tests the
  crate now has (`tests/properties.rs`, `tests/golden.rs`).
- The July draft listed it as work for 1.4.0 only if that release is otherwise light.

### What is still missing
- The maintainer's approval of the tooling, or a decision to drop the entry.
- Where the report goes if the Action is declined.

## B5 · `FromStr` on the public enums

- Priority: Next
- Status: open
- Date: 2026-12-08
- Release: 1.5.0
- Source: the April draft, task 2.3; the July draft

### What is known
- `Display` landed on the public enums in 1.3.0 (`src/types.rs`). Its tests were written to
  round-trip against `FromStr`.
- Scope: unit variants only, parsed from the canonical names `Display` prints. A
  parameterised variant returns an error that names it.
- Invariant to test: for every unit variant, `to_string()` parses back to the same variant.
- The JS binding gains nothing, because it takes typed enum values. The Python binding can
  then pass its string matching to the core and keep its own aliases.
- The April draft made this conditional on a real use: a consumer that loads its indicator
  choice from a config file or command-line flags, or a user's request.

### What is still missing
- The maintainer's confirmation that the use exists.
- Whether a parameterised variant gets a string form or stays an error.

## B6 · A 2.0 release candidate for the bindings to build against

- Priority: Next
- Status: open
- Date: 2026-12-08
- Release: 1.5.0
- Source: the July draft; `docs/2_0_PLAN.md` → "Cross-repo coordination checklist"

### What is known
- `2.0.0-rc.1` is cut from a release branch.
- Each binding then adds a CI job that builds against the candidate. The job may fail
  without blocking; it shows early what 2.0 breaks.
- 2.0 is tagged only after both bindings pass against the candidate (B11).

### What is still missing
- What the candidate must contain: all of B7 to B10, or part.
- How the bindings consume a pre-release. The JS binding pins the core to an exact version.

## B7 · The seven deprecated functions removed

- Priority: Next
- Status: open
- Date: 2026-12-08
- Release: 2.0.0
- Source: `docs/2_0_PLAN.md` → "Deprecated function inventory", "Migration story for users"

### What is known
- The inventory, with the source line of each attribute, is in the plan.
- The six momentum wrappers have a recipe: compute the underlying series, then apply a
  moving average to it.
- `bulk::volatility_system` has no direct replacement. A user who needs it keeps a 1.x
  release or carries the algorithm in their own code.
- Both bindings expose all four concepts, so each needs a matching release (B11).

### What is still missing
- The maintainer's go-ahead. The plan removes nothing until each item is approved.

## B8 · `#[non_exhaustive]` on `TechnicalIndicatorError`

- Priority: Next
- Status: open
- Date: 2026-12-08
- Release: 2.0.0
- Source: `docs/2_0_PLAN.md` → "`#[non_exhaustive]` migration note"

### What is known
- A downstream `match` on the error with no `_` arm stops compiling. Adding the arm is the
  whole fix; nothing changes in meaning.
- Later error variants can then be added in a minor release.
- The bindings do not match on the error, so they are unaffected.
- The plan holds the changelog text.

### What is still missing
- The maintainer's go-ahead.

## B9 · Zero divisors rejected in four functions

- Priority: Next
- Status: open
- Date: 2026-12-08
- Release: 2.0.0
- Source: `docs/2_0_PLAN.md` → "NaN/inf audit", sites 3, 4, 6 and 7

### What is known
- Four functions return `inf` or `NaN` when a divisor is zero:
  - `momentum_indicators::single::rate_of_change`, on a previous price of zero (site 3)
  - `other_indicators::single::return_on_investment` and its bulk caller, on an investment
    of zero (site 4)
  - `strength_indicators::single::volume_index`, on a previous close of zero (site 6)
  - `trend_indicators::single::volume_price_trend` and its bulk form, on a previous price of
    zero (site 7)
- The plan turns each into `Err(InvalidValue)`.
- `return_on_investment` and `volume_index` return a bare `f64` today, so their signatures
  change to `Result` as well.
- The plan lands all four in one pull request, with a Compatibility section that lists every
  input now rejected.

### What is still missing
- The maintainer's sign-off on each site's class. The plan's classes are recommendations.

## B10 · Rustdoc notes for the two `NaN` cases that stay

- Priority: Next
- Status: open
- Date: 2026-12-08
- Release: 2.0.0
- Source: `docs/2_0_PLAN.md` → "NaN/inf audit", sites 5 and 8

### What is known
- `momentum_indicators::single::percentage_price_oscillator` returns `NaN` or `inf` when the
  long moving average is zero, which needs an all-zero series (site 5).
- `volatility_indicators::single::ulcer_index` returns `NaN` on an all-zero series (site 8).
- The plan keeps both behaviours and documents them in rustdoc.
- The plan lands the site 8 note with the site 9 fix (B1); the July draft listed it under
  2.0.0.

### What is still missing
- The maintainer's confirmation that documenting the `NaN` is enough for `ulcer_index`.
- Which release carries the site 8 note.

## B11 · The 2.0 release coordinated with both bindings

- Priority: Next
- Status: open
- Date: 2026-12-08
- Release: 2.0.0
- Source: `docs/2_0_PLAN.md` → "Cross-repo impact analysis", "Cross-repo coordination checklist"

### What is known
- The checklist: the core pull request; a Python and a JS pull request that each remove the
  wrappers for the four concepts and move to core 2.0; the tag only after both pass CI
  against the release candidate (B6).
- The plan says the Python binding already emits a `DeprecationWarning` for these wrappers
  and has a `tests/test_deprecations.py`. Neither is on the Python binding's `main`; its
  backlog tracks the warning.

### What is still missing
- The maintainer's choice: ship 2.0 on its own (the July draft's recommendation) or wait
  for a consumer's commitment to `FromStr` (B5).
- Whether the GPU port retires its kernels for the four removed concepts. The plan treats
  that as a separate decision.

## B12 · A migration guide in the README

- Priority: Next
- Status: open
- Date: 2026-12-08
- Release: 2.0.0
- Source: the July draft; `docs/2_0_PLAN.md` → "Migration story for users"

### What is known
- The migration story is written in the plan, with a worked example for `signal_line`.
- The plan promises worked examples for the momentum wrappers and a "no direct replacement"
  note for `bulk::volatility_system` in the 2.0 changelog.

### What is still missing
- Worked examples for the two stochastic wrappers.
- Where the guide sits in the README.

## B13 · A benchmark suite in this repo

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: 2.1.0
- Source: the July draft

### What is known
- Benchmarks live in a companion repository today, and `AGENTS.md` makes them a gate for a
  change to an indicator.
- The proposal is a Criterion suite in `benches/`, with headline numbers in the README.
- The `include` list in `Cargo.toml` already keeps `benches/` out of the published crate.
- The crate has no dependencies and no dev-dependencies. Criterion would be the first
  dev-dependency.

### What is still missing
- The maintainer's explicit decision on the Criterion dev-dependency.
- How the suite sits beside the companion repository that the gate uses.

## B14 · Slow bulk paths the benchmarks expose

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: 2.1.0
- Source: the July draft

### What is known
- The expected find is a bulk function that recomputes its whole window at every step,
  costing O(n·p).
- Each fix is named in its pull request with benchmark results, per `AGENTS.md` →
  "Performance-sensitive paths". None is rewritten silently.

### What is still missing
- The measurements (B13).

## B15 · Incremental indicators with O(1) updates per bar

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: 2.2.0
- Source: the July draft

### What is known
- Stateful indicator structs that update in O(1) per bar, beside the `single` and `bulk`
  modules. The change is additive, so it fits a minor release.
- Other Rust indicator crates offer this; `ta-rs` does it with its `Next` trait.
- It is large enough to need its own plan first. The July draft suggested
  `docs/STREAMING_PLAN.md`, written to the standard of `2_0_PLAN.md`.

### What is still missing
- The plan.
- Which indicators come first.

## B16 · Feature-gated compilation

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: 3.0.0
- Source: the July draft

### What is known
- Features `single`, `bulk`, `streaming` and `full`, so a consumer compiles only what it
  uses.
- Adding the features with all of them in `default` breaks nothing and can land in a 2.x
  release. Trimming `default` is the breaking step, hence 3.0.
- The crate has no `[features]` table today, and CI dropped `--all-features` for that
  reason. Features would bring a CI job that builds each one (`cargo hack --each-feature`).

### What is still missing
- Everything beyond this sketch. It depends on B15.

## B17 · A `cargo-fuzz` harness

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: unscheduled
- Source: the April draft, task 3.3; the July draft

### What is known
- It would fuzz the public API with random `f64` input, including `NaN`, infinities and
  denormals.
- The April draft deferred it until a bug appears that fuzzing would have caught.
- The property tests in `tests/properties.rs` cover part of the same ground.

### What is still missing
- That bug, or the maintainer's decision to build the harness anyway.

## B18 · Golden tests checked against TA-Lib

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: unscheduled
- Source: the July draft

### What is known
- `tests/golden.rs` pins representative indicators to hand-calculated values from
  `assets/centaur_ti_hand_calcs.ods`.
- The proposal adds reference output from TA-Lib for the indicators both libraries have.

### What is still missing
- The list of indicators both libraries have.
- How the reference values are produced and stored without adding a dependency.

## B19 · A cookbook of composed indicators

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: unscheduled
- Source: the July draft

### What is known
- An mdBook of recipes that compose indicators from the crate's parts, hosted on the
  project site.
- `examples/composing_indicators.rs` is a first recipe.

### What is still missing
- The list of recipes.
- Where the book is built and hosted.

## B20 · A WASM playground page

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: unscheduled
- Source: the July draft

### What is known
- A demo page that runs the indicators in the browser through the JS binding.
- The JS binding's backlog holds the same idea. Build it once and link it from both.

### What is still missing
- Which repository owns the page, and where it is hosted.

## B21 · Adverse-move (MAE) primitives

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: unscheduled
- Source: pull request #80 (`docs/1.4.0_RELEASE_PLAN.md`, June 2026); the July draft

### What is known
- `peak_adverse_move` and `valley_adverse_move` in `src/chart_trends.rs`, the counterpart
  of the 1.3.0 pair `peak_favorable_move` and `valley_favorable_move`.
- Same shape as that pair: a forward window of `period` bars after a reference index, a raw
  signed `f64`, generic over the series, reusing `single::{min, max}` and the
  `assert_favorable_window` guard.
- Like that pair they read future bars, so they measure a move after the fact. They are not
  real-time signals, and the README entry needs the same caveat.
- The change is additive: new public functions only.
- Pull request #80 proposed them for 1.4.0. The July draft put them in no release and kept
  single additions to a user's request.

### What is still missing
- The maintainer's decision: in 1.4.0, in a later release, or only on a request.
