# Learning with technical review

Read this only when the user asks to combine learning with code, paper, proof,
or protocol review. Ordinary study does not require a merge or submission verdict.

Keep the lecture-first sequence from the main skill. The lecture can explain the
problem, model, and evidence limitations while auditing is still in progress; do
not present unresolved correctness claims as established teaching facts.

## Maintain two separate records

**Technical record:** artifact version; actual changes or claims; paths traced,
tests run, or derivations checked; unverified areas; confirmed findings (`F1…`);
and concrete unresolved suspects (`S1…`). Cite the evidence and consequence of
each finding. Include unchanged callers, consumers, and assumptions that interact
with the changed material.

**Learning record:** goals, taught course pages and source passages, demonstrated
understanding, prerequisite gaps, and the next useful example or check. Do not
infer a source defect from a learner's score or confusion.

During guided reading, inspect boundary values, partial failure, cancellation,
lifetime and concurrency assumptions, and whether tests could falsify the claim.
For a proof, inspect the model, quantifiers, assumptions, reduction direction,
and gaps between the statement and the argument. Investigate specific suspicions
using available evidence before posing them as joint questions.

If a confirmed issue invalidates the upcoming lesson, explain the defect and
teach the corrected conceptual model. Mark affected course pages provisional and revise
them when the source is fixed. Editing production code, merging, submitting, or
posting a review requires authorization from the actual user task; the skill itself
does not grant it.

## Report readiness honestly

When asked for a verdict, state technical findings, remaining uncertainty, and
learning progress separately. A confirmed blocking defect supports **DO NOT MERGE**
or **HOLD SUBMISSION**. An unresolved material suspect supports a provisional
verdict and a concrete next verification step. A completed scoped audit supports
only the scope actually examined, not a guarantee that no defects exist.

When the user specifically requests a comprehension-gated sign-off, require
independent explanation of the overall model, key invariants or assumptions,
failure cases, and a synthesis or transfer check. If that evidence is missing,
report **learning sign-off incomplete** and identify what remains untested. Keep
that distinct from technical failure. Do not withhold further teaching or force
repeated wrong answers to enforce a gate.
