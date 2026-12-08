---
type: roadmap
summary: Open work on the Rust core crate, as releases in priority order with no dates. The detail behind each line is its entry in docs/BACKLOG.md.
---

# Roadmap

In priority order. Each item is one release, and each line under it is an entry in
[`BACKLOG.md`](BACKLOG.md). The Python and JS bindings follow this order; each has its own
roadmap.

1. 1.4.0: groundwork before 2.0, nothing breaking
   - `NaN` on flat or non-positive input fixed in three functions (B1)
   - Release automation (B2)
   - The seven deprecated functions point at their 2.0 migration (B3)
   - Coverage reporting, if approved (B4)
2. 1.5.0: ready for 2.0
   - `FromStr` on the public enums (B5)
   - A 2.0 release candidate for the bindings to build against (B6)
3. 2.0.0: the breaking changes in [`2_0_PLAN.md`](2_0_PLAN.md)
   - The seven deprecated functions removed (B7)
   - `#[non_exhaustive]` on `TechnicalIndicatorError` (B8)
   - Zero divisors rejected in four functions (B9)
   - Rustdoc notes for the two `NaN` cases that stay (B10)
   - The release coordinated with both bindings (B11)
   - A migration guide in the README (B12)
4. 2.1.0: performance, measured first
   - A benchmark suite in this repo (B13)
   - Slow bulk paths the benchmarks expose (B14)
5. 2.2.0: streaming
   - Incremental indicators with O(1) updates per bar (B15)
6. 3.0.0: a sketch only
   - Feature-gated compilation (B16)
7. Unscheduled
   - A `cargo-fuzz` harness (B17)
   - Golden tests checked against TA-Lib (B18)
   - A cookbook of composed indicators (B19)
   - A WASM playground page (B20)
   - Adverse-move (MAE) primitives (B21)

## Not planned

Ask the maintainer before starting any of these.

- `no_std` support.
- `serde` derives on the public enums, unless a user asks for them.
- An auto-generated indicator registry. The README list is curated by hand.
- Batches of new indicators. A single addition on a user's request is fine, at the size of
  the 1.3.0 favorable-move pair.
- Refactors nobody asked for.
- A release with nothing in it, cut to keep to a schedule.
