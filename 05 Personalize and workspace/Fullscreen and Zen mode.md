---
tags:
  - kplex-help/how-to
  - kplex/workspace
  - kplex/navigation
Guide:
  - "[[Personalize and workspace]]"
Related:
  - "[[Navigating the Plex]]"
  - "[[Sidecar]]"
  - "[[Layout density and typography]]"
  - "[[Actions and shortcuts]]"
  - https://www.youtube.com/watch?v=XIq8uf8OaNI
kplex-id: ed8d00f2-bddc-41b4-8891-72b843685c87
---
# Fullscreen and Zen mode

Need more room to think, or fewer controls competing for attention? Use fullscreen for workspace space and Zen mode for a quieter map.

![[Screenshot - Focus without toolbars.png]]

*Fullscreen and Zen make more room for the map. The lower graph controls remain available so you can return to the normal view.*

| Mode | What changes | Where |
| --- | --- | --- |
| **Fullscreen** | K-Plex covers the **Obsidian workspace inside its current window**. The existing pane is restored when fullscreen ends. It is **not** the operating system's/browser fullscreen mode. | Desktop, tablet and phone. |
| **Zen mode** | Hides K-Plex's **top toolbar, pins and bottom Past nodes/history**, keeping the graph and its bottom-right controls. | Desktop, tablet and phone. |

## Turn a mode on or off

1. On the bottom-right graph controls, beside **Fit to screen**, choose **Maximize** to enter fullscreen; choose **Minimize** to restore the original layout.
2. Choose **Expand** for Zen; choose **Shrink** to show the toolbars again.
3. You can also find **Toggle fullscreen** and **Toggle Zen mode** in the [[K-Plex command palette|K-Plex command palette]] or assign custom shortcuts in [[Actions and shortcuts|Actions and shortcuts]].

K-Plex keeps the **same graph, camera zoom/pan, selection and navigation history** when toggling either mode. Nothing is automatically fitted; use **Fit to screen** yourself if needed. Bottom-right graph controls remain available in Zen.

## Exiting safely

With graph focus, **Escape** exits Zen **first**, then fullscreen when pressed again, provided no other interface has claimed Escape. An active query, menu, native editor/dialog or connection session has its own Escape priority. Switching to another Obsidian pane or closing the K-Plex view exits fullscreen; closing/unloading the view also cleans up its temporary modes.

Neither state is a saved vault preference. Modes last for **this view session**; reopening the view starts with its normal layout. On a phone or tablet, Zen and fullscreen also hide Obsidian's mobile navigation bar. A normal main tab reserves space for that bar beneath K-Plex.

Fullscreen also works from a mobile side panel: it fills the owning Obsidian workspace, then restores the pane when you exit.

**Try it:** Center a note, pan or zoom slightly, enter Zen, then fullscreen, and exit both. The camera should be retained throughout; press **Fit to screen** only if you want a new framing.

## Windows and narrow-window controls

Recent control layout refinements keep **fullscreen and Zen buttons clear of Windows' native window controls**, including the maximized Zen editor. In smaller panes, control arrangement adapts to avoid collisions. Fullscreen still covers the owning Obsidian workspace rather than changing the operating system's fullscreen state. Toggling either mode should preserve the current camera and selected note.
