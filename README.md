# Contact-complete codegree reductions for Tuza's conjecture

This repository contains a research note and exact certificate archives for
local reductions arising in the maximum-degree-eleven programme for Tuza's
triangle packing-covering conjecture.

**Public repository:** https://github.com/HJM666-TECH/solid-meme

The work builds on:

- Scott Schubr, *Local reductions at edge codegrees eight and nine for Tuza's
  conjecture*, DOI `10.5281/zenodo.24764111`.

## Results

### Codegree nine

The six root types

```text
32, 1903, 1906, 6186, 10272, 10273
```

are contact-complete:

- 6 no-private base graphs;
- 804 one-private cases;
- 94,651 two-private contact-pair certificates.

Under the contact-family model of the baseline paper, the census progresses
from `15465/15471` to `15471/15471`.

### Codegree eight

Roots 298, 301, and 318 are contact-complete:

- 34,171 contact orbits;
- 44 reusable templates;
- root 301: 6,080 hard states (`5,178` leaf + `902` one-triangle);
- root 318: all `15,931/15,931` residual pairs;
- independent verifier PASS.

Together with the baseline's 406 certified types, this gives `409/424`
completed codegree-eight common-neighbor types under the baseline
contact-family model.

The earlier root-256 certificate and the later `424/424` claim are retracted.
See `docs/Tuza_retraction_2026-12-11.md` for the exact endpoint-mask error,
the failed coverage check, and the corrected scope.

### Codegree-eight leaf reduction

Across the same 18 root types, a transferable one-triangle leaf reduction is
verified for

- 77,518 of 140,900 hard states;
- 55.02% of the state domain;
- 63,382 remaining exceptional states.

This is a strict domain reduction. It does not complete any additional root.

### Second structural layer

A robust one-triangle reduction with cover/deletion overlap is verified for
18,446 of the 63,382 first-layer exceptional states:

```json
{"roots": 18, "verified": 18446, "result": "PASS"}
```

Combined state-domain reduction:

```text
(77,518 + 18,446) / 140,900 = 68.11%
```

For root 318, layered p2-p5 searches reduce the remaining pair domain to an
exact 28-pair residual, and a final cover-plus-packing construction closes
all 28:

```json
{"root":318,"pair_domain":15931,"pair_certificates":15931,"remaining_pairs":0,"contact_complete":true,"result":"PASS"}
```

The final lemma first chooses a triangle edge cover \(X\), then an
edge-disjoint packing \(\mathcal P\) with
\(|X|\le2|\mathcal P|\). Since \(X\) meets every triangle, every edge is a
safe deletion edge.

## Method

The reduction search uses the full reducible-edge definition. Deletion and
cover edges may be chosen from the specified local graph, rather than only
endpoint spokes, while maintaining:

- edge-disjoint packing triangles;
- a cover meeting every triangle that intersects the deletion set;
- packed edges outside the deletion set belonging to the cover;
- `|cover| <= 2 |packing|`.

## Artifacts

- `artifacts/Tuza_codegree9_complete.zip`
- `artifacts/Tuza_298_complete.zip`
- `artifacts/Tuza_leaf_reduction.zip`
- `artifacts/Tuza_structured_reductions_v1.2.0.zip`
- `v1.3.0` release asset: `Tuza_root318_complete_v1.3.0.zip`
- `artifacts/SHA256SUMS.txt`
- `docs/Tuza_retraction_2026-12-11.md`
- `docs/Tuza_leaf_reduction_2026-12-11.md`
- `docs/leaf_reduction_report.json`
- `docs/Tuza_progress_2026-12-13.md`
- `docs/root318_residual_28.json`
- `docs/Tuza_root318_complete_2026-12-13.md`
- `docs/Tuza_codegree_priority_note.md`
- `docs/Tuza_codegree_8_9_阶段报告.md`

Each archive contains the relevant certificate files, Python verifier, and
reproduction instructions.

The root-298 verifier builds each contact pair from the two endpoint
positions and replays all 34,171 template assignments:

```powershell
python verify_298.py
```

Expected output:

```json
{"root": 298, "pair_orbits": 34171, "templates": 44, "verified": 34171, "result": "PASS"}
```

The leaf-domain verifier is also solver-free:

```powershell
python verify_leaf_reductions.py
```

Expected final line:

```json
{"total_states": 140900, "leaf_reducible": 77518, "exceptions": 63382, "result": "PASS"}
```

The v1.2.0 verifier additionally replays the root-301 completion and the
root-318 layered residual:

```powershell
python verify_root301_two_layer.py
python verify_root318_complete.py
```

## Scope and limitations

This repository does not claim:

- all 424 codegree-eight types;
- a valid root-256 completion;
- a complete maximum-degree-eleven proof;
- a new universal coefficient for Tuza's conjecture;
- a solution to Tuza's conjecture;
- peer-reviewed status.

The verified census is a finite contact-family reduction result in the
baseline paper's model. It is not an independent formalization of every
upstream lemma in the maximum-degree-eleven programme.

## Status

Version `1.3.0` completes codegree-eight root 318, raising the verified
census to `409/424`. The final 28 root-318 pairs are covered by a
cover-plus-packing construction. All released certificates are replayed
independently. The research note has not yet undergone journal peer review.

AI tools assisted with certificate generation, code, and exposition. The
human author remains responsible for the mathematical claims.

