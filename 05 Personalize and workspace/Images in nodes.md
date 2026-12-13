---
aliases:
  - Images in nodes
tags:
  - kplex-help/reference
  - kplex/styling
  - kplex/images
Friend:
  - "[[Node types]]"
  - "[[Develop visual ideas]]"
Previous:
  - "[[Node styles from help tags]]"
Next:
  - "[[Sidecar]]"
kplex-id: ba03dc84-6aa5-4891-be8b-a338e04cb6df
---
# Images in nodes

Recognize an idea by its picture rather than its title. Add a thumbnail or image to a note, or display an image attachment directly in the map.

![[Screenshot - A note with a thumbnail.png]]

*A local Compass thumbnail appears beside the example's label. Local images do not need remote-image permission.*

```markdown
thumbnail:: [[image.jpg]]
node-image:: [[image.jpg]]
```

`thumbnail` shows a small image before the label. `node-image` replaces the visible label with a compact image while preserving the node footprint and accessible identity.

Image attachments can also appear as their own nodes, displayed as **file name**, **thumbnail + file name**, or **image only**. The property names are configurable. Image-only presentation fields are treated as presentation metadata rather than automatically creating duplicate inferred Child relationships.

## Preview local video attachments

**Generate thumbnails for local videos** under **Node images** is on by default. When a supported local video node comes into view, K-Plex displays one still frame beside its filename. The preview stays in memory for the current session. Unsupported videos and frames above the 1080p pixel count keep the attachment icon. Local video frames work independently of remote image permission.

![[Screenshot - Local video thumbnail.png]]

*Desktop. A frame from a sample video appears beside its filename.*

## Remote images require permission

Remote node images are disabled by default. Enable **Allow remote node images** in K-Plex settings only when you intend to load them. This can send a request to the image's hosting server. Local images do not need this permission.

A remote image embedded in an ordinary Obsidian note and that same image used as a K-Plex node image are different display paths. A book cover visible in the document is not proof that K-Plex's remote-node-image permission is enabled.

With remote images allowed, eligible YouTube URL nodes can also show a thumbnail when they come into view. K-Plex fetches the image from YouTube. Turn off **Allow remote node images** to stop new preview requests.

For visual thinking, local images or Excalidraw notes can give ideas a recognizable identity. The workflows here do not assume an interface for choosing a particular Excalidraw focus frame as the graph card. See [[Excalidraw integration]] and [[Develop visual ideas]].
