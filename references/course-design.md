# Designing a complete introductory course

Read for a new course or a substantial expansion. Apply this pedagogy to the
default interactive PDF and to any explicitly requested alternate format.

## Source spine and scope

Choose an introductory boundary that can be taught coherently. Identify what a
learner should be able to explain, calculate, or apply at the end, and the minimum
prerequisites. For a broad subject, cover the complete introductory sequence;
reserve advanced material for a clear onward reading route.

Prefer an accessible textbook or university course as the main sequence. Add
primary papers for specific results and official documentation for technical
systems. Inspect the actual relevant chapters or sections. For a codebase or
single paper, its owning sources supply the spine; do not force an unrelated
textbook curriculum onto a focused reading task.

Maintain a compact authoring map:

| Outcome | Prerequisites | Source anchor | Worked cases | Practice | Course pages |
| --- | --- | --- | --- | --- | --- |
| Observable skill | Previously explained ideas | Chapter/section/version | Gradual examples | Fresh application | Assigned during layout |

This map checks coverage; it is not a substitute for teaching content. Distinguish
full proofs, proof sketches, theorem statements, and intuition. Include the
assumptions needed to use a result. Verify original numerical examples independently
when practical. Cite sourced ideas without copying large passages or textbook
pages into the course.

## Progression inside a unit

Start from a motivating question, introduce the necessary language, then explain
the mechanism. Make the worked-example ladder do real teaching:

- **Entry case:** small numbers or a simple structure; show every important step.
- **Variation:** change one feature and explain what carries over or changes.
- **Boundary/counterexample:** reveal where an attractive shortcut or intuition fails.
- **Guided practice:** a fresh input using the explained method, with optional hints.
- **Transfer:** connect ideas or change an assumption after sufficient preparation.

Use multiple worked cases for the main concepts. Avoid increasing the page count
by repeating a definition or listing more unexplained terminology. A running
example across units reduces the learner's bookkeeping, while independent examples
test whether the idea generalizes.

For an introduction to a mathematical subject, a useful route is concrete objects
and computations, definitions and structure, geometric or conceptual properties,
computational problems, elementary algorithms, and applications. Adapt this route
to the source material rather than requiring these exact chapter names everywhere.

## Classroom pages that work without a lecturer

Use a landscape lecture layout, consistent notation, high contrast, and diagrams
with labels. Each page should have one main teaching purpose. Put the equation,
its intermediate transformations, and the reason for each non-obvious step within
the readable course, not only in speaker notes or chat.

Define technical vocabulary before using it in a derivation or substantive
explanation; roadmap headings may name topics that will be introduced later.
For an ambiguous term, give its meaning in this course and connect it to a familiar
operation. Explain diagram conventions, including which point set is being shown,
what colors mean, and whether a picture is an example or an argument.

Open with goals and a clickable unit map. End units with a synthesis and exercises.
Finish with a glossary, source-to-unit reading map, and a small next-study route.
Attach readable source anchors near definitions, algorithms, and theorem claims.
Use original explanatory wording and original or appropriately attributed figures.

## Mathematical typography

Use consistent, professionally typeset notation throughout the artifact, including
inline formulas, tables, plots, hints, and revealed solutions. Set indices and
powers as true subscripts and superscripts; use the appropriate Greek letters,
relations, set symbols, inner products, norms, and operator names. Give fractions,
roots, sums with limits, and matrices their mathematical structure when needed
for legibility. Use scalable delimiters and align multi-step derivations.

Choose notation deliberately: distinguish an index from a power, a vector from
its coordinate, and a transpose from an inverse. Keep notation consistent with
the definitions and introduce unfamiliar symbols. Do not mechanically substitute
characters in prose or program code. Literal syntax belongs in code examples or
input-format instructions; it is not a substitute for typeset displayed mathematics.

Reserve enough space for the formula's full height and depth. Prefer an extra
line or page over shrinking subscripts or compressing a derivation until it is
hard to read. Check the exported artifact, not only its authoring source.

## Exercises and solutions

Exercises follow instruction; they do not replace it. Keep the teaching example
and the later problem distinct. Provide optional hints in stages and explanations
for common errors. Reveal complete solutions on an explicit click, without making
the reader fail repeatedly first. Hidden answers are a teaching affordance, not
protection against a reader inspecting the file.

In a static format requested by the user, place exercises and solutions separately
and make their location clear. In the default PDF, initially hide solutions while
keeping worked teaching examples visible. For free-form proofs or explanations,
offer a rubric or model reasoning for self-review rather than unreliable keyword
grading.
