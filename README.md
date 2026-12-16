# Contact-complete codegree reductions for Tuza's conjecture

This repository records exact local reductions arising in the
maximum-degree-eleven programme for Tuza's triangle packing-covering
conjecture.

**Public repository:** https://github.com/HJM666-TECH/solid-meme

The work builds on:

- Scott Schubr, *Local reductions at edge codegrees eight and nine for Tuza's
  conjecture*, DOI `10.5281/zenodo.24764111`.

## Final census

### Codegree nine

All six baseline gap roots are complete:

```text
32, 1903, 1906, 6186, 10272, 10273
```

- 6 no-private base graphs;
- 804 one-private cases;
- 94,651 two-private contact-pair certificates;
- census: `15465/15471 -> 15471/15471`.

### Codegree eight

All 18 baseline gap roots are complete:

```text
256, 298, 300, 301, 318, 362, 365, 371, 394,
401, 409, 411, 412, 417, 418, 419, 422, 423
```

- census: `406/424 -> 424/424`;
- 17 standard roots: 111,833,555 residual-pair certificates;
- root 298: 44 reusable templates covering 34,171 pair orbits;
- final state layers: 77,518 leaf states and 18,446 robust
  one-triangle states.

Thus all 24 roots omitted by the baseline certificate census are now
established in the baseline contact-family model.

## Method

The final construction uses the full reducible-edge model. If \(X\) hits
every triangle and \(\mathcal P\) is an edge-disjoint triangle packing with
\(|X|\le2|\mathcal P|\), put all packed edges outside \(X\) into the
deletion set \(F\). Then \((F,\mathcal P,X)\) is a valid reduction.

The search progressively applies:

1. contact-edge and private-edge leaf reductions;
2. robust one-triangle reductions with cover/deletion overlap;
3. structured p2-p5 searches where useful;
4. greedy cover-plus-packing reductions;
5. solver-free exact replay, including complete contact-domain coverage.

## Final version

Version `2.0.0` records the final `424/424` and `15471/15471` census.

Primary documents:

- `docs/Tuza_final_report_2026-12-16.md`;
- `docs/root_completion_manifest_final_2026-12-15.json`;
- `docs/final_certificate_index.json`;
- `v2.0.0` release asset: `Tuza_final_audit_v2.0.0.zip`.

The complete raw certificate archive is 59.755 GB (2,156 files) and is
kept outside GitHub at `D:\Tuza_research_2026-12-14`. The release audit
bundle includes the final report, manifests, the complete 2,156-file
size index, state-level evidence, and replay tooling.

## Scope and limitations

This repository does not claim:

- a from-scratch formalization of every step in the maximum-degree-eleven
  programme;
- a new universal coefficient for Tuza's conjecture;
- a solution of Tuza's conjecture;
- journal peer-reviewed status.

The completed result is a finite local-reduction contact census in the
baseline paper's model.

## History

- `v1.0.0`: initial codegree-nine/root-298 package; root-256 claim
  subsequently retracted;
- `v1.1.0`: correction and leaf-reduction release;
- `v1.2.0`: robust one-triangle layer and root-301 completion;
- `v1.3.0`: root-318 completion;
- `v2.0.0`: final codegree-eight `424/424` and codegree-nine
  `15471/15471`.

AI tools assisted with certificate generation, code, and exposition. The
human author remains responsible for the mathematical claims.
