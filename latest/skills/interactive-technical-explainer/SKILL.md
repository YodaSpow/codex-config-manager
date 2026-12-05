---
name: interactive-technical-explainer
description: Explain and compare technical architectures using native in-chat visuals, diagrams, calculators and simulations; create portable standalone interactive HTML when requested. Use for infrastructure, storage, networks, software systems, workflows and technical trade-offs.
---
# Interactive Technical Explainer

## Objective
Make a technical mechanism understandable, testable and useful for a decision. Do not merely decorate prose. Adapt to the user's domain and existing constraints.

## Workflow
1. Establish the decision, assumptions, audience and relevant alternatives from conversation. Ask only essential missing questions.
2. Verify changing or vendor-specific claims against primary sources; distinguish vendor statements, established technical facts, assumptions and your own design proposals. Record version/date and links. Never imply untested compatibility or performance guarantees.
3. Lead with the practical difference, then explain the mechanism step by step. Separate physical architecture, logical layers and operational constraints.
4. Build a visual comparison using supported native chat graphics when available. Use consistent labels, scale, legend and colors; label data, control, parity or other roles explicitly. Prefer side-by-side or vertically stacked diagrams with equivalent examples.
5. Add an interactive calculator only if input changes have meaningful consequences. Use documented formulas, correct units, valid ranges, sensible defaults, and live derived results. Add a simulation when useful, with explicit state transitions and limitations. Do not claim to model real reliability or benchmark performance without evidence.
6. Include a compact comparison table, practical recommendation, caveats and next verification steps. Preserve user priorities rather than assuming speed, cost or reliability dominates.
7. When asked for HTML, create a complete standalone local file with embedded CSS and JavaScript, no external libraries or tracking, responsive layout, keyboard-accessible labelled controls and source links. Do not promise native chat interactivity if the current surface does not support it; use a static diagram/table or HTML fallback instead.
8. Validate calculations at defaults and boundaries; ensure controls update every dependent output, diagrams agree with text, invalid values are rejected or clamped, and all source claims are supported. Disclose untested features and limitations.

## Presentation pattern
- Concise title and decision summary.
- Mechanism diagrams with shared legend.
- Concrete scenario and capacity/cost/performance metrics where supported.
- Interactive controls and scenario simulation where useful.
- Comparison table and recommendation.
- Sources, assumptions, compatibility requirements and limitations.

## Visual design
Use restrained colors, clear hierarchy, readable labels, sufficient contrast, responsive layouts and text alternatives. Never rely on color alone. Avoid unnecessary visual decoration, stock imagery, and false precision. For voice, explain the key takeaway separately from the visual artifact.

## Example
See references/raid-explainer.html for a self-contained example. It demonstrates parity layouts, storage capacity and failure tolerance, not a universal template for technical facts. Reverify vendor-specific information for future tasks.
