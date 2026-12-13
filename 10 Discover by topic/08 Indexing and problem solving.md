---
aliases:
  - Indexing and problem solving
tags:
  - kplex-help/path
  - kplex/discovery
  - kplex/indexing
  - kplex/troubleshooting
Explains:
  - "[[How indexing works]]"
  - "[[On demand vs Eager]]"
  - "[[Large vault behavior]]"
  - "[[Web link indexing]]"
  - "[[Troubleshooting checklist]]"
  - "[[Rebuild purge and diagnostics]]"
  - "[[Understanding index status]]"
Related:
  - "[[09 Work with web sources]]"
  - "[[12 Connect dates and daily notes]]"
  - "[[K-Plex Help]]"
  - "[[Choose a topic]]"
kplex-id: 32c894cf-dfb4-4005-8119-c8ccdf37a82d
---
# Indexing and problem solving

Know what is ready, what is still loading, and what to try when results look incomplete. Follow this short path, then try it with your own notes.

You have a large vault, changing files, stale results or incomplete web-link inventory.

## Follow the trail

Follow the links below, or center this path in K-Plex and explore its Children.

1. **[[How indexing works|How indexing works]]** — Separate local usability from background completeness.
2. **[[On demand vs Eager|On demand vs Eager]]** — Choose when relationships are prepared.
3. **[[Large vault behavior|Large vault behavior]]** — Read incomplete counts and incremental updates.
4. **[[Web link indexing|Web link indexing]]** — Understand why URLs can arrive later than local notes.
5. **[[Troubleshooting checklist|Troubleshooting checklist]]** — Start with the least disruptive diagnostic.
6. **[[Rebuild purge and diagnostics|Rebuild purge and diagnostics]]** — Use cache actions only when appropriate.

## More ways to reach your goal

- [[Understanding index status|Understanding index status]] — separate local readiness, full indexing and URL inventory

## Try it in your own vault

Open **Settings → K-Plex → Indexing config**. Check the mode and web-link status before considering a rebuild. Do not purge a healthy cache to complete this exercise.

## Try another small step

Check the index indicator after changing centers; do not interpret on-demand local readiness as whole-vault `x of y` progress.

## Continue discovering

- [[09 Work with web sources|Work with web sources]] — a useful neighboring path.
- [[Choose a topic|All discovery paths]] — choose another goal.
- [[K-Plex Help|Help home]] — return to the main map.

## Cache recovery changes

Follow [[Web link indexing|Web link indexing]] and [[Large vault behavior|Large vault behavior]] for recent improvements in URL-heavy startup and source replay. Cache inactivity watchdogs now retire stalled restores without treating a healthy long-running index as failed after a fixed total duration.
