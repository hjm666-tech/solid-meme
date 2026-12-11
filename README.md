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

Type 298 is contact-complete:

- 34,171 contact orbits;
- 44 reusable templates;
- independent verifier PASS.

Together with the baseline's 406 certified types, this gives `407/424`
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
- `artifacts/SHA256SUMS.txt`
- `docs/Tuza_retraction_2026-12-11.md`
- `docs/Tuza_leaf_reduction_2026-12-11.md`
- `docs/leaf_reduction_report.json`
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

Version `1.1.0` is a correction release. It retains the codegree-nine and
root-298 results, removes the invalid root-256 artifact, and documents the
retracted `424/424` claim. The retained certificates were independently
replayed. The research note has not yet undergone journal peer review.

AI tools assisted with certificate generation, code, and exposition. The
human author remains responsible for the mathematical claims.

