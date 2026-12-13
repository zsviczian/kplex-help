---
aliases:
  - Large vault behavior
tags:
  - kplex-help/concept
  - kplex/indexing
  - kplex/performance
Friend:
  - "[[On demand vs Eager]]"
  - "[[Troubleshooting checklist]]"
Previous:
  - "[[Web link indexing]]"
Next:
  - "[[Rebuild purge and diagnostics]]"
kplex-id: 8d1ea68e-b121-4f80-91ac-3c8a9883d52d
---
# Large vault behavior

Have a large vault and want to get to work without waiting for everything? Start with the note you need while K-Plex prepares more context in the background.

![[Screenshot - Index status.png]]

*The status details explain the current preparation phase. This capture shows the real update in progress while the help notes were being edited.*

Filename/path search and Obsidian-known relationships can appear while indexing continues. A note that belongs to a large tag or folder does not require all of its siblings to load before the note opens. A **≥** gate count means relationships prepared so far are shown, with more potentially arriving as the neighborhood loads.

When K-Plex loses focus, **Background effort** controls how much automatic work continues. Choose **0 — Paused** to gather changes for later, or allow reduced background work; the default is **10**. Returning focus to a K-Plex canvas lets it catch up. This also applies when the map remains visible beside another editor. See [[On demand vs Eager]].

Initial preparation finishes uninterrupted. New complete-cache saves wait for K-Plex focus, while an already-started save finishes after you switch away. Incoming updates preserve your position on the map instead of repeatedly recentering the graph.

If one note exceeds the supported relationship-loading bound, K-Plex can report that its local graph counts are unavailable without implying that the entire index has failed.

## If the graph still looks incomplete

Check the [[Understanding index status|status indicator]] and try navigating to the particular note you need. If a result stays wrong, [[Rebuild purge and diagnostics|capture diagnostics]] before restarting.

## Keep useful progress while notes change

K-Plex reuses valid completed indexing work as notes are edited, rather than repeatedly starting the whole operation again. Reopening the vault can also reuse cached information after validation. This reduces repeated background work; the amount of time saved depends on the vault and cache state.

Ordinary autosaves retain stable gate counts when relationships have not changed. Actual relationship changes still update the counts. Tag and folder nodes show zero for Friend and Challenger relationships that do not apply to them.
