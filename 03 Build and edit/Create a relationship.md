---
aliases:
  - Create a relationship
tags:
  - kplex-help/how-to
  - kplex/relationships
Related:
  - "[[Ontology and relationship fields]]"
  - "[[Relationship roles]]"
  - https://www.youtube.com/watch?v=ii15UwpsvtU
Next:
  - "[[Create notes and placeholders]]"
Friend:
  - "[[Drag drop and reclassify]]"
  - "[[Never start a project with a blank page]]"
Watch out:
  - "[[Connection details and evidence]]"
Note type: Guide
learningMode: practice
sessionSize: short
kplex-id: fd27c7f4-8f9b-49c2-92d5-90c0d15a7e65
---
# Create a relationship

Show how two ideas belong together. Add a relationship from a gate and choose an existing note, a new note or an idea to write later.

![[Screenshot - Relationship creation properties.png]]

*Desktop. Direction and field sit together at the top. The Note type picker and optional properties come before the file type tabs and Action.*

## Connect two ideas

1. Center the note you want to build from.
2. Drag outward from a relationship gate, or choose **Add parent**, **Add child**, **Add friend**, **Add challenger**, **Add previous** or **Add next** from its actions.
3. Check the direction beside the relationship-field selector. The starting gate supplies the default; dropping onto another node's gate does not replace it. **All** lets you browse fields from every direction.
4. Find an existing note, then select **Link**. Alternatively, type a new name and create a note or placeholder.

You can search for an image, PDF, Canvas file or other indexed attachment when the Markdown origin will store the property. Use an eligible Markdown target if it needs to own the property or receive a reciprocal declaration.

Paste a full Markdown link such as `[Workshop reference](https://example.com)` or a wikilink such as `[[Workshop plan|Agenda]]` into the name field to keep its display label. Review the target and field before choosing **Link**.

For example, center a project and add a source as a Parent, an example as a Child or a risk as a Challenger. Choose a property name that fits your work; [[Ontology and relationship fields|ontology settings]] decide where it appears.

## Keep your flow

**Action**, below the file type and template controls, chooses what happens after saving. Use Return to keep collecting connections around the same center. Creating a note and linking an existing note or web link remember separate choices. See [[Create notes and placeholders|creation destinations]] for the full list.

If the current canvas's filters or lenses hide the newly linked node, K-Plex tells you that the link was saved. Review [[Quick Filter]] or [[Graph Lenses]] to see it.

A relationship is saved in the supported source note, not just drawn on screen. When several sources support a connection, [[Connection details and evidence|inspect its details]] before changing it.

Continue with [[Create notes and placeholders|capturing an unwritten idea]] or [[Never start a project with a blank page|building a project from existing notes]].

## Keep direction and property ownership clear

K-Plex remembers the last ontology within each direction, and lateral drags also remember which family you last committed: Friend versus Previous on one side, Challenger versus Next on the other. Hold **Alt/Option** to request Previous/Next, or **Ctrl/Cmd** to request Friend/Challenger. The canvas hint shows the alternatives while connecting or dropping into a lateral area. With Compass's East–West axis flipped, the roles follow the displayed gates.

For eligible Markdown endpoints, **Flip owner** changes which note will store the relationship property. Read the statement showing the owner, field and target before saving. Attachments, folders, tags, URLs and placeholders cannot own Markdown properties.

## Use one declaration or write both ends

One explicit property normally describes the relationship from both endpoints. If you also need its inverse physically written in the other note, enable **Also write inverse ontology** in Relationship behavior settings. It starts off and needs a configured inverse pair and two eligible Markdown notes. Review the owning note and field before saving. The writes are separate; if one succeeds and the other fails, use the offered recovery for the missing write rather than creating the connection again.

**Add relationship** remembers the direction and field you last saved with that command. **Add previous** and **Add next** select their sequence directions. Find them in Obsidian's Command Palette or configure them in Actions and shortcuts. When you invoke the command from a K-Plex canvas, the dialog names that canvas's source note and keeps it if focus changes.
