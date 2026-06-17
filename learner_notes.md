# Stretch Tue — Learner Notes

## Design decisions

**Stage 1 — Direct EXISTS:**
For the `type` predicate, I handled the reflexive case with a simple
`subject_id == object_id` Python check first, then a `[:SUBCLASS_OF*0..0]`
Cypher traversal as a fallback. For relationship predicates I template-substituted
the predicate string into the query only after validating it exists in
`SCHEMA_CONSTRAINTS`, keeping subject/object ids in `$param` slots at all times.

**Stage 2 — Hierarchical entailment:**
I used a single `[:SUBCLASS_OF*1..]` variable-length traversal (depth ≥ 1).
I kept Stage 1 and Stage 2 as two separate Cypher calls rather than a combined
`*0..` traversal. This makes the distinction between `"supported"` (depth 0) and
`"entailed"` (depth ≥ 1) explicit and avoids Stage 1 accidentally being shadowed.

**Stage 3 — Domain/range contradiction:**
I fetch labels on-demand per call using the provided `_labels_of` helper — two
calls per Stage 3 invocation (one for subject, one for object). No caching was
added; the eval set is small enough that the overhead is negligible, and caching
would add statefulness that could cause subtle bugs across test cases.

**Rejected alternatives:**
- Running Stage 3 before Stage 2: rejected because a valid hierarchical type
  claim would be incorrectly flagged as `contradicted` before the entailment
  path is checked.
- Using `*0..` in Stage 2: rejected because it would overlap with Stage 1's
  depth-0 case, making the two verdicts indistinguishable if Stage 1 were
  ever refactored.

## Eval-set behavior

| Class        | Precision | Recall | TP | FP | FN |
|--------------|-----------|--------|----|----|----|
| supported    | 1.000     | 1.000  | 20 |  0 |  0 |
| entailed     | 1.000     | 1.000  | 10 |  0 |  0 |
| contradicted | 1.000     | 1.000  | 10 |  0 |  0 |
| unsupported  | —         | —      |  0 |  0 |  0 |

All 17 autograder tests passed. The cascade achieved perfect precision and
recall across all three gated classes on the 40-claim eval set
(20 supported, 10 entailed-only, 10 contradicted).

**Hardest class:** `entailed` — the recall gate requires correctly walking the
`SUBCLASS_OF` chain at depth ≥ 1. If the traversal direction were reversed
(`<-[:SUBCLASS_OF*1..]`) the stage would silently return no paths and every
entailed-only claim would fall through to `"unsupported"`, collapsing recall to 0.

**Surprising behavior:** No individual claim produced an unexpected verdict once
the cascade ordering was locked in. The clearest potential confusion point was
a claim like `(recipe:X, OF_CUISINE, cuisine:asian)` where the direct edge
exists — Stage 1 fires immediately and Stage 3 never runs, which is correct.

## Abstention boundary

The critic should return `"unsupported"` whenever none of the first three stages
can make a positive commitment — the graph simply has no evidence either way.
This is the open-world assumption: absence of a fact in the graph does not mean
the fact is false, it means the graph does not know.

Over-flagging `"contradicted"` is worse than abstaining because `"contradicted"`
carries a confidence of 0.8 and a strong semantic commitment: it asserts the
claim is *structurally impossible* given the schema. If the critic fires
`"contradicted"` on a claim that merely lacks evidence, it is making a false
accusation with high confidence. That error is harder to recover from downstream
than a cautious `"unsupported"` (confidence 0.5), which signals uncertainty
and invites further investigation rather than closing the door.
