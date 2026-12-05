# Socratic Learning

An AI agent skill for self-study, maintained by [Ryan Kung](https://github.com/RyanKung) for [RIST Education](https://rist.edu.rs/education/).

The skill asks an assistant to explain concepts and work through examples before asking you a question. It supports guided reading, practice, and learning records. It can also help an assistant prepare courses from textbooks, lecture notes, papers, or code.

This repository contains Markdown instructions and references, plus an agent display configuration. There is no installer script or bundled executable. Read [SKILL.md](SKILL.md) to see the instructions your assistant will receive.

## Install

For an agent that supports `SKILL.md` packages, clone this repository into its configured skills directory. For the Codex skills directory used by this kit:

```sh
git clone https://github.com/RyanKung/socratic-learning.git ~/.codex/skills/socratic-learning
```

If you already have a `socratic-learning` directory, compare it with this repository before replacing it. Keep `SKILL.md`, `references/`, `agents/`, and `LICENSE.md` together. Start a new session after installation so the agent can discover the skill.

Other agents may use a different skills directory or invocation syntax. An AI account or model connection comes from your chosen host; this repository does not provide one. The host may need additional PDF or presentation tools when you ask it to create those formats.

## Study an existing course

Give the assistant a course PDF, notes, or a source you want to understand, then invoke the skill. For [LT001: Introduction to Lattice Theory](https://rist.edu.rs/education/lattices/), attach the [48-page course PDF](https://rist.edu.rs/education/lattices/materials/LT001-interactive.pdf) and ask:

> Use $socratic-learning with the attached LT001 course PDF. Reuse this course. Begin with pages 3–7. Explain the notation and a worked example, then ask me one question at a time. Keep exercise solutions hidden until I ask for them.

You can ask for “more examples,” “slower,” “lecture only,” or “continue.” To resume later, ask the assistant to save a local learning record with the source, current pages, practiced material, open questions, and next step.

The LT001 PDF can be studied without an AI assistant. Its offline activities target desktop Google Chrome; support for forms and scripting varies between PDF viewers.

## Create a course

For a new topic, give the assistant your learning goal and any preferred sources:

> Use $socratic-learning to prepare an introductory course on lattice geometry from the linked university lecture notes. Assume I know basic vectors. Include worked calculations and guided exercises, then teach the course one segment at a time.

The skill defaults to a self-contained PDF with offline exercises. Ask for another format, a narrower scope, or lecture-only guidance when that fits your goal. Course generation and PDF interactions depend on the assistant's tools and should be checked before sharing.

## Files

- [SKILL.md](SKILL.md): the teaching workflow and learning-state guidance.
- [references/course-design.md](references/course-design.md): source selection, prerequisites, examples, and mathematical typography.
- [references/chrome-interactive-pdf.md](references/chrome-interactive-pdf.md): interactive PDF workflow.
- [references/lecture-slides.md](references/lecture-slides.md): slide-based lessons.
- [references/review-mode.md](references/review-mode.md): optional technical review guidance.
- [agents/openai.yaml](agents/openai.yaml): display name and suggested invocation.

The repository contains no learner answers or progress history. Keep your own study records outside the installed skill. Check mathematical explanations and generated exercises against the supplied sources.

## License and attribution

The skill is derived from **Socratic Review**. Its original [MIT license](LICENSE.md), including the copyright notice for Joie, is preserved. This repository and its setup documentation are maintained by Ryan Kung. The skill's license does not change the terms of course PDFs or external readings.
