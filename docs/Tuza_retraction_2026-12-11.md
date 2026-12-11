# Retraction and corrected scope: 2026-12-11

## Retracted claims

The following claims are withdrawn:

1. codegree-eight root 256 is contact-complete;
2. all 18 codegree-eight root types omitted by the baseline census are
   contact-complete;
3. the codegree-eight census is `424/424`.

The invalid artifacts and generated reports are not part of version `1.1.0`.

## Cause

The ordinary codegree-eight generator represented one endpoint's two private
vertices by `10,11`. It then applied the same `10,11` representation to the
second endpoint's contact state, instead of placing that state on the correct
private vertices `12,13`.

The old verifier reconstructed only the edge masks stored by the generator.
It therefore replayed internally consistent certificates for the wrong graph
family but did not check that the stored masks covered the actual two-endpoint
contact domain.

## New coverage check

The corrected verifier builds both endpoint positions explicitly:

```text
endpoint 0 private vertices: 10, 11
endpoint 1 private vertices: 12, 13
```

It then enumerates or characterizes the complete actual pair domain and
checks that every case is covered by a valid certificate.

Under this check, the stored root-256 and root-318 masks fail immediately at
the expected unique-local-graph count. Their old self-consistency PASS does
not establish contact completeness.

## Results that remain valid

The codegree-nine result is independent of the faulty codegree-eight mask
construction. The verifier uses `instance(h,left,right)`, which places the
left and right private contacts on vertices `11` and `12` respectively.

Replay results:

```json
{"roots": [32, 1903, 1906, 6186, 10272, 10273], "result": "PASS"}
{"one_private_cases": 804, "result": "PASS"}
```

Thus the six codegree-nine root types remain complete at `15471/15471`.

Codegree-eight root 298 also remains valid. Its verifier uses the correct
`graph_of(h,a,b)` construction and covers all 34,171 contact-pair orbits
with 44 templates.

## Corrected status

- codegree nine: `15471/15471`;
- codegree eight: at least `407/424`;
- all 24 baseline gaps: 7 are established by this repository;
- full maximum-degree-eleven programme: not claimed;
- new universal Tuza coefficient: not claimed.

## Partial structural finding

For a codegree-eight state, a contact edge whose contact mask contains an
isolated vertex in the common-neighbor graph gives a one-triangle reduction:
delete the contact edge, pack its unique triangle, and cover the other two
edges.

This leaf rule verifies on 254 of the 560 representative hard states for root
423. The remaining 306 exceptional states do not have this simple witness;
sampled exceptional pairs also show substantial MILP difficulty. Therefore
the leaf rule is recorded as a partial reduction, not as a root completion.
