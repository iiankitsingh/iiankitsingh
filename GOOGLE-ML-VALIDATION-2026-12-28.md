# Independent numerical and dataset validation — December 28–29, 2026

Portfolio research note: independent, tool-assisted CPU investigations of eight pending Google-backed open-source patches. The original PRs are authored by the contributors named below. These results are not upstream submissions, accepted PRs, co-authorship or institutional affiliation. All eight were open when rechecked December 29 at 00:24 IST.

The pinned revisions identify the actual target source checked. Report digests identify saved repeatable results, not upstream CI or commit hashes. Tests exercise extracted target functions or pinned modules with released dependencies; no full native build, GPU/TPU or production-system claim.

| Upstream PR and author | Base → tested head | Independent evidence |
| --- | --- | --- |
| [RLax #207](https://github.com/google-deepmind/rlax/pull/207), Guntas07 | [036c859d](https://github.com/google-deepmind/rlax/commit/036c859d6be16659db1dce7e4381431149a8eed3) → [9ebba9a8](https://github.com/google-deepmind/rlax/commit/9ebba9a85fbb2e5415798fd011c67fe29d487961) | 906 matched cases per revision: 38 wrong-shaped invalid results corrected, 226 valid controls unchanged. |
| [Optax #1970](https://github.com/google-deepmind/optax/pull/1970), Lukelaitw | [ca1031f5](https://github.com/google-deepmind/optax/commit/ca1031f592deb4cd8ba51fe73c880c1965e1cb7e) → [ae60a9ce](https://github.com/google-deepmind/optax/commit/ae60a9ce0a74a33b9f8c5bb263e1356167c65550) | 117 matched forward/reduction and analytic gradient checks per revision: 86 former errors corrected and 31 valid controls unchanged. |
| [Flax #5717](https://github.com/google/flax/pull/5717), ChinmayShringi | [0cd5f1fa](https://github.com/google/flax/commit/0cd5f1fae8df4b72833ecb2d3d8ab966ac62a811) → [eb785ec9](https://github.com/google/flax/commit/eb785ec96e75ef1ac75453d11c8eb5f5847a5f06) | 640 cases per revision; 480 type errors corrected, 160 controls unchanged, independent NumPy float32 oracle. |
| [JAX #43766](https://github.com/jax-ml/jax/pull/43766), AmalBajpayee09 | [49d46799](https://github.com/jax-ml/jax/commit/49d467990219e6c68589a19857be2e4772061e5d) → [4f1a831f](https://github.com/jax-ml/jax/commit/4f1a831f2c8b97cde5427622e245cd7d42749fc0) | 5,320 matched cases with an 80-digit Decimal Poisson CDF oracle: 168 corrections, 5,132 unchanged successful controls and 20 pre-existing negative-subnormal discrepancies. |
| [Distrax #409](https://github.com/google-deepmind/distrax/pull/409), Guntas07 | [41d0da58](https://github.com/google-deepmind/distrax/commit/41d0da58e81294a9e36800e3e77a7a5c9cf57ff5) → [41b7f7fe](https://github.com/google-deepmind/distrax/commit/41b7f7fe76e1462bdb67930e691c032a2e5de2b2) | Strict promotion introduced 58 errors, including 52 formerly passing. Separate unsubmitted follow-up: all 156 matrix cases within one ULP, five focused tests pass; selected module 127 pass, 7 unrelated failures, 16 skips. |
| [RLax #208](https://github.com/google-deepmind/rlax/pull/208), Guntas07 | [036c859d](https://github.com/google-deepmind/rlax/commit/036c859d6be16659db1dce7e4381431149a8eed3) → [d26a10c6](https://github.com/google-deepmind/rlax/commit/d26a10c66779c886c03a9e9d1e8fb549a68df055) | 1,832 cases per revision; 636 value inaccuracies corrected, 72 value/44 gradient discrepancies remain. Unsubmitted half-precision follow-up fixes 12 value and 12 gradient discrepancies with 360 controls unchanged; 14 focused tests pass, 2 skip. Other residual discrepancies remain. |
| [TensorFlow Datasets #11268](https://github.com/tensorflow/datasets/pull/11268), Aarush2099 | [252301af](https://github.com/tensorflow/datasets/commit/252301af4a62f264bddf16491fd0bfe57db8140f) → [a3c967ad](https://github.com/tensorflow/datasets/commit/a3c967adc702aeb11a5d39d6e921f7663d58b8e5) | 95 synthetic compressed XML pages using native mwxml 0.3.8 and mwparserfromhell 0.7.3: 28 unwanted marked redirects removed, 24 normal articles unchanged; author fixture also verified. Filtered-record changes warrant consideration of a major builder version under the [official versioning guidance](https://www.tensorflow.org/datasets/datasets_versioning). Not a full Beam build. |
| [Optax #1972](https://github.com/google-deepmind/optax/pull/1972), afatania09 | [ca1031f5](https://github.com/google-deepmind/optax/commit/ca1031f592deb4cd8ba51fe73c880c1965e1cb7e) → [d140f3a5](https://github.com/google-deepmind/optax/commit/d140f3a56389c34c80533411d7064a233fde4c1f) | 3,312 scalar and 3,312 broadcast cases per revision, four numeric precisions, eager/JIT and standard/strict promotion. 32 matching-infinite losses corrected in each matrix; 3,024 finite scalar cases unchanged. Twelve finite JIT broadcast results differ by one ULP. Label derivative at matching infinity changes from signed infinity to zero; classical derivative undefined there, so this is a boundary convention question, not a claimed defect. |

## Recorded report SHA-256 digests

- RLax #207: abf0865f50d2e3fa63cd82f8ac86932b69e8e267d113257d4638b961711220f6
- JAX #43766: 0b307ae6adce56079a818103ee395a82803e8a63c24b1654953fffde7a8c2a90
- Distrax #409: b52445a3a1dbea116a5557d52f5bad720d037b1d231aa9f41b3f561ee245238a
- RLax #208: bdb5a67adeda266d04e02c557dd848568f0b9f045808362022d8f59cc47f41a2
- TFDS #11268: 066bed47365cd4d42ec86661f8a85c59ac1201809b15da556ec14151a1ef344f
- Optax #1972: 8b63bb581f35a98b7d407ac6c5ade7aeeb4fcb2de3dc7f1ea1986ec648c13cb8

## Status and attribution

All results are conditional on recorded source and dependencies. Evidence and proposed follow-ups are separate from upstream submissions and remain subject to the project's contributor rules and applicable personal agreement. Upstream authors retain credit. **No authored upstream PR, merge, or co-authorship is claimed for these investigations.**

## Subsequent validation: TensorFlow Datasets CLI startup

[TFDS PR #11269](https://github.com/tensorflow/datasets/pull/11269), upstream author XYAskWhy. Pinned [base 252301af](https://github.com/tensorflow/datasets/commit/252301af4a62f264bddf16491fd0bfe57db8140f) vs [head 642e3ff8](https://github.com/tensorflow/datasets/commit/642e3ff8b53a4589d2c81fa625071a641e25baad).

Independent validation on the TFDS 4.9.10 supporting package using exact, Git-blob-verified CLI source overlays and SimpleParsing 0.1.10, with TensorFlow, Apache Beam and mlcroissant genuinely absent. **0/17 → 17/17** fresh subprocess command scenarios meet expected behavior. These cover version, help/full help, four subcommand help calls, five dry-run parameter forms, expected invalid-command parser rejection, no-command help, and three real local dataset scaffolds. The original CLI eagerly attempts TensorFlow through its converter type alias. Fourteen head startup/parser controls have no optional-dependency lookups; each of three successful scaffold commands merely probes TensorFlow availability and generates eight files, including three syntax-checked Python files. No dataset conversion, training, network dataset download or full upstream suite claimed. Two byte-identical report replays, SHA-256: 3fae12f72dcf5685b7d0ac9bcc8c09108ad8d0798e3fd0707870174d9221bfd6.

Status: independently validated, not submitted upstream. Original author retains patch credit.

## Subsequent validation: TensorFlow Datasets ordered disk shuffle

[TFDS PR #11264](https://github.com/tensorflow/datasets/pull/11264), upstream author stationeros. [Base 252301af](https://github.com/tensorflow/datasets/commit/252301af4a62f264bddf16491fd0bfe57db8140f) vs [head aa67f2c1](https://github.com/tensorflow/datasets/commit/aa67f2c1e55ee21580a613cc7972fa935ff0c782). Independent real TensorFlow CPU 2.22.1 GFile validation using exact Git-blob-verified shuffle source with TFDS 4.9.10 supporting modules and NumPy 2.2.6.

- 48 scenarios per revision, 32 disk and 16 memory paths, 1,746 emitted rows and intentional duplicate exceptions match exactly, including boundary keys and unordered fallback. All 16 eligible ordered disk cases read one record before the first yield. In a separate 2,048-record (8 MiB) test, reads before first output fell from 2,048 to one. Observed Python allocation peak 8,625,498 → 5,723 bytes; Python tracemalloc only, not total process/native memory.
- A separate, pre-existing early-close cleanup limitation left unvisited bucket files. A locally prepared follow-up explicitly closes the internal iterator and cleans untouched buckets. Across 24 cancellation/duplicate cases, 20 had leftovers (43 files) before and zero afterward, with emitted prefixes and error behavior unchanged; all 48 original matrix cases unchanged. The selected exact upstream tests plus new cleanup regressions improved from 20 failed/17 passed to **37 passed**, with one skip and two file-limit tests deselected in both. No full upstream suite or cross-platform claim.
- Byte-identical original report SHA-256: 20eb6ac3abc7008116078d2ff80fecb0faab28a14862a14096e90c28575f3916; cleanup report: 2572e132fc1c928382ce8d40e5783c8c632e068fd38ccb92662e99fb19535a3f. Candidate patch SHA-256: a802349a3eac4350fb891098f56e799552e0671a1ee2cc2c611ee955ea944df5.

Status: streaming PR author retains original credit; cleanup follow-up is validated and prepared separately, not submitted or merged upstream.

## Subsequent validation: Google Grain prefetch readiness

[Grain PR #1532](https://github.com/google/grain/pull/1532), upstream author Arnav66692. [Base 2aabec9e](https://github.com/google/grain/commit/2aabec9e1e6c0ac16139c948a07a25f20d07e7f2) vs [head 257cb5bb](https://github.com/google/grain/commit/257cb5bbd58c7702671605491234b935d8e8a98c). Exact source/test blobs verified; Linux Grain 0.2.19 supporting modules.

- 32 deterministic schedules using actual Future transitions and pinned measurement/pop/checkpoint code: **5,760 metric observations** identical against a prefix-count oracle; completion checks reduced 24,855 → 9,282.
- 18 actual threaded iterator scenarios with dynamic buffer size, thread count (including zero), and checkpoint rollbacks: 870 returned values and 480 metric observations unchanged. Outstanding futures were deliberately completed before the measured calls to eliminate timing ambiguity.
- Five synthetic saturated-buffer controls, 640 iterations each. At buffer size 500, Future.done calls fell from 320,000 to 1,139 (281× fewer calls, not a universal wall-clock speedup). Selected upstream tests: base 36 pass and one expected performance regression failure; head **37/37 pass**. Two byte-identical report runs, SHA-256: c20506c13da324a639244dba51f0f5209a739cf346c1e1f1218b0389393efa0f. No full Bazel/distributed suite or O(1) deque-indexing claim.

Status: independent test evidence, not an upstream submission or co-authorship. The original optimization belongs to its upstream author.

## Subsequent validation: DeepMind tree array subclass reconstruction

[Tree PR #172](https://github.com/google-deepmind/tree/pull/172), upstream author rinnegannn. [Base 433d06c3](https://github.com/google-deepmind/tree/commit/433d06c398f18d2f2c4cc0990ee508a84fa008f8) vs [head 2c10afb7](https://github.com/google-deepmind/tree/commit/2c10afb71ea326d49188ae26b9fdc3514845d236). Native dm-tree 0.1.10 wheel, Python 3.12/Linux with exact Git-blob-verified Python source overlays.

- 1,056 actual reconstruction and mapping cases per revision, all 13 available array typecodes, empty/nonempty values, nested mappings/namedtuples/proxies, and custom subclasses. The upstream patch fixes 832 built-in/inherited-standard-constructor cases and 128 custom typecode-taking cases, but breaks 96 previously working custom initializer cases.
- Separate conservative follow-up preserves existing one-argument custom constructors when their signatures allow them, otherwise uses the built-in typecode-plus-values form. It restores all 96 prior successful cases, retains all 832 standard fixes and 64 explicitly two-argument custom fixes: 992/1,056 successful overall. **Scope limitation:** 64 ambiguous optional-two-argument custom cases pass on the original proposed head but remain unsupported in this candidate as on the base; arity alone cannot distinguish their intended semantics. This is a compatibility design trade-off for the maintainer, not universal subclass support.
- Identical selected test module including four new focused cases: base 72 passed/5 failed, original head 74 passed/3 failed, candidate **77 passed**. Five non-array controls unchanged. Three exact report repeats, SHA-256: a52870340b2263b13f840d0d13f48258dfc98e1c7ff8b1c4c1c46cff2ccf3fd4; scoped patch SHA-256: 906c52c2f1e7eccc8495a33cf693e80cbbb51896c30e3cc93f70a3d2040c4b84, exact dry apply checked. No full native source build.

Status: independently validated follow-up candidate, not submitted or merged upstream. Original patch credit remains with the upstream author.

## Subsequent validation: Optax SAM inactive-branch numerical contamination

[Optax PR #1969](https://github.com/google-deepmind/optax/pull/1969), upstream author Harshit-2118. [Base ca1031f5](https://github.com/google-deepmind/optax/commit/ca1031f592deb4cd8ba51fe73c880c1965e1cb7e) vs [head 07646717](https://github.com/google-deepmind/optax/commit/07646717947013df43b47c1815a6ca6403008a47). Exact target source and head test blobs verified on CPU JAX 0.12.2 / Optax 0.2.9 supporting modules.

- 96 configurations per revision, float32/64, periods 1–3, eager/JIT, reset on/off, scheduled SGD with momentum and AdamW, nested parameters, four cycles. 3,264 compared parameter and optimizer-state leaves per revision against opaque SAM. The original stale-cache correction improves finite controls from 32/48 to 48/48 matching (rtol 2e-5, atol 2e-6).
- Separate pre-existing bug: zero gradient only on synchronization steps can cause an unused normalized adversarial update to contain NaNs. Arithmetic branch selection leaks these into transparent SAM. Base and head both fail 48/48 zero-at-sync configurations (912 nonfinite compared leaves). A private leafwise conditional-selection follow-up preserves all 48 finite controls and fixes all 48 zero-at-sync cases, with zero nonfinite leaves.
- Exact head test module plus 12 independent targeted regression cases: head 28 pass/12 fail; follow-up **40/40 pass**. Byte-identical report repeats SHA-256: 0e0a2a774512082b42a584b5e7e700e1eaeb4b8a224b4a7e6470f31895f6f3c1; private patch SHA-256: 3ec4a0e7ea28e474c8d674730b959d7806651587dec74e6ac74d5b8703e6d9a8 (exact dry apply verified).

Scope: this prevents inactive primal contamination; it does not define normalized adversarial updates on active zero-gradient steps, and does not establish meta-gradient or accelerator behavior. No full Optax suite claim. Independent follow-up prepared, not submitted or merged upstream; original patch author retains credit.

## Subsequent validation: Etils near-parallel angles

[Google etils PR #868](https://github.com/google/etils/pull/868), upstream author mangeshraut712. [Base f88b3d00](https://github.com/google/etils/commit/f88b3d000dde31cbaaa49865b793d2e8c7a33cf0) vs [head a1028bef](https://github.com/google/etils/commit/a1028befb6e627d3c4c98aef906fd6516491fbe7). Exact target source, tests and supporting norm helper blobs verified; Etils 1.15.0, NumPy 2.5.5, JAX 0.12.2 CPU.

- The original vector-rescaling patch corrects overflow, but squared cross-norm components can still underflow for nearly parallel vectors. A separate local follow-up scales the cross product before computing its norm, then restores the scale. For example, float16 vectors [1,0,0] and [1,2^-14,0] have a nonzero representable angle yet both base and head returned zero.
- 14,580 deterministic observations per revision with independent long-double reference evaluated on quantized inputs: 11,664 near-parallel axis-oriented cases and 2,916 controls, float16/32/64, NumPy and JAX eager/JIT, both keepdims settings. Three-ULP output tolerance with positive expectations required to remain nonzero. Near-parallel matches: base 7,416/11,664, head 7,344/11,664, private follow-up **11,664/11,664**. Incorrect zeros at the head: 4,320; follow-up zero. All 2,916 head controls preserved; output shape/dtype preserved.
- Selected repo tests using actual source and a NumPy/JAX-only test harness (TensorFlow/PyTorch absent): head 27 pass/8 fail, follow-up **35 pass**. Two byte-identical reports SHA-256: f687cf531b21721289b8c45209d5dfe150125e77cddd844be6ef9ce6a1bbfdad. Candidate patch SHA-256: 030516f1194b5a9e7b30bd946e146eebf1dc491aaaae77e8deffac1ea11b4eff (exact dry apply verified).

Scope: deterministic axis-oriented perturbations, not arbitrary cancellation, gradient behavior, TensorFlow/PyTorch, accelerators or full suite. Prepared independently, not submitted or merged upstream. Original patch credit remains with the upstream author.

## Subsequent validation: TimesFM low-precision covariate standardization

[Google Research TimesFM PR #605](https://github.com/google-research/timesfm/pull/605), upstream author Shizoqua. [Base ea457bd1](https://github.com/google-research/timesfm/commit/ea457bd17a31c7df4d392ceef30bcb170ae1272a) vs [head cd28e1ba](https://github.com/google-research/timesfm/commit/cd28e1ba46e19d52a5900d89084a9b4835942227); target and test source blobs verified. Native XReg 2.5 helper, JAX 0.12.2 CPU, NumPy 2.5.5, scikit-learn 1.8.0.

- The original relative-tolerance proposal improves small-unit covariates, but float16/32 variance arithmetic can still underflow or overflow when the standardized result is finite. A separate local follow-up widens those covariates to float64 before calculating statistics, leaving the author's proposed threshold unchanged.
- 528 fitted configurations (6,864 horizon predictions) per revision across JAX 32/64-bit modes; float16/32/64 covariates, dynamic/static, multiple seeds, lengths and scales. The independent long-double reference uses actual quantized inputs. At 2e-4 absolute prediction tolerance: base 144/528, head 256/528, follow-up **528/528**, retaining all 256 successful head configurations. Matrix accuracy improved from 256/528 head to 528/528 candidate. Maximum candidate errors 1.782e-6 (32-bit) and 3.109e-15 (64-bit). Constant-column controls head 58/66, candidate 64/66; a pre-existing extreme float64 constant remains outside the patch's scope.
- Exact selected upstream test module plus 16 targeted regressions: head 18 passed/12 failed, candidate **30 passed**. Both reports repeated byte-for-byte: SHA-256 64dd29fe6ab02c9df36031f5524b2a5889ff718d950dee7c01c9477bfb77c038 and ad47d67b0dfa22938c30c544c3db0e829865a91e0d8b82aae2da9c1c12f28de6. Candidate patch SHA-256 bc62b33119630b33d0db18d6d741e10bb109d5bcbabf53b1c0d9d61d7949e775, exact dry apply verified.

Scope: isolated XReg helper, not pretrained forecasts, GPU/MLX, extreme float64 variance or arbitrary near-constant inputs. Intermediate matrix dtype changes for narrowed input types; JAX solver precision remains the caller's chosen mode. Independent evidence and patch only; not submitted or merged upstream. Credit for the original proposal remains with Shizoqua.

## Subsequent validation: Distrax Gumbel far-lower-tail gradients

[DeepMind Distrax PR #401](https://github.com/google-deepmind/distrax/pull/401), upstream author Anu27n. [Base 41d0da58](https://github.com/google-deepmind/distrax/commit/41d0da58e81294a9e36800e3e77a7a5c9cf57ff5) vs [head 54d41ab0](https://github.com/google-deepmind/distrax/commit/54d41ab05608e67f5a19a5474cb86109e3b159bc). Exact Gumbel source and test blobs verified; Distrax 0.1.9 supporting modules, TFP nightly 0.26.0-dev20261228, JAX 0.12.2 CPU.

- The original upper-tail proposal improves probability values. A distinct pre-existing far-lower-tail issue produces NaN first derivatives even when survival is correctly one and log survival zero: exponential overflow contaminates differentiation. A separate local follow-up masks the saturated lower-tail branch before exponentiation, retaining the author's upper-tail approach.
- 1,920 configurations (7,680 value/gradient leaves) per revision: float16, bfloat16, float32, float64; eager and JIT; both survival methods; six location/scale pairs. Long-double analytical reference on quantized standardized inputs; tolerances account for CPU subnormal flushing. Far-lower cases: base and head 244/576, candidate **576/576**; 996 nonfinite leaves become zero. All 1,344 control outputs and first derivatives numerically unchanged, including 60 residual discrepancies, and all previously finite lower-tail results preserved. All output shapes/dtypes match.
- Selected exact Gumbel module plus four focused regressions: head 232 pass/4 fail/31 skip, candidate **236 pass/31 skip**, 112 subtests pass on both. Byte-identical report repeats SHA-256 98ea6ed02b13dfd274c33008e9636aaf4572ec7514064f29d6ace9af2f7d61eb; scoped patch SHA-256 33e3134c6e637d34a993cecd2ca86e9ff4f3f760e0e3fafb03fdd5a84af441de (exact dry apply verified).

Scope: finite inputs, moderate positive scales and first derivatives only, not extreme parameter amplification, nonfinite inputs, second derivatives, other methods, accelerators or full-project tests. Independent follow-up prepared, not submitted or merged upstream; original proposal credit remains with Anu27n.
