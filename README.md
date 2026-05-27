# Genesis

## 0. Install / Developer Commands

```bash
### 1. Cross-compile snic_rust for RM10 (aarch64-linux-android24)
export NDK=/usr/local/share/android-ndk
export CARGO_TARGET_AARCH64_LINUX_ANDROID_LINKER=$NDK/toolchains/llvm/prebuilt/darwin-x86_64/bin/aarch64-linux-android24-clang
export CC_aarch64_linux_android=$CARGO_TARGET_AARCH64_LINUX_ANDROID_LINKER
export AR_aarch64_linux_android=$NDK/toolchains/llvm/prebuilt/darwin-x86_64/bin/llvm-ar
cargo build --release --target aarch64-linux-android -p io_cli --bin snic_rust

### 2. Deploy to RM10 (cpu0–cpu5; cpu7 is dm3_runner's; cpu6 thermal margin)
adb -s FY25013101C8 push target/aarch64-linux-android/release/snic_rust /data/local/tmp/genesis/
adb -s FY25013101C8 push harness/phone/*.sh /data/local/tmp/genesis/harness/
adb -s FY25013101C8 shell chmod +x /data/local/tmp/genesis/snic_rust /data/local/tmp/genesis/harness/*.sh

### 3. Smoke-test bit-determinism (single core)
adb -s FY25013101C8 shell taskset 0x01 /data/local/tmp/genesis/harness/run_genesis_cell.sh BITDET_SMOKE

### 4. Verify the canonical hash
adb -s FY25013101C8 shell sha256sum /data/local/tmp/genesis/cells/BITDET_SMOKE/verify.json
### Expected: 97bd7d... (source-hardcoded CANONICAL_VERIFY_HASH)

### 5. Launch the autonomous chain (resume-safe; dm3_runner on cpu7 is untouched)
adb -s FY25013101C8 shell /data/local/tmp/genesis/harness/resume_chain.sh
```

<table>
<tr>
<td colspan="7" valign="top">
<sub>01 · Bento cell · b-cell b-hero cell-7 row-2</sub>
<div><span><b>00 · GENESIS</b> · DETERMINISTIC COMPUTATION</span><span>RESEARCH-READY · SOURCE OPEN</span></div>
      <h1>Meru &mdash; <span>geometric computation.</span></h1>
      <p>Two independent builds, 31,560 matching hashes, one canonical SHA &middot; Genesis &middot; github.com/Zer0pa/Genesis</p>
      <p>A computational result is only as real as the next person's ability to reproduce it. Genesis takes a non-trivial Rust pipeline over a 285-vertex geometric substrate, compiles it twice on different machines — one Snapdragon 8 Elite, one Apple M1 — and shows that every one of <strong>31,560 Phase 0 hashes</strong> agrees on the same canonical signature. 74 evidence cells pass with zero divergences. Three of four pre-registered comparisons are settled; one symmetry test is held to v2.0.</p>
</td>
<td colspan="5" valign="top">
<sub>02 · Genesis animated mechanics diagram · b-cell b-codec-mechanics cell-5 row-2</sub>
<figure>
        <div><img src="docs/assets/product-page-mechanics.gif" alt="Genesis approved scientific square mechanics diagram showing reproducible build-ledger mechanics."></div>
        <figcaption><b>Scope:</b> Rust pipeline over 285 vertices. Snapdragon and M1 builds agree on 31,560 Phase 0 hashes; one symmetry test is held to v2.0.</figcaption>
      </figure>
</td>
</tr>
<tr>
<td colspan="4" valign="top">
<sub>03 · Bento cell · b-cell b-title cell-4</sub>
<div><b>01 · THE GAP</b><span>NO RECEIPT</span></div>
      <h2>Build the same code twice independently. No receipt proves both got the same answer.</h2>
</td>
<td colspan="5" valign="top">
<sub>04 · Bento cell · b-cell b-fig cell-5</sub>
<div><b>02 · MARKETS</b><span>ADJACENT FORECASTS</span></div>
      <div>
        <div>
          <div><span>Simulation software ’30</span><span></span><span>$32.8B</span></div>
          <div><span>Edge AI software ’30</span><span></span><span>$66.5B</span></div>
          <div><span>Digital engineering ’30</span><span></span><span>$74.2B</span></div>
          <div><span>Verification software ’30</span><span></span><span>$15.7B</span></div>
          <div><span>Digital trust tooling ’30</span><span></span><span>$41.8B</span></div>
        </div>
      </div>
      <div>Five neighbouring markets all assume one floor that almost nobody checks: rebuild a computation and get the identical bytes back.</div>
</td>
<td colspan="3" valign="top">
<sub>05 · Bento cell · b-cell b-stat cell-3</sub>
<div><b>03 · VALUE</b></div>
      <div><span>$74.2</span><span>B</span></div>
      <div>The 2030 digital-engineering market &mdash; built on a rebuild sameness <b>nobody has been counting</b>.</div>
</td>
</tr>
<tr>
<td colspan="3" valign="top">
<sub>06 · Bento cell · b-cell b-title is-centered cell-3</sub>
<div><b>04 · INSIGHT</b></div>
      <h2>Build it twice. Get the same answer. <span>That's the proof.</span></h2>
</td>
</tr>
<tr>
<td colspan="12" valign="top">
<sub>07 · Bento cell · b-cell b-prose is-technical b-tech-panel</sub>
<div><b>05.1 · CURRENT TECH</b><span>ASSUMED, NOT PROVEN</span></div>
        <p>Containers, seeded randomness, floating-point discipline, and tolerance thresholds reduce drift between two builds of the same scientific code. They do not produce a public, counted answer to the plain question: did the bytes match?</p>
</td>
</tr>
<tr>
<td colspan="12" valign="top">
<sub>08 · Bento cell · b-cell b-prose is-technical b-tech-panel</sub>
<div><b>05.2 · OUR TECH</b><span>TWO BUILDS, ONE SHA</span></div>
        <p>Genesis runs a pure-rational Rust pipeline &mdash; every math-path value a BigRational, no floating-point &mdash; over a 285-vertex D<sub>6</sub> substrate. The same source is compiled twice: once on a Snapdragon 8 Elite, once on an Apple M1. Both builds produce <strong>31,560 Phase 0 hashes</strong> that agree on a <strong>single canonical signature</strong>. Across 74 evidence cells, zero divergences.</p>
</td>
</tr>
<tr>
<td colspan="3" valign="top">
<sub>09 · Bento cell · b-cell b-fig b-benchmark-mini cell-3</sub>
<div><b>05.3 · BENCHMARKS</b><span>V1.0 EVIDENCE CHAIN</span></div>
      <div>
        <div>
          <div><span>Cells</span><b>74/74</b><small>PASS</small></div>
          <div><span>Hashes</span><b>31,560</b><small>Phase 0</small></div>
          <div><span>Divergence</span><b>0</b><small>cells</small></div>
          <div><span>DM3</span><b>3/4</b><small>settled</small></div>
        </div>
        <div>
          <div><span>Evidence cells</span><span></span><span>PASS</span></div>
          <div><span>DM3 comparisons</span><span></span><span>3/4</span></div>
          <div><span>Z<sub>2</sub></span><span></span><span>DEFERRED</span></div>
        </div>
      </div>
      <div><b>Scope:</b> v1.0 only &middot; no PyPI distribution yet &middot; the D<sub>6</sub>-vs-C<sub>3</sub> Z<sub>2</sub> symmetry check is held to v2.0.</div>
</td>
<td colspan="4" valign="top">
<sub>10 · Bento cell · b-cell b-title cell-4</sub>
<div><b>06 · MEASUREMENT</b><span>TWO-BUILD HASH AGREEMENT</span></div>
      <h2>74 evidence cells. Two builds. <span>31,560 hashes agree.</span></h2>
</td>
</tr>
<tr>
<td colspan="8" valign="top">
<sub>11 · Bento cell · b-cell b-fig cell-8</sub>
<div><b>06.1 · COMPARATIVE VALIDATION · PHASE 0 HASH AGREEMENT</b></div>
      <div>
        <div>
          <div><span>M1 build SHA</span><span></span><span>MATCH</span></div>
          <div><span>RM10 build SHA</span><span></span><span>MATCH</span></div>
          <div><span>solve_h2.json</span><span></span><span>MATCH</span></div>
          <div><span>K2 S30</span><span></span><span>MATCH</span></div>
        </div>
      </div>
      <div>Apple M1 and Snapdragon 8 Elite return one canonical signature across 31,560 hashes. solve_h2.json and the K2 step-30 trajectory match byte-for-byte. Three of four pre-registered comparisons are settled; the D<sub>6</sub>-vs-C<sub>3</sub> symmetry observable is deferred to v2.0.</div>
</td>
</tr>
<tr>
<td colspan="12" valign="top">
<sub>12 · Bento cell · b-cell b-row-label cell-12</sub>
<div><b>07 · KEY METRICS</b><span>MEASURED RESULTS</span></div>
</td>
</tr>
<tr>
<td colspan="12" valign="top">
<sub>13 · Bento cell · b-cell b-stat</sub>
<div><b>07.1 · 74 EVIDENCE CELLS</b></div>
      <div>74<span>/74</span></div>
      <div>Evidence cells closed &middot; <b>zero divergences across both builds</b></div>
</td>
</tr>
<tr>
<td colspan="12" valign="top">
<sub>14 · Bento cell · b-cell b-stat</sub>
<div><b>07.2 · PHASE-0 HASHES</b></div>
      <div>31,560</div>
      <div>Identical hashes on two independent builds &middot; <b>byte for byte</b></div>
</td>
</tr>
<tr>
<td colspan="12" valign="top">
<sub>15 · Bento cell · b-cell b-stat</sub>
<div><b>07.3 · CANONICAL SHA</b></div>
      <div>1</div>
      <div>One canonical signature &middot; <b>across all 31,560 hashes</b></div>
</td>
</tr>
<tr>
<td colspan="12" valign="top">
<sub>16 · Bento cell · b-cell b-stat</sub>
<div><b>07.4 · PRE-REG COMPARISONS</b></div>
      <div>3<span>/4</span></div>
      <div>Pre-registered comparisons settled &middot; <b>the fourth held to v2.0</b></div>
</td>
</tr>
<tr>
<td colspan="12" valign="top">
<sub>17 · Bento cell · b-cell b-stat</sub>
<div><b>07.5 · K2 PARITY</b></div>
      <div>S30<span>OK</span></div>
      <div>One step depth agrees across builds &middot; <b>the next three still pending</b></div>
</td>
</tr>
<tr>
<td colspan="4" valign="top">
<sub>18 · Bento cell · b-cell b-title is-centered cell-4</sub>
<div><b>08 · DETERMINISM</b><span>BYTE-IDENTICAL ACROSS BUILDS</span></div>
      <h2>Two builds. One SHA. <span>31,560 hashes agree.</span></h2>
</td>
<td colspan="5" valign="top">
<sub>19 · Bento cell · b-cell b-prose is-technical cell-5</sub>
<div><b>08.1 · WHAT DETERMINISTIC MEANS</b><span>PER-BUILD, PER-CELL</span></div>
      <p>Two independent builds of the same Rust pipeline &mdash; Snapdragon 8 Elite and Apple M1 &mdash; run against the same 285-vertex D<sub>6</sub> substrate and return the same verify.json signature across 31,560 Phase 0 hashes. Cross-build parity is confirmed for solve_h2.json and for K2 at step 30.</p>
      <p>Every math-path value is BigRational; no floating-point is involved on the math path. Byte-exactness is verified per cell and per build against declared canonical hashes. Genesis does not claim all architectures, all step depths, or v2.0 symmetry parity, and says so explicitly.</p>
</td>
<td colspan="3" valign="top">
<sub>20 · Bento cell · b-cell b-blocker cell-3</sub>
<div><b>08.2 · THE FIDELITY GAP</b></div>
      <span>Honest Blocker &middot;</span>
      <p><strong>Bounded to v1.0 receipts.</strong> No PyPI package: the existing <code>genesis</code> name is unrelated, <code>zer0pa-genesis</code> is absent. The Cargo/Rust source is <em>not yet substantiated</em> in public form. The <code>v1.0.0</code> tag has no Release object. The D<sub>6</sub>-vs-C<sub>3</sub> Z<sub>2</sub> symmetry observable and step-20/40/50 host widening remain open.</p>
</td>
</tr>
<tr>
<td colspan="4" valign="top">
<sub>21 · Bento cell · b-cell b-title cell-4</sub>
<div><b>09</b></div>
      <h2>WHEN A COMPUTATION KEEPS <span>ITS IDENTITY.</span></h2>
</td>
<td colspan="4" valign="top">
<sub>22 · Bento cell · b-cell b-prose cell-4</sub>
<div><b>09.1 · THE AMBITION</b></div>
      <p>A computational result should mean the same thing on the second machine, the next year, and in the next reviewer's hands. Genesis narrows scope until that sameness is countable rather than promised, so downstream science and engineering can finally point to one stable object instead of an approximate rerun.</p>
</td>
</tr>
<tr>
<td colspan="12" valign="top">
<sub>23 · Bento cell · b-cell b-title b-statement-card</sub>
<div><b>09.2 · WHAT WORKS NOW</b></div>
        <h2>What holds today: 31,560 Phase 0 hashes match across two independent builds, with zero divergences across 74 evidence cells.</h2>
</td>
</tr>
<tr>
<td colspan="12" valign="top">
<sub>24 · Bento cell · b-cell b-title b-statement-card</sub>
<div><b>09.3 · WHAT'S STILL OPEN</b></div>
        <h2>Still open: published Cargo source, the D<sub>6</sub>-vs-C<sub>3</sub> symmetry test, step-20/40/50 host widening, and a PyPI distribution.</h2>
</td>
</tr>
<tr>
<td colspan="12" valign="top">
<sub>25 · Bento cell · b-cell b-unlock</sub>
<div><b>09.4</b> &middot; BUILD VARIANCE · NEAR-TERM (12&ndash;24 MO)</div>
      <div>Rebuild variance gets a counted number</div><div>A simulation team that today writes &ldquo;results are reproducible to within tolerance&rdquo; gains a sharper line to draw. When 31,560 hashes either match or do not, internal review meetings about rebuild drift stop being narrative and start being a count.</div>
</td>
</tr>
<tr>
<td colspan="12" valign="top">
<sub>26 · Bento cell · b-cell b-unlock</sub>
<div><b>09.5</b> &middot; CROSS-PLATFORM · NEAR-TERM (12&ndash;24 MO)</div>
      <div>&ldquo;It worked on my machine&rdquo; stops winning</div><div>A scientific collaboration that hands a pipeline between an Apple M1 laptop and an Android-class ARM handset can now demand the same canonical answer from both. Platform difference stops being an automatic excuse for unexplained divergence between collaborators.</div>
</td>
</tr>
<tr>
<td colspan="12" valign="top">
<sub>27 · Bento cell · b-cell b-unlock</sub>
<div><b>09.6</b> &middot; SCIENTIFIC CHAINS · MID-TERM (24&ndash;48 MO)</div>
      <div>Computational papers gain a stable referent</div><div>A reviewer assessing a computational claim can be pointed at a retained hash chain rather than a re-run that approximates the original. The paper, the figure, and the underlying computation share one identity that later experiments can attach to.</div>
</td>
</tr>
<tr>
<td colspan="12" valign="top">
<sub>28 · Bento cell · b-cell b-unlock</sub>
<div><b>09.7</b> &middot; PROCUREMENT · MID-TERM (24&ndash;48 MO)</div>
      <div>Engineering reviews compare artifacts, not summaries</div><div>A release-review board signing off on a regulated computational deliverable can compare retained hashes between candidate builds instead of reading prose. Deferred questions stay disclosed alongside the receipt; identity becomes checkable without trusting a vendor narrative.</div>
</td>
</tr>
<tr>
<td colspan="12" valign="top">
<sub>29 · Bento cell · b-cell b-unlock</sub>
<div><b>09.8</b> &middot; COMPUTATION IDENTITY · PARADIGM (48 MO+)</div>
      <div>A computation earns a stable identity</div><div>When the same non-trivial computation can be rebuilt on independent hardware years apart and return identical bytes, regulators, courts, and scientific reviewers gain something they have never had: a computational result they can point to the way they point to a sample on a scale.</div>
</td>
</tr>
</table>
