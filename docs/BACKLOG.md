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

## B5 · `FromStr` on the public enums

- Priority: Now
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

- Priority: Now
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

## B10 · Rustdoc note for the `NaN` case that stays

- Priority: Next
- Status: open
- Date: 2026-12-08
- Release: 2.0.0
- Source: `docs/2_0_PLAN.md` → "NaN/inf audit", site 5

### What is known
- `momentum_indicators::single::percentage_price_oscillator` returns `NaN` or `inf` when the
  long moving average is zero, which needs an all-zero series (site 5).
- The plan keeps the behaviour and documents it in rustdoc.
- The other case, `ulcer_index` (site 8), was documented in 1.4.0.

### What is still missing
- Nothing. It is ready to build.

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

- Priority: Next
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

- Priority: Next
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
