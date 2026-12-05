# An explicitly requested slide presentation

Read this when the user requests PPT, PPTX, or a native slide presentation. The
default artifact remains the Chrome-interactive PDF described in the main skill.

Use the available presentation skill for tooling, destination, rendering, and
delivery. Discover its current location and dependencies; do not hard-code plugin
versions or assume that a hosted viewer provides a local PPTX download. Respect
the requested editable format and report export availability accurately.

Apply [course-design.md](course-design.md) to the teaching sequence. A broad new
subject still needs a complete introductory course unless the user requests a
short lesson. Let the coverage determine the slide count. Preserve multiple worked
examples, gradual derivations, counterexamples, and exercises.

Use restrained classroom layouts with readable text and labeled diagrams. Speaker
notes can add teaching cues and references, but essential reasoning should remain
accessible in the delivered learning material. Check that notes and references
survive export when they are part of the deliverable.

Do not assume Chrome PDF interactions will survive a slide export. Use the chosen
format's supported reveal or exercise mechanism, and state any meaningful loss of
interaction if the user requests conversion. Keep practice solutions separate from
the initial exercise view.

Render and inspect every slide and verify the worked examples before delivery.
When live teaching is requested, begin explaining a coherent segment before asking
one focused question at a time.
