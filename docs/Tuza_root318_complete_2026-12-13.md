# Root 318 complete: 2026-12-13

## Result

Codegree-eight root 318 is contact-complete.

\[
15,931/15,931
\]

residual pairs are covered, with zero remaining pairs.

The codegree-eight census is now

\[
409/424 \approx 96.46\%.
\]

Complete codegree-eight roots in this programme:

```text
298, 301, 318
```

Together with the six codegree-nine roots, 9 of the 24 baseline gap roots
are established.

## Root-318 certificate layers

State level:

- 757 contact-leaf states;
- 270 robust one-triangle states;
- 178 residual states.

Pair level:

| layer | certificates |
|---|---:|
| exact p2 | 12,646 |
| contact-deletion p3 | 2,225 |
| unrestricted p3 | 828 |
| contact-deletion p4 | 155 |
| contact-deletion p5 | 49 |
| cover + packing | 28 |
| total | 15,931 |

The final 28 pairs form the complete pair set of seven special dense states.

## Final 28-pair lemma

For a local graph, find:

1. an edge set \(X\) meeting every triangle;
2. an edge-disjoint triangle packing \(\mathcal P\);
3. \(|X|\le 2|\mathcal P|\).

Because \(X\) meets every triangle, every edge is safe as a deletion edge.
Take \(F\) to contain all packed edges outside \(X\), together with one
arbitrary edge if that set is empty. Then \((F,\mathcal P,X)\) is a valid
reduction.

A deterministic greedy set-cover search found such a certificate for all
28 remaining pairs in 0.06 seconds.

Independent replay:

```json
{"root":318,"states":1205,"leaf":757,"one_triangle":270,"residual_states":178,"pair_domain":15931,"pair_certificates":15931,"remaining_pairs":0,"contact_complete":true,"result":"PASS"}
```

## Scope

This result completes root 318 in the baseline contact-family model. It does
not complete all 424 codegree-eight roots and does not claim the full
maximum-degree-eleven theorem.

## Archive

```text
Tuza_root318_complete_v1.3.0.zip
SHA-256 BF96B2EE47552B15C2E41A6FAB682B71C5B9A23CFF3A1FE79787A341050FCAEE
```
