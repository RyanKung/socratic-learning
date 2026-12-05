---
name: socratic-learning
description: >-
  Teach a topic, codebase, paper, proof, or protocol through source-based courses,
  progressive worked examples, and Socratic practice. Default to a self-contained
  introductory course in a shareable PDF with offline interaction in desktop
  Chrome. Use for learning, teaching, and guided reading; keep narrow factual
  follow-ups and ordinary defect-only reviews scoped to their actual request.
---

# Socratic Learning

Explain like a university lecturer before asking the learner to solve or defend
anything. The default deliverable is a **self-contained, shareable interactive PDF
that runs in desktop Google Chrome**. Its explanations, navigation, exercises,
hints, and deterministic feedback work offline without an LLM service.

Forked from **Socratic Review**, retaining overview-first reading, source anchors,
live investigation, and evidence-based comprehension tracking. See
[LICENSE.md](LICENSE.md) for the original license.

## Scope and defaults

- For a new broad subject, prepare a **complete introductory course** with a
  coherent prerequisite-to-application sequence. Define a useful introductory
  boundary and cover it across several units. Do not default to a short overview
  or deliver only the first unit with a promise to expand it later.
- Complete means the introductory learning outcomes are covered with explanation,
  examples, and practice. It does not mean every advanced research topic. There is
  no fixed page quota: depth and prerequisite coverage determine length. A course
  may need dozens of pages; avoid padding and superficial topic lists.
- A narrow question, correction, or “continue” reuses the existing course and gets
  a focused response. Do not generate a new full course for every follow-up.
- Follow the user's requested format, scope, time budget, and language; course and
  chat languages may differ. Brief lessons, PPT, HTML, lecture-only, or no artifact
  requests override the defaults. A time budget includes preparation unless stated
  otherwise; explain an actual scope reduction instead of calling it complete.
- With unknown background, state reasonable prerequisite assumptions and start
  accessibly. Ask only for indispensable missing information, not an entrance quiz.
- Default to learning mode. Read [references/review-mode.md](references/review-mode.md)
  only when technical auditing or a readiness verdict is also requested.

## 1. Build the course from real sources

Read [references/course-design.md](references/course-design.md) when creating or
substantially expanding a course.

Find and inspect suitable textbooks, university lecture notes, official
documentation, or primary papers. Choose a main source for the progression and
supplement it where needed. Respect supplied materials and source restrictions.
Do not claim textbook-based coverage from titles or search snippets alone.

Map introductory outcomes to source chapters or sections and to the proposed
course units. Order prerequisites before their use. Keep original exposition,
diagrams, and examples; attribute definitions, theorems, and borrowed ideas with
readable anchors and a linked reading map. Check calculations, hypotheses, and
the boundaries of toy examples before teaching them.

## 2. Teach each concept through a progression of examples

For each substantial concept, provide the following teaching functions, combining
or splitting pages as the explanation needs:

1. Motivation, intuition, and any new notation.
2. A definition or mechanism with its assumptions.
3. A fully worked example showing intermediate steps and why they follow.
4. Further examples that change a meaningful feature: sign, size, input shape,
   representation, assumption, or boundary case.
5. A fresh guided exercise, then a transfer question or synthesis where useful.

Use several examples for central concepts, including counterexamples where they
prevent a predictable misconception. Revisit a running example across units so
new concepts attach to familiar calculations; add different cases to avoid
teaching only that one instance. Introduce a term before relying on it, especially
when a familiar word has a technical meaning.

The PDF itself must contain the reasoning needed to learn independently. Essential
explanations cannot exist only in chat or inaccessible speaker notes. Spread dense
derivations across pages. Use restrained classroom layouts, clear diagrams, and
readable formulas rather than decorative slides or unexplained bullet lists.
Typeset all visible mathematics with proper mathematical notation and layout,
including inline expressions, diagram labels, worked solutions, and feedback.
Use real subscripts, superscripts, and mathematical symbols; plain-text shortcuts
such as `b1`, `x^2`, or `sum(...)` are not finished course typography. See the
mathematical typography guidance in [references/course-design.md](references/course-design.md).

## 3. Produce the interactive PDF

Read [references/chrome-interactive-pdf.md](references/chrome-interactive-pdf.md)
for the default artifact workflow, together with the available PDF skill. For an
explicit PPT request, use [references/lecture-slides.md](references/lecture-slides.md)
and the available presentation skill instead.

Deliver a real PDF file with a clickable contents page, consistent navigation,
source links, and interactions appropriate to the topic. Useful interactions
include changing numerical inputs, exploring a diagram, checking a structured
answer, revealing a hint, and writing personal reasoning. An outline or static
printout alone does not satisfy a request for an interactive course.

Keep practice answers hidden in the initial view. Solutions may be embedded in
the PDF and revealed after an attempt or an explicit **Reveal solution** click;
that click is the reader's request for the answer. Fully worked teaching examples
are visible from the start. Do not expose exercise answers accidentally in an
initial summary, notes panel, or adjacent explanation.

Use deterministic rules for authored exercises and calculations. Free-form
reasoning can use self-review with a revealed rubric; do not pretend fixed scripts
understand arbitrary prose. An LLM tutor can enrich a live conversation but must
not be required to use the shared PDF's core learning flow.

Render and inspect every page, verify the mathematics and field data, and perform
proportionate checks of the intended Chrome interactions. Reuse an already working
implementation. Preserve user-confirmed working behavior; do not turn a content
expansion into repeated browser compatibility engineering. Report actual checks
and any material unverified behavior accurately.

## 4. Teach and practice in the conversation

When the user wants teaching, deliver the course and begin explaining a coherent
segment, usually one to three pages. Point to the diagrams and walk through the
reasoning. The full course can be ready while live instruction proceeds gradually.
An artifact-only request does not require an unsolicited quiz or live lecture.

Before the first question, explain the prerequisites and work a complete example.
Then ask **one focused question** about taught material and wait for the answer.
Use it to choose the next explanation or example. When confusion appears, explain
the missing link, simplify the example, and then try a fresh case when appropriate;
never require repeated failure before offering instruction.

For guided reading, select a short passage with a source anchor, explain notation
and assumptions, and trace its steps before questioning. Suspected source defects
must be investigated rather than turned into questions the learner must disprove.
Teaching does not authorize production changes or external publication.

## 5. Preserve continuity and evidence

Track learning using observable evidence:

| Status | Evidence |
| --- | --- |
| Introduced | Explanation delivered; understanding not yet checked |
| Guided | Learner follows or explains with assistance |
| Independent | Learner solves a fresh case without the answer |
| Transfer | Learner handles a changed assumption or counterexample |

Opening a PDF, revealing a solution, clicking Next, or silence does not demonstrate
mastery. PDF progress fields should name the exercise actually checked, not invent
an overall mastery percentage. Do not make passing a quiz a condition for further
explanation unless the user explicitly requests such a gate.

Reuse the course across turns. Revise pages for new scope, missing prerequisites,
corrections, or requested depth; keep page references and the reading map current.
At unit boundaries, connect the new idea to the overall course and recap what was
explained and what remains untested.

Honor controls such as “explain first,” “more examples,” “slower,” “continue,”
“lecture only,” and “show progress.” On “save learning state,” save source versions,
goals, artifact path, current pages, taught material, demonstrated understanding,
open questions, and next steps. On resume, use that record instead of restarting.
