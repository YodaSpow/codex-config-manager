---
name: document-signposting
description: Make human-facing text easier to navigate without rewriting its substantive content. Use for semantic Markdown signposting, maintaining an established project profile as content grows, or formatting-only corrections to spacing, indentation, continuation alignment, wrapping and containment. Preserve accepted presentation details cumulatively and return the treated Markdown. Not semantic compression, graphic design, page-layout machinery or publishing.
---

# Document Signposting

**Version:** 0.5 · **Updated:** 23 November 2026

## Purpose

Make technically complete human-facing Markdown easier for a person to recognise, scan and want to read. Add or reconcile only the scaffolding needed to expose sections, transitions, roles and reading routes, and maintain that structure as content grows. This changes Markdown bytes, not the source's substantive wording, meaning or order unless separately authorised.

This is text signposting and presentation fidelity for Markdown documents, callouts and ordinary chat-style prose.

## Invariants

- When wording is fixed or the task is formatting-only, freeze every word, punctuation mark, meaning and order unless a wording change is explicitly authorised.
- For additive signposting, preserve every substantive source line verbatim and in order. A requested line-break or indentation correction may change presentation syntax, never the underlying words or instruction boundaries.
- Preserve existing bullets, links, code, emphasis and surrounding visual grammar unless the named presentation change explicitly replaces that property.
- Do not summarize, compress, clarify, correct, or reinterpret the source.
- Do not merge or split substantive instructions.
- Treat accepted corrections cumulatively: change only the named property and carry every other accepted property forward until the operator explicitly replaces it.
- If the requested hierarchy would require changing meaning or order, stop and surface that boundary instead of silently editing the source.

## Signposting layers

For an authorised hierarchy treatment, use only the layers the source genuinely needs. New headings and labels are structural additions, not permission to edit source prose:

Work from the supplied document and its established conventions by default; no repository invocation paragraph or profile file is required. Discover and preserve heading levels, emoji use, divider placement, group spacing and attached signposts as content evolves. Place authorised additions in their matching group. Honour genuine local exceptions or strict house styles without requiring projects to repeat this method or making one project's pattern universal.

1. **Major sections:** add meaningful level-two headings, with a subject-relevant emoji where appropriate for the audience.
2. **Sub-signposts:** add short bold labels above coherent groups within a major section; use relevant emojis when they aid navigation.
3. **Section dividers:** add `---` between major sections so their boundaries are visually unmistakable.

The compact sub-signpost pattern is:

```markdown
**📚 Canonical foundation**
- Existing instruction remains exactly as written.
```

For this compact sub-signpost treatment, keep the label directly adjacent to its content without a blank line; keep normal separation between complete subdivisions. This pattern does not override an operator-selected spacing contract in another treatment.

When a selected compact label must sit on its own line immediately above ordinary prose, use an explicit Markdown hard break; a plain source newline may leave the label and prose on the same line. Preserve an existing effective break rather than adding a second one. A following native list is a separate block and does not need that break.

The major-section pattern is:

```markdown
## 🧭 Product purpose and scope

**📚 Canonical foundation**
- Existing instruction remains exactly as written.

---

## 🧩 Roles and responsibilities
```

## List constructions

- **Native Markdown lists** express sibling and nested items through list syntax. Use them when semantic list structure is the selected treatment.
- **Literal markers and non-breaking indentation** retain selected marker characters and authored line starts. They may lose list semantics for assistive technology and vary across fonts and widths; leading spaces alone do not guarantee hanging alignment after soft wrapping.
- Before changing structure, identify the selected treatment from the request, accepted artifact and surrounding grammar. Preserve that choice; do not silently convert one construction to the other. If the choice remains material and unresolved, clarify it. Make relevant accessibility or portability trade-offs legible rather than optimising appearance alone.

## Cumulative presentation method

1. **Read and retain.** Read the supplied material and use the task's fixed wording, surrounding grammar, selected construction and accepted presentation properties.
2. **Apply the named delta.** For hierarchy work, identify honest existing groups and add proportionate labels without new claims. For a correction, retain the last accepted layout and change only the requested property. Do not reformat the whole passage from memory.
3. **Return the treatment.** Supply the treated Markdown in the requested destination. Carry accepted properties forward into later corrections.

### Presentation construction

- **Spacing:** use breathing room between complete role blocks and ordinary line-leading inside each label/continuation block. Preserve accepted properties, not incidental defects in an earlier draft. Use blank lines to separate complete groups, rather than stacking empty lines for extra space.
- **Role blocks and vertical rhythm:** where the selected treatment separates semantic roles, give each its own recognisable block: breathing room before the role, a bold label on its own line, its aligned continuation beneath, then breathing room before the next role and the separate closing statement. Avoid a compact indented ladder or a paragraph-sized gap inside one label/continuation block.
- **Lists and hanging alignment:** retain sibling list depth and the selected marker and label placement. Use the chosen construction's continuation indentation beneath the item's text when requested, rather than beneath its bullet or at the document margin.
- **Wrapping and containment:** distinguish normal responsive wrapping from authored hard breaks. Do not hard-wrap text to mimic one viewport; preserve requested semantic breaks. Keep text and markers inside an intended callout; avoid accidental nested lists or code blocks.
- **Closing line:** release a requested separate closing statement from the bullet grouping's indentation and list syntax. Retain callout containment if that was accepted.
- **Surrounding grammar:** ordinary prose stays ordinary prose; an existing callout stays contained. Do not force a callout, emoji, divider or fixed ownership template onto every request.

## Teaching reference

Use [what good looks like](references/what-good-looks-like.md) when selecting or reproducing a treatment. It supplies semantic hierarchy, a local-profile example, compact prose labels and an exact role-block construction. Literal dots and non-breaking indentation are one selected treatment, not the entire capability or a universal template.

Keep substantive wording changes distinct from the signposting treatment.
