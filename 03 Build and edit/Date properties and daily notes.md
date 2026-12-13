---
tags:
  - kplex-help/how-to
  - kplex/ontology
  - kplex/dates
Guide:
  - "[[Build and edit]]"
Related:
  - "[[Ontology and relationship fields]]"
  - "[[Relationship sources and inference]]"
  - "[[Meeting notes and daily notes]]"
  - "[[Connection details and evidence]]"
  - https://www.youtube.com/watch?v=H57KlM7wq1w
Friend:
  - "[[Release days]]"
kplex-id: 163a03fa-7316-4c97-9ec5-e49b5878021c
---
# Date properties and daily notes

Connect a meeting or event to the day it happened. A Date property can link it to your Daily Note without adding a separate wikilink.

![[Screenshot - Date connections.png]]

*The Date example connects to its daily note as well as its broader topic. These are separate reasons for the two relationships.*

## Choose a default role

1. Enable Obsidian's **Daily notes** core plugin and ensure the target daily note follows your configured date format and folder. Give the source property Obsidian's **Date** property type.
2. Open **Settings → K-Plex → Ontology → Relationship behavior → Default Date role**.
3. Choose **Parent** (default), **Friend**, **Child**, **Challenger**, **Previous**, or **Next**. This is the fallback for Date properties **without** a configured ontology role.
4. Navigate to a note with a recognized Date value and an existing resolvable Daily Note. K-Plex shows the relationship in the chosen direction. **Connection details** retains its Date provenance.

Example (the field's value is a date, **not** a wikilink):

```yaml
---
Date: 2026-10-09
---
```

With **Parent** as the fallback, a meeting note dated `2026-10-09` can show `2026-10-09.md` **above** it. If you prefer the daily note as a **Child**, change the fallback to Child. **Changing the role reinterprets the relationship**, not the underlying Markdown date or the Daily Notes naming rules.

## Override the default for a particular field

Suppose `Meeting Date` should always be a **Friend**, but other Date properties should be **Parent**. In **Settings → K-Plex → Ontology → Relationship fields**, assign `Meeting Date` to Friend. That explicit field definition takes precedence over **Default Date role**. The same principle applies to Parent, Child, Challenger, Previous, Next—and **Hidden**. A field explicitly marked Hidden remains hidden, regardless of the fallback.

K-Plex keeps Date-source evidence distinct from an ordinary linked property. **Do not use the graph's direct wikilink relink/unlink workflow to edit a scalar Date value**; change the Date property in Obsidian’s property editor. A reciprocal body link from the daily note does not automatically replace the configured Date relationship.

> [!important] A Date is not an arbitrary text string
> The automatic relationship depends on Obsidian recognizing the value as a Date with a resolvable Daily Notes target. It does not automatically create missing daily-note files or turn every date-looking text field into a new relationship. It also does not alter your Obsidian Daily Notes formatting.

## See the feature in this vault

Open [[Example - Date and a daily note|Example - Date and a daily note]] and the root daily note `2026-10-09.md`. This help vault enables Obsidian's Daily notes core plugin and uses the default date-name convention; your own vault's Daily Notes settings may be different. Continue with [[Meeting notes and daily notes|Meeting notes and daily notes]].

For Obsidian's own behavior, see [Properties](https://obsidian.md/help/properties) and [Daily notes](https://obsidian.md/help/plugins/daily-notes).

## Open the current daily note from a pin

Enable **Today** under **Canvas behavior → Pins**. With **Use Daily Notes settings** enabled, K-Plex uses core Daily Notes' folder, date format and template. If today's note is missing, its pin asks before creating it and lets you choose where it opens afterward. Applicable Templater processing finishes before K-Plex adds properties.

This is an explicit creation action, separate from the inferred Date relationships above. Weekly and monthly pins have their own location/format settings. See [[Past nodes and pins|Past nodes and pins]] for setup.

## Bridge a gap in your journal

Open the calendar beside Pins to choose a date; existing entries are marked. For an existing daily note, its context menu offers **Connect to previous daily note** or **Connect to next daily note** when that neighboring calendar day is missing. K-Plex proposes the nearest existing entry, including entries in nested folders, and opens the normal composer so you can review the ontology and save or cancel.

When you create **today's** Daily Note and yesterday is missing, the creation dialog can offer **Link to** the nearest earlier entry. Choose that option to continue into the relationship review after creation. There is no offer for a different selected date, no earlier entry, or an existing yesterday. It never silently writes the link.

![[Screenshot - Daily note calendar.png]]

*Desktop: dots mark existing November daily notes, including the release dates. The Date field selects a day; Go navigates or asks before creation.*

![My Daily Notes Workflow in Obsidian with K-Plex](https://www.youtube.com/watch?v=H57KlM7wq1w)

## Follow the release-day demonstration

Open [[Release days]]. The release archive points to real daily notes using an inline field such as:

```markdown
released on:: [[2026-11-09]]
```

In this vault, **released on** is a Friend field. Daily notes deliberately use **earlier / later** as a **Parent / Child** pair: the nearest earlier entry is a Parent and the nearest later entry is a Child, even across missing days. Release pages retain their separate **Previous / Next** version sequence. The original Date-property example remains separate, so you can compare a scalar Date with an explicit wikilink field.
