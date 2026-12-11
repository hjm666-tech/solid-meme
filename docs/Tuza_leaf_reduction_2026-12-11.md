# Tuza codegree-eight leaf reduction

**Date:** 2026-12-11

## Result

Across the 18 codegree-eight root types omitted by the baseline certificate
census, the hard-state domain contains

\[
140900
\]

representative states. A transferable one-triangle leaf reduction is
available for

\[
77518
\]

of them, or

\[
77518/140900 \approx 55.02\%.
\]

The remaining exceptional domain has

\[
63382
\]

states. This does not complete any new codegree-eight root. It gives a
verified reduction of the later search domain.

## Leaf lemma

Let \(u\) be an endpoint, with private vertices \(p_0,p_1\). Let \(M_i\) be
the set of common neighbors contacted by \(p_i\), represented as a mask.
Suppose there are \(c\in M_i\) and a private vertex \(p_i\) such that:

1. \(c\) is isolated in \(H[M_i]\), where \(H\) is the common-neighbor
   graph;
2. either \(p_0p_1\) is absent or the sibling private vertex does not
   contact \(c\).

Then the contact edge \(cp_i\) lies in exactly one triangle,

\[
(u,c,p_i).
\]

Set

\[
F=\{cp_i\},\qquad
\mathcal P=\{(u,c,p_i)\},\qquad
X=\{uc,up_i\}.
\]

The packing has size one, the cover has size two, every triangle meeting
\(F\) is hit by \(X\), and the packed edges outside \(F\) belong to \(X\).
Thus this is a valid reduction.

The witness uses the fixed state on one endpoint and only universal core
spokes as cover. It therefore transfers to every contact state on the other
endpoint. The verifier checks the witness against the graph with the chosen
state on endpoint zero and all possible contacts on endpoint one.

## Per-root counts

| root | states | leaf reducible | exceptions |
|---:|---:|---:|---:|
| 256 | 4,310 | 2,905 | 1,405 |
| 298 | 194 | 188 | 6 |
| 300 | 7,298 | 4,795 | 2,503 |
| 301 | 6,080 | 5,178 | 902 |
| 318 | 1,205 | 757 | 448 |
| 362 | 11,148 | 6,345 | 4,803 |
| 365 | 27,224 | 15,400 | 11,824 |
| 371 | 1,769 | 737 | 1,032 |
| 394 | 2,510 | 1,531 | 979 |
| 401 | 3,434 | 2,100 | 1,334 |
| 409 | 13,191 | 7,067 | 6,124 |
| 411 | 16,754 | 9,442 | 7,312 |
| 412 | 12,378 | 6,448 | 5,930 |
| 417 | 3,981 | 1,599 | 2,382 |
| 418 | 15,409 | 6,750 | 8,659 |
| 419 | 7,277 | 3,209 | 4,068 |
| 422 | 6,178 | 2,813 | 3,365 |
| 423 | 560 | 254 | 306 |
| total | 140,900 | 77,518 | 63,382 |

## Replay

Run:

```powershell
python verify_leaf_reductions.py
```

Expected final line:

```json
{"total_states": 140900, "leaf_reducible": 77518, "exceptions": 63382, "result": "PASS"}
```

## Scope

This result narrows the exceptional codegree-eight domain. It does not prove
that the 63,382 exceptional states are reducible or irreducible, and it does
not close any additional codegree-eight root.
