---
aliases:
  - "@zsviczian/kplex-web"
  - K-Plex web runtime
  - K-Plex Web npm package
tags:
  - kplex-help/reference
  - kplex/publish
Guide:
  - "[[K-Plex Web]]"
Friend:
  - "[[Publish a collection of notes]]"
Related:
  - https://www.npmjs.com/package/@zsviczian/kplex-web
kplex-id: 20c87680-8208-41b7-9d4b-649d53c47336
---
# Choose a web runtime for your publication

The `@zsviczian/kplex-web` package distributes the browser reader that opens K-Plex publications. A runtime pack is the JSON file that supplies the reader for a bundled site, offline folder, or self-contained HTML export. [K-Plex Web on npm](https://www.npmjs.com/package/@zsviczian/kplex-web)

In the final step of **Publish static site**, choose **Download web runtime** to fetch and verify the package, or select a runtime pack JSON file you already have. If the downloaded pack lacks support for Exploration Canvas, canvas pins, or canvas-only notes, select a newer compatible pack built from the K-Plex Web repository. K-Plex checks the required features before export.

A site with an Exploration Canvas keeps **Include runtime files** selected, so it travels with the compatible reader. Sites that use Compass and Mind Map can also load the reader from jsDelivr. Open your export before sharing it and check that its selected canvases, pins, and approved text cards appear.

The Obsidian plugin and browser reader have separate version numbers. Contributors can build a runtime pack from the reader’s source. [Build instructions](https://github.com/zsviczian/kplex-web#build-and-validate)
