---
Note type: Use case
aliases:
  - Reconstruct what happened and why
  - Explore your knowledge through dates and daily notes
tags:
  - kplex-help/example
  - kplex/use-cases
  - kplex/dates
Guide:
  - "[[Use cases]]"
Child:
  - "[[Example - Date and a daily note]]"
Related:
  - "[[Date properties and daily notes]]"
  - "[[Sequential workflows]]"
  - "[[Projects and decisions]]"
Friend:
  - "[[Release days]]"
kplex-id: 272ce843-884f-489f-8018-7d6378ee6327
---
# Meeting notes and daily notes

Trying to remember what was decided, when it happened and which project it belonged to? Connect meetings to both their project and their day.

![[Screenshot - Date connections.png]]

*The Date example connects to its daily note as well as its broader topic. These are separate reasons for the two relationships.*

**Outcome:** You can recover the context of a meeting or decision by following either the project it belongs to or the day it happened.

**Setup:** Configure the relevant Date properties and Daily Notes.

## Try it: reconstruct last week's project decisions

Keep a separate note for a meeting that produced useful decisions. Give it a native **Date** property, connect it to its project, and link the resulting decisions or actions. Use your configured daily-note naming and location, with an existing daily note for the date you are testing.

Start from the project and navigate to the meeting to revisit its rationale. Then follow its date relationship to see the day's other connected work. Reverse the journey from the daily note when you remember when something happened but not the project or filename.

Write the conclusion back into the project or decision note: what changed, why it changed and what still needs follow-up. The graph helps you recover the context; the notes retain the explanation.

**Done when:** You can answer “What did we decide, why, and when?” without searching through every daily note.

## A date is context, not necessarily a Parent

With **Default Date role = Parent**, the daily note provides calendar context above the meeting. Agenda items can remain Children and related decisions Friends. Another workflow may benefit from a lateral Date role instead.

Set the default for your general case, then map individual Date property names such as `Meeting Date` or `Reviewed on` under **Settings → K-Plex → Ontology → Manage ontology** when their meaning differs. An explicit Hidden mapping can prevent an unrelated date from becoming a graph edge.

For a deliberate journal chain, connect entries with Previous/Next. Do not assume that every date is a sequence or that K-Plex sorts your project into a timeline automatically.

Try [[Example - Date and a daily note]], then read [[Date properties and daily notes]] for the exact conditions and limits. The example is intentionally static; your own vault uses its own daily-note configuration.

> [!warning] Avoid accidental chronology
> Dates describe when something happened. Previous and Next describe an explicit order. A date-scoped automatic Wander retrospective is not part of this workflow.

## Try a real dated sequence in this vault

Open [[Release days]] and follow the days on which K-Plex releases appeared. A release note connects laterally to its day through **released on**, while daily notes connect to their nearest earlier/later entry. Several releases can share a day. Follow the release-version sequence separately to compare version order with journal chronology.

For your own journal, open the Pins calendar, create a missing day, or review a proposed link to an earlier entry. Keep the dates and wording that fit your own work; the Help example does not require a note for every calendar day.
