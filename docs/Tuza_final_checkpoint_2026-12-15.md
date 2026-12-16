# Tuza local-reduction census: final checkpoint

**Date:** 2026-12-15

## Final census

Codegree-eight is complete:

\[
424/424.
\]

All 18 baseline gap roots are closed:

```text
256, 298, 300, 301, 318, 362, 365, 371, 394,
401, 409, 411, 412, 417, 418, 419, 422, 423
```

Codegree-nine remains complete:

\[
15471/15471.
\]

Thus all 24 roots omitted by the baseline certificate census are now covered
in the stated contact-family model.

## Final root 365

Root 365 was the last open root:

- 27,224 hard states;
- 15,400 leaf states;
- 2,805 robust one-triangle states;
- 9,019 residual states;
- 40,675,690 residual pairs;
- all pairs have verified cover-plus-packing certificates;
- four-shard verifier result: PASS.

The final four shard totals are:

```text
10,168,923
10,168,923
10,168,922
10,168,922
```

summing to 40,675,690.

## Root 418

Root 418 is also fully closed:

- 15,409 hard states;
- 6,750 leaf states;
- 1,924 robust one-triangle states;
- 6,735 residual states;
- 22,683,480 residual pairs;
- four shards of 5,670,870 certificates each;
- independent verifier: PASS.

## Method

The final reduction construction chooses:

1. an edge set \(X\) meeting every triangle;
2. an edge-disjoint packing \(\mathcal P\);
3. \(|X|\le 2|\mathcal P|\).

All packed edges outside \(X\) are put into the deletion set \(F\). Because
\(X\) meets every triangle, every triangle meeting \(F\) is covered and
\((F,\mathcal P,X)\) is a valid reduction.

## Final storage

All heavy research data is on D:

```text
D:\Tuza_research_2026-12-14
```

Final size:

- 2,156 files;
- 59.760 GB.

Compatibility Junctions:

```text
E:\普瑞军\Tuza_research_2026-12-14
    -> D:\Tuza_research_2026-12-14

C:\Users\普瑞军\Documents\Codex\2026-12-03\ai-12-ai-3\
work\tuza-codegree-11\source\certificates
    -> E:\普瑞军\Tuza_research_2026-12-14\certificates
    -> D:\Tuza_research_2026-12-14\certificates
```

The C staging paths for roots 409, 411, 418, and 365 are also zero-size
Junctions into the corresponding D output directories.

Disk free space after final cleanup:

- C: 27.77 GB;
- D: 106.97 GB;
- E: 43.66 GB.

No Python or Robocopy processes remain, and all one-shot migration tasks were
removed.

## Verification status

- codegree-nine: 6 roots PASS;
- codegree-eight: 18 roots PASS;
- final root 365: 40,675,690/40,675,690 pair certificates PASS;
- final root 418: 22,683,480/22,683,480 pair certificates PASS;
- state-level layers: leaf and robust one-triangle reductions verified.

## Scope

This closes the finite local-reduction contact census in the baseline paper's
model. It does not independently formalize every upstream step of a complete
maximum-degree-eleven proof, prove a new universal coefficient for Tuza's
conjecture, or claim a solution of Tuza's conjecture.
