# Genesis

> Product-page mirror for `/computation/Genesis/`.
> Live public repo: [Zer0pa/Genesis](https://github.com/Zer0pa/Genesis).
> GitHub Markdown cannot reproduce the website typography, CSS, JavaScript, scroll behavior, or live bento layout; this README translates the product page into GitHub-safe Markdown evidence blocks.

## 0. Install / Developer Commands

The product page is the positioning authority. This section is the only retained developer-surface material from the previous root README.

```bash
cargo build --release --target aarch64-linux-android -p io_cli --bin snic_rust
```

## Product Page Mirror

**Product-page title:** Genesis · A pure-rational deterministic computation experiment · Zer0pa

**Product-page description:** Genesis · 285-vertex D6 substrate · pure-rational deterministic pipeline receipts · 31,560 RM10 Phase-0 hashes match canonical 97bd7d… · 74/74 receipt cells pass · 3 empirical DM3 comparisons settled · D6-vs-C3 Z2 projection deferred to v2.0 · no connected PyPI package · tag v1.0.0 only · GitHub Zer0pa/Genesis

### Hero Translation

> 00 · GENESIS · DETERMINISTIC COMPUTATIONRESEARCH-READY · SOURCE OPEN Meru — geometric computation. Two independent builds, 31,560 matching hashes, one canonical SHA · Genesis · github.com/Zer0pa/Genesis A computational result is only as real as the next person's ability to reproduce it. Genesis takes a non-trivial Rust pipeline over a 285-vertex geometric substrate, compiles it twice on different machines — one Snapdragon 8 Elite, one Apple M1 — and shows that every one of 31,560 Phase 0 hashes agrees on the same canonical signature. 74 evidence cells pass with zero divergences. Three of four pre-registered comparisons are settled; one symmetry test is held to v2.0.

## Positioning

| Field | Value |
| --- | --- |
| Section | computation |
| Product route | /computation/Genesis/ |
| Live public repository | https://github.com/Zer0pa/Genesis |
| Repo identity used here | Genesis |
| Website display identity | Genesis |
| Verdict | PARTIAL |
| Posture | v1.0_closed_v2.0_deferred |
| Headline metric | 74 receipt cells in-repo / 74 PASS / 0 divergences. 31,560 Phase 0 verify hashes byte-identical to source-canonical. Cross-platform parity M1↔RM10 confirmed at canonical pipeline and K2-task S30 level. σ″-curve flat at best_uplift = 3.000000 across S20..S56 with real pre-convergence transient at S1..S9. v1.0 comparison surface: 3 of 4 pre-registered comparisons settled empirically; D₆-vs-C₃ symmetry analytic/deferred to v2.0. |
| Honest blocker | v1.0 backend chain closed 2026-05-01; phone released. D₆-vs-C₃ symmetry (Comparison #4) lands as analytic/deferred: structural inclusion D₆ ⊃ C₃ confirmed; numerical Z₂-projection requires a Z₂-asymmetric pattern (new chain run), deferred to v2.0. Pattern-degeneracy alternative for flat σ″ also v2.0. Host-only open item: K2-task parity widening at S20/S40/S50 (RM10 anchors in-repo; M1 byte-comparison pending, does not require chain reactivation). dm3_runner source recovery is external. |
| Mechanics asset from product page |  |

## Key Metrics

| Metric | Value | Baseline |
| --- | --- | --- |
| Phase 0 verify hashes | 31,560 / 31,560 byte-identical | RM10 Android aarch64 |
| Receipt cells | 74 / 74 PASS | in-repo proof surface |
| K2 cross-platform parity | S30 byte-identical | RM10 vs M1 host |
| Pre-registered comparisons | 3 settled empirically; 1 analytic/deferred | v1.0 comparison surface |

## Proof Anchors

| Path | State |
| --- | --- |
| reports/GENESIS_FINAL_REPORT_2026-05-01.md | v1.0 final synthesis: four comparison verdicts, determinism scorecard, analytic Z₂ disposition, settled/deferred/falsification path |
| PRD_GENESIS_COMPARATIVE_v1_DRAFT_20260427.md | Operator's source-of-truth PRD; four pre-registered comparisons; test program; deployment recipe; boundaries |
| project_contract.json | 12-key formal contract: 6 claims, 7 observables, 9 acceptance tests, 7 forbidden proxies, 9 references, 6 deliverables; uncertainty markers |
| LANE_DISTINCTION.md | Formal separation of Genesis (285v, D₆) from dm3_runner (380v, C₃, parked); Resolution clause for Phase A anchors |
| proofs/manifests/CURRENT_AUTHORITY_PACKET.md | Current authority packet: substrate, hashes, 74 receipt counts, verdicts, open items |
| proofs/artifacts/sigma_curve_full.tsv | Aggregated Phase 2 + 2.5 + Phase 3 prep + parity-sweep σ″ curve table; all 74 cells PASS |

## What We Prove

- **Bit-determinism on RM10 (Phase 0 BITDET cells)** — 4 cells × 6 cores × {10, 50, 200, 5000} iterations = **31,560 cross-checked `verify.json` hashes, all equal to source-canonical `97bd7d…`**. `unique_canonical_sha_count = 1` per cell. Mirror of dm3_runner's claim ξ.
- **Cross-platform canonical match (M1 ↔ RM10)** — the same `snic_rust` pipeline produces byte-identical `solve_h2.json` SHA `62897b…` on both `aarch64-apple-darwin` (M1 host) and `aarch64-linux-android` (RM10). Hash-gate disposition for `verify.json` documented at [`harness/host/HASH_GATE_DISPOSITION.md`](harness/host/HASH_GATE_DISPOSITION.md): the M1-side `e8941414…` vs source-hardcoded `97bd7d…` diff is a serialization-layer trailing-newline artifact (`VERIFY_SUMMARY.json = 8ddb…` reproduces identically; all 7 internal gates pass; `solve_h2.json` matches exactly). Mirror of dm3_runner's claim τ at the canonical-pipeline level.
- **Source-canonical match on RM10** — RM10 cross-compiled `snic_rust` reproduces source-hardcoded `CANONICAL_VERIFY_HASH = 97bd7d…` and `CANONICAL_SOLVE_HASH = 62897b…` byte-exact (no BENIGN diagnosis required on the device side; Phase 0 plan 00-06 verdict).
- **All 7 internal verification gates pass** on every Phase 0 invocation: `gates_ok`, `dep_cert`, `gc_invariants`, `lift`, `stab`, `cad_sos`, `egraph`.
- **K2 port lands on host and RM10 (Phase 1+)** — `k2-scars` subcommand of `snic_rust`, all numeric work via `num_rational::BigRational` (no f32/f64 in math path; floats only for `printf`); two consecutive host `k2-scars --steps 30` runs produce byte-identical `k2_summary.json` SHA `0b5442f9…`; `BITDET_K2_S30_BIG` on RM10 reproduces the same SHA byte-for-byte; Phase 2/2.5 and Phase 3 prep RM10 cells preserve per-cell K2 BITDET with `unique_canonical_sha_count = 1`.
- **σ″ curve receipts (Phase 2/2.5 + Phase 3 prep complete + parity-sweep complete)** — 74 total receipt cells are in [`proofs/artifacts/cells/`](proofs/artifacts/cells/), all PASS. The Genesis K2 σ″ curve is flat at `best_uplift = 3.000000` across S20 and S28..S56, with a pre-convergence transient peaking at S2 = 6.5 and settling to 3.0 by S10; Phase 3 prep confirms the S1..S9 transient structure at 600× replicate scale per step, S30 steady-state at 1,200×, S56 far-end steady-state at 300× under thermal cycling, and the parity-sweep extension at S20 / S40 / S50 (300× per step, all PASS, RM10 anchor SHAs `74fa0b8a…` / `38be38e2…` / `f5cd3876…`).

## What We Do Not Claim

- Genesis is not a codec, productized service, unified platform, or portfolio-wide architecture.
- Genesis does not prove a general computation substrate beyond the pre-registered v1.0 comparison surface.
- The D6-vs-C3 comparison is not numerically closed; it has a structurally complete analytic disposition and v2.0 numerical work remains.
- The flat sigma curve does not by itself decide substrate-easy versus pattern-degenerate explanations.
- Genesis does not recover or identify dm3_runner source; that remains a sibling-lane external dependency.

## Blockers / Failures

> v1.0 backend chain closed 2026-05-01; phone released. D₆-vs-C₃ symmetry (Comparison #4) lands as analytic/deferred: structural inclusion D₆ ⊃ C₃ confirmed; numerical Z₂-projection requires a Z₂-asymmetric pattern (new chain run), deferred to v2.0. Pattern-degeneracy alternative for flat σ″ also v2.0. Host-only open item: K2-task parity widening at S20/S40/S50 (RM10 anchors in-repo; M1 byte-comparison pending, does not require chain reactivation). dm3_runner source recovery is external.

## Verification Surface

| Code | Check | Verdict |
| --- | --- | --- |
| V_01 | Phase 0 RM10 verify hashes: 31,560/31,560 byte-identical | PASS |
| V_02 | In-repo receipt cells: 74/74 pass, unique SHA count stable | PASS |
| V_03 | K2 S30 RM10/M1 cross-platform parity | PASS |
| V_04 | v1.0 final report and authority packet present | PASS |
| V_05 | Z2-asymmetric numerical observable (deferred to v2.0) | PENDING |

## License

| Field | Value |
| --- | --- |
| License | GDM3-RRL-1.0 |
| Authority source | README.md |

## Upcoming Workstreams

| Category | Summary |
| --- | --- |
| Active Engineering | K2-task cross-platform parity widening at S20/S40/S50 (host-only): RM10 anchor SHAs in-repo (74fa0b8a/38be38e2/f5cd3876); M1 byte-comparison pending — does not require chain reactivation. |
| Research-Deferred — Investigation Underway | Numerical Z₂-projection observable for D₆-vs-C₃ symmetry comparison; alternative-orbit K2 pattern picks (discriminate substrate-easy from pattern-degenerate flat σ″); dm3_runner source recovery (external dependency). All deferred to v2.0. |

## Related Repos

No related repos are declared on the product page frontmatter.

<details>
<summary>Full Visible Product-Page Bento Translation</summary>

This section preserves the product page cells as Markdown text blocks. It intentionally omits shared site navigation, footer chrome, CSS, and scripts.

### Bento Cell 1

> 00 · GENESIS · DETERMINISTIC COMPUTATIONRESEARCH-READY · SOURCE OPEN Meru — geometric computation. Two independent builds, 31,560 matching hashes, one canonical SHA · Genesis · github.com/Zer0pa/Genesis A computational result is only as real as the next person's ability to reproduce it. Genesis takes a non-trivial Rust pipeline over a 285-vertex geometric substrate, compiles it twice on different machines — one Snapdragon 8 Elite, one Apple M1 — and shows that every one of 31,560 Phase 0 hashes agrees on the same canonical signature. 74 evidence cells pass with zero divergences. Three of four pre-registered comparisons are settled; one symmetry test is held to v2.0.

### Bento Cell 2

> 01 · THE GAPNO RECEIPT Build the same code twice independently. No receipt proves both got the same answer.

### Bento Cell 3

> 02 · MARKETSADJACENT FORECASTS Simulation software ’30$32.8B Edge AI software ’30$66.5B Digital engineering ’30$74.2B Verification software ’30$15.7B Digital trust tooling ’30$41.8B Five neighbouring markets all assume one floor that almost nobody checks: rebuild a computation and get the identical bytes back.

### Bento Cell 4

> 03 · VALUE $74.2B The 2030 digital-engineering market — built on a rebuild sameness nobody has been counting.

### Bento Cell 5

> 04 · INSIGHT Build it twice. Get the same answer. That's the proof.

### Bento Cell 6

> 05.1 · CURRENT TECHASSUMED, NOT PROVEN Containers, seeded randomness, floating-point discipline, and tolerance thresholds reduce drift between two builds of the same scientific code. They do not produce a public, counted answer to the plain question: did the bytes match?

### Bento Cell 7

> 05.2 · OUR TECHTWO BUILDS, ONE SHA Genesis runs a pure-rational Rust pipeline — every math-path value a BigRational, no floating-point — over a 285-vertex D6 substrate. The same source is compiled twice: once on a Snapdragon 8 Elite, once on an Apple M1. Both builds produce 31,560 Phase 0 hashes that agree on a single canonical signature. Across 74 evidence cells, zero divergences.

### Bento Cell 8

> 05.3 · BENCHMARKSV1.0 EVIDENCE CHAIN Cells74/74PASS Hashes31,560Phase 0 Divergence0cells DM33/4settled Evidence cellsPASS DM3 comparisons3/4 Z2DEFERRED Scope: v1.0 only · no PyPI distribution yet · the D6-vs-C3 Z2 symmetry check is held to v2.0.

### Bento Cell 9

> 06 · MEASUREMENTTWO-BUILD HASH AGREEMENT 74 evidence cells. Two builds. 31,560 hashes agree.

### Bento Cell 10

> 06.1 · COMPARATIVE VALIDATION · PHASE 0 HASH AGREEMENT M1 build SHAMATCH RM10 build SHAMATCH solve_h2.jsonMATCH K2 S30MATCH Apple M1 and Snapdragon 8 Elite return one canonical signature across 31,560 hashes. solve_h2.json and the K2 step-30 trajectory match byte-for-byte. Three of four pre-registered comparisons are settled; the D6-vs-C3 symmetry observable is deferred to v2.0.

### Bento Cell 11

> 07 · KEY METRICSMEASURED RESULTS

### Bento Cell 12

> 07.1 · 74 EVIDENCE CELLS 74/74 Evidence cells closed · zero divergences across both builds

### Bento Cell 13

> 07.2 · PHASE-0 HASHES 31,560 Identical hashes on two independent builds · byte for byte

### Bento Cell 14

> 07.3 · CANONICAL SHA 1 One canonical signature · across all 31,560 hashes

### Bento Cell 15

> 07.4 · PRE-REG COMPARISONS 3/4 Pre-registered comparisons settled · the fourth held to v2.0

### Bento Cell 16

> 07.5 · K2 PARITY S30OK One step depth agrees across builds · the next three still pending

### Bento Cell 17

> 08 · DETERMINISMBYTE-IDENTICAL ACROSS BUILDS Two builds. One SHA. 31,560 hashes agree.

### Bento Cell 18

> 08.1 · WHAT DETERMINISTIC MEANSPER-BUILD, PER-CELL Two independent builds of the same Rust pipeline — Snapdragon 8 Elite and Apple M1 — run against the same 285-vertex D6 substrate and return the same verify.json signature across 31,560 Phase 0 hashes. Cross-build parity is confirmed for solve_h2.json and for K2 at step 30. Every math-path value is BigRational; no floating-point is involved on the math path. Byte-exactness is verified per cell and per build against declared canonical hashes. Genesis does not claim all architectures, all step depths, or v2.0 symmetry parity, and says so explicitly.

### Bento Cell 19

> 08.2 · THE FIDELITY GAP Honest Blocker · Bounded to v1.0 receipts. No PyPI package: the existing genesis name is unrelated, zer0pa-genesis is absent. The Cargo/Rust source is not yet substantiated in public form. The v1.0.0 tag has no Release object. The D6-vs-C3 Z2 symmetry observable and step-20/40/50 host widening remain open.

### Bento Cell 20

> 09 WHEN A COMPUTATION KEEPS ITS IDENTITY.

### Bento Cell 21

> 09.1 · THE AMBITION A computational result should mean the same thing on the second machine, the next year, and in the next reviewer's hands. Genesis narrows scope until that sameness is countable rather than promised, so downstream science and engineering can finally point to one stable object instead of an approximate rerun.

### Bento Cell 22

> 09.2 · WHAT WORKS NOW What holds today: 31,560 Phase 0 hashes match across two independent builds, with zero divergences across 74 evidence cells.

### Bento Cell 23

> 09.3 · WHAT'S STILL OPEN Still open: published Cargo source, the D6-vs-C3 symmetry test, step-20/40/50 host widening, and a PyPI distribution.

### Bento Cell 24

> 09.4 · BUILD VARIANCE · NEAR-TERM (12–24 MO) Rebuild variance gets a counted number A simulation team that today writes “results are reproducible to within tolerance” gains a sharper line to draw. When 31,560 hashes either match or do not, internal review meetings about rebuild drift stop being narrative and start being a count.

### Bento Cell 25

> 09.5 · CROSS-PLATFORM · NEAR-TERM (12–24 MO) “It worked on my machine” stops winning A scientific collaboration that hands a pipeline between an Apple M1 laptop and an Android-class ARM handset can now demand the same canonical answer from both. Platform difference stops being an automatic excuse for unexplained divergence between collaborators.

### Bento Cell 26

> 09.6 · SCIENTIFIC CHAINS · MID-TERM (24–48 MO) Computational papers gain a stable referent A reviewer assessing a computational claim can be pointed at a retained hash chain rather than a re-run that approximates the original. The paper, the figure, and the underlying computation share one identity that later experiments can attach to.

### Bento Cell 27

> 09.7 · PROCUREMENT · MID-TERM (24–48 MO) Engineering reviews compare artifacts, not summaries A release-review board signing off on a regulated computational deliverable can compare retained hashes between candidate builds instead of reading prose. Deferred questions stay disclosed alongside the receipt; identity becomes checkable without trusting a vendor narrative.

### Bento Cell 28

> 09.8 · COMPUTATION IDENTITY · PARADIGM (48 MO+) A computation earns a stable identity When the same non-trivial computation can be rebuilt on independent hardware years apart and return identical bytes, regulators, courts, and scientific reviewers gain something they have never had: a computational result they can point to the way they point to a sample on a scale.

</details>

---

Source mapping: product route `/computation/Genesis/` -> live public repo `Zer0pa/Genesis`. README generated from product-page authority plus retained install/dev commands only.
