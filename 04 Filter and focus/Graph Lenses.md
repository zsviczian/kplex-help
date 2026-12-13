---
aliases:
  - Graph Lenses
tags:
  - kplex-help/concept
  - kplex/filtering
  - kplex/lenses
Friend:
  - "[[Connection details and evidence]]"
Watch out:
  - "[[Graph Lenses are local]]"
Previous:
  - "[[Quick Filter]]"
Next:
  - "[[Graph Lenses are local]]"
Related:
  - https://www.youtube.com/watch?v=XIq8uf8OaNI
kplex-id: a0f72cbd-c178-4165-8b4d-1f3eec146d16
---
# Graph Lenses

Revisit the same perspective on different notes. Save a Graph Lens that filters or styles the visible map according to a reusable rule.

![[Screenshot - Quick filters and lenses.png]]

*Quick Filter, layout choices and saved lenses share one panel. These choices refine the visible neighborhood.*

![[Screenshot - Filters and Lenses.png]]

A lens has three decisions:

1. **Scope:** match a **Note** (such as tag/path/property), a resolved **Relationship** (role or ontology), or its supporting **Evidence** (source occurrence).
2. **Effect:** **Show matching**, **Hide matching**, or **Style matching**.
3. **Conditions:** define what qualifies for that scope.

The normal editor is a visual rule builder. Advanced expression mode is declarative; it is **not JavaScript execution**.

## Examples in this help

The bundled settings include disabled example lenses for how-to notes, cautions, and Challenger relationships. You can inspect and enable them without losing the original content.

> [!important] A Lens is not a whole-vault query
> It does not fetch disconnected notes merely because they match a condition. Read [[Graph Lenses are local|Graph Lenses are local]] for the scope limit.

**Try it:** With [[K-Plex Help|K-Plex Help]] centered, open **Views and lenses** and inspect the example named **Help · How-to notes**. Compare its filter effect with **Style matching**. Then learn [[Keep layout vs Reflow|Keep layout vs Reflow]].
