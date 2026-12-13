---
aliases:
  - Connection details and evidence
tags:
  - kplex-help/reference
  - kplex/relationships
  - kplex/evidence
Friend:
  - "[[Relationship sources and inference]]"
  - "[[Graph Lenses]]"
  - "[[Release 0.4.4]]"
  - "[[Release days]]"
Previous:
  - "[[Drag drop and reclassify]]"
Next:
  - "[[Unlink and delete]]"
Related:
  - "[[Remove one relationship source]]"
  - https://www.youtube.com/watch?v=H57KlM7wq1w
learningMode: read
sessionSize: short
kplex-id: 2dc2dd89-8812-42e0-9c68-2044683385a8
---
# Connection details and evidence

Does a connection look surprising? Open Connection details to see which note, property or link supports it before making an edit.

![[Screenshot - Connection ontology context menu.png]]

*Desktop. A connection with editable ontology offers Change ontology directly in its menu.*

The details show the resolved relationship, active ontology and source occurrences together. **Go to source** opens the exact occurrence when available. Repeated evidence from the same location appears once.

![[Screenshot - Connection details toolbar.png]]

*Desktop. The toolbar holds the add, replace, visibility and appearance actions. The Guide property and the Markdown link each appear in the source list.*

## Define or change a relationship

- For an inferred connection, choose **Define relationship** in the connector menu or use the **+** button in details. Choose any of the six directions, then select a field and where to save it. The original link stays in place.
- For a single editable YAML declaration or a matching reciprocal pair, choose **Change ontology** in the menu or use the **Replace** button in details. The editor starts in the current direction. Choose another direction or field and review the change before saving. A Markdown note can define an eligible connection to an attachment or URL.
- The **+** button on a defined connection adds another declaration. If several declarations conflict, details explains the conflict and shows the sources you can review or remove before replacing the ontology.

K-Plex can replace ontology in YAML frontmatter. If a relationship property is written in the Markdown body, details shows a hint and **Go to source** opens the text for editing. The pencil beside a field edits its configured name or description.

The visibility and style buttons sit with the other connection actions. **Hide connection** opens the form where you choose the owning note and Hidden property. The form can set up the first Hidden property when you save.

This is especially important when one edge is supported by several links or fields. A graph edge is a resolved view; evidence tells you what you would actually be editing.

**Date edges:** Connection details can identify a `Date` source. Its scalar date value is not a list of physical wikilinks that K-Plex can directly relink or unlink; edit the native Date property in the original note. See [[Date properties and daily notes|Date properties and daily notes]].

## Remove only the source you mean to change

From **Connection details…**, an eligible frontmatter relationship source can now be **removed individually with confirmation**. This does not mean all evidence for the visible edge will be deleted. The action revalidates the source before writing, so an edited or replaced property occurrence is not removed based on a stale snapshot.

Use [[Remove one relationship source|Remove one relationship source]] for a practical walkthrough. Inferred-only evidence remains different from an editable frontmatter declaration.

## Move a property to the other note

An eligible property source offers **Flip owner** alongside Edit and Go to source. This moves just that selected field-to-target declaration to the other Markdown note, using its inverse field. It is useful when the same connection should be written from the other endpoint.

The confirmation shows **Current relationship** and **After saving** together. Review both, then **Save relationship** or **Cancel**. You do not need to flip it a second time inside the confirmation. Other properties and Markdown-body links stay in place; the new declaration is saved before the old one is removed. Both owners must be real Markdown notes. If the source changed while the dialog was open, inspect it again before retrying.

## Jump directly to a single source

Right-click or long-press a connector. If it has **one distinct physical source occurrence**, **Go to source** opens that location directly. Repeated evidence describing the same occurrence counts once; two different locations in the same note still need your choice in Connection details.

Under **Canvas behavior → Navigation & interaction**, **Connector source shortcut** can use Ctrl/Cmd-click or Shift-click. It starts at None. If the source is ambiguous, stale, unavailable or inferred-only, the same action opens Connection details instead of guessing. Ordinary clicks and connection dragging keep their normal behavior.

Try the single **released on** connection from [[Release 0.4.3]] to its daily note. For the explicit day-chain example, use [[Release days]]; inspect its earlier/later connectors and compare their physical declarations.
