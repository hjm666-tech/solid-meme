# Priority note: contact-complete codegree reductions for Tuza's conjecture

**Date:** 2026-12-07

**Status:** Research note and certificate package, not yet peer reviewed.

## Superseding update: 2026-12-11

The codegree-eight census has now been completed. All 18 baseline root types

```text
256, 298, 300, 301, 318, 362, 365, 371, 394,
401, 409, 411, 412, 417, 418, 419, 422, 423
```

are contact-complete, taking the census from `406/424` to `424/424`.
Together with the codegree-nine result, all 24 root types omitted by the
baseline certificate census are now covered in the stated contact-family
model.

See `Tuza_codegree8_complete_2026-12-11.md` and
`../artifacts/Tuza_codegree8_complete.zip`. The sections below preserve the
earlier 2026-12-07 checkpoint and are not the current status.

## Baseline

The baseline is:

> Scott Schubr, Local reductions at edge codegrees eight and nine for Tuza's
> conjecture, Zenodo DOI 10.5281/zenodo.24764111, version 1, 2026-12-02.

The baseline proves:

- codegree 8: 406 of 424 common-neighbor types;
- codegree 9: 15,465 of 15,471 common-neighbor types.

The Zenodo record was checked again on 2026-12-07 and remains at version 1.

## New results in this package

### 1. General reducible-edge reduction

The earlier search restricted deletion to endpoint spokes. This package uses
the full reducible-edge definition: deletion and cover edges may be chosen
from the specified local graph, subject to:

- packing triangles are edge-disjoint;
- every triangle meeting the deletion set is hit by the cover;
- every packed edge outside the deletion set belongs to the cover;
- `|cover| <= 2 |packing|`.

This general form resolves the 798 codegree-nine residual cone cases that the
baseline search did not solve.

### 2. Codegree nine is contact-complete

The six root indices are:

```text
32, 1903, 1906, 6186, 10272, 10273
```

Completed certificates:

| Root | bad contacts | two-private pairs |
|---:|---:|---:|
| 32 | 375 | 70,500 |
| 1903 | 56 | 1,596 |
| 1906 | 122 | 7,503 |
| 6186 | 149 | 11,175 |
| 10272 | 16 | 136 |
| 10273 | 86 | 3,741 |
| total | 804 | 94,651 |

In addition:

- six no-private base graphs pass;
- all 804 one-private cases pass;
- all 94,651 two-private contact pairs pass independent replay.

Thus the six codegree-nine root types are complete under the source paper's
contact model. The census progresses from

```text
15465 / 15471
```

to

```text
15471 / 15471.
```

### 3. Codegree eight: roots 256 and 298 are contact-complete

#### Root 298

- 194 one-side hard states;
- 489 automorphism-expanded masks;
- 34,171 two-side contact orbits;
- 44 reusable templates cover all 34,171 orbits;
- verifier result: PASS.

#### Root 256

- 4,310 one-side hard states;
- 9,290,205 raw two-side pairs;
- 6,196 distinct full local edge sets;
- 6,196 exact reduction certificates;
- verifier result: PASS.

This gave a verified codegree-eight census at the 2026-12-07 checkpoint of

```text
408 / 424
```

under the contact-complete standard.

## Search for prior work

The following sources were checked on 2026-12-07:

- Zenodo versions of the Schubr record;
- OpenAlex records for Tuza work dated 2026-12-02 through 2026-12-07;
- arXiv title/abstract searches for Tuza and codegree;
- GitHub repository search for Schubr, codegree eight/nine, and maximum degree
  eleven;
- GitHub trees of the largest visible Tuza verification repositories.

No public record was found that:

1. closes all six codegree-nine roots;
2. closes all private-contact families for codegree-eight roots 256 or 298;
3. uses the same unrestricted local-edge deletion criterion for these cases.

This is a targeted search, not a definitive novelty verdict.

## Important caveat

These results are not yet publicly timestamped. The local files and their
hashes provide internal provenance, but do not establish academic priority.
To protect priority, the certificate package should be deposited in a public
repository or preprint server with an immutable commit or DOI.

## Scope

This note does not claim:

- a complete maximum-degree-eleven proof;
- Tuza's conjecture;
- a new universal coefficient.

The later 2026-12-11 package does claim completion of all 424 codegree-eight
types within the baseline contact-family model.

