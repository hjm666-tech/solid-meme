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

The following root types are contact-complete:

```text
256, 298
```

Type 298:

- 34,171 contact orbits;
- 44 reusable templates;
- independent verifier PASS.

Type 256:

- 9,290,205 raw contact pairs;
- 6,196 distinct local edge sets;
- 6,196 exact reduction certificates;
- independent verifier PASS.

This gives at least `408/424` completed codegree-eight common-neighbor types.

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
- `artifacts/Tuza_256_complete.zip`
- `docs/Tuza_codegree_priority_note.md`
- `docs/Tuza_codegree_8_9_阶段报告.md`

Each archive contains the relevant certificate files, Python verifier, and
reproduction instructions.

## Scope and limitations

This repository does not claim:

- all 424 codegree-eight types;
- a complete maximum-degree-eleven proof;
- a new universal coefficient for Tuza's conjecture;
- a solution to Tuza's conjecture;
- peer-reviewed status.

## Status

The exact certificates and finite checks were independently replayed using
Python's standard library. The research note has not yet undergone journal
peer review.

AI tools assisted with certificate generation, code, and exposition. The
human author remains responsible for the mathematical claims.

