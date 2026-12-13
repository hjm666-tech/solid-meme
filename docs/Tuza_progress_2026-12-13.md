# Tuza research progress: 2026-12-13

## Headline

- Codegree-nine remains complete at `15471/15471`.
- Codegree-eight root 301 is now contact-complete.
- Codegree-eight complete roots in this programme: `298, 301`.
- Codegree-eight census: `408/424 = 96.23%`.
- The 18 original gap roots are now 8/24 established.

## Second structural layer

The first leaf layer reduced 77,518 of 140,900 hard states.

The new one-triangle layer uses cover/deletion overlap and a restricted
robust-edge domain. It is verified for 18,446 of the 63,382 first-layer
exceptions:

```json
{"roots": 18, "verified": 18446, "result": "PASS"}
```

Combined state-domain reduction:

\[
(77518+18446)/140900
=95964/140900
\approx68.11\%.
\]

Remaining states after the two state-level layers:

\[
44936.
\]

## Root 301 is complete

Root 301 has 6,080 hard states:

- 5,178 contact-leaf reductions;
- 902 robust one-triangle reductions;
- `6080/6080`.

Independent replay:

```json
{"root":301,"states":6080,"leaf":5178,"one_triangle":902,"contact_complete":true,"result":"PASS"}
```

## Root 318: exact 28-pair residual

State-level layers:

- 757 contact-leaf states;
- 270 one-triangle exception states;
- 178 residual states.

The 178 residual states have

\[
178\cdot179/2=15931
\]

unoriented pairs. Structured pair reductions solve:

| layer | solved pairs |
|---|---:|
| exact p2 | 12,646 |
| contact-deletion p3 | 2,225 |
| unrestricted p3 | 828 |
| contact-deletion p4 | 155 |
| contact-deletion p5 | 49 |
| total | 15,903 |

Exactly 28 pairs remain. Combined verifier:

```json
{"root":318,"states":1205,"leaf":757,"one_triangle":270,"residual_states":178,"pair_domain":15931,"pair_certificates":15903,"remaining_pairs":28,"result":"PASS"}
```

The 28 residual pairs are exactly all unordered pairs of seven special
states. This is a sharply defined finite obstruction boundary, not a claim
of irreducibility. Contact-p6 did not finish within the allocated search
window, and a 120-second HiGHS run on one self-pair remained unresolved.

## Root 423 pair progress

After state-level layers root 423 has 151 residual states and 11,476 pairs.

- exact p2 solves 1,746 pairs;
- contact-deletion p3 solves 1,215 pairs;
- total solved: 2,961;
- remaining: 8,515.

Both certificate layers independently replay:

```json
{"root":423,"verified":1746,"result":"PASS"}
{"root":423,"verified":1215,"result":"PASS"}
```

## Root 394 p2 progress

Root 394 has 396 residual states and 78,606 residual pairs. Exact p2 solves
22,326 pairs and leaves 56,280:

```json
{"root":394,"verified":22326,"result":"PASS"}
```

## Exact residuals after state-level reductions

| root | residual states | residual pairs |
|---:|---:|---:|
| 318 | 178 | 15,931 |
| 423 | 151 | 11,476 |
| 394 | 396 | 78,606 |
| 401 | 729 | 266,085 |
| 256 | 780 | 304,590 |
| 371 | 853 | 364,231 |

## Next research target

1. Prove a new structural reduction for the seven-state complete residual
   clique of root 318.
2. If no current-model reduction exists, formulate the exact obstruction
   statement for those 28 pairs.
3. Transfer the successful p2/p3 pipeline to root 423 and root 394 only where
   residual shape suggests it.

## Scope

This checkpoint does not claim:

- root 318 or root 423 complete;
- all 424 codegree-eight types;
- the full maximum-degree-eleven theorem;
- a new universal Tuza coefficient.

## Archive

```text
Tuza_structured_reductions_v1.2.0.zip
SHA-256 85570AC6F3CCA1014898DC309E78AA78863DBD7BE5CFD8535EA027C817F2EC69
```
