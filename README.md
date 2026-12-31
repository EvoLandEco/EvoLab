# EvoLab

**Watch lineages bud, change and die out, choose what counts as a species, and compare the tree of their history with the tree of their traits.**

[![Version](https://img.shields.io/badge/version-v0.2--alpha-1d2ccf)](#)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
[![Last Commit](https://img.shields.io/github/last-commit/EvoLandEco/EvoLab)](https://github.com/EvoLandEco/EvoLab)

**[Open EvoLab](https://qtj.me/explorations/evolab.html)** in the browser, or download `evolab.html` and open it from disk.

![EvoLab. On the left, lineages through time as thin lines, with coloured bands that group them into species. On the right, the model in sentences with adjustable numbers.](assets/screenshots/UI-A.png)

## What it shows

EvoLab simulates diversification one event at a time and keeps the whole record, before any of it is reduced to a tree. All figures show the same run at the same moment:

- **The record.** Every lineage is a line, and the lineages of one species share a coloured band.
- **Lineages and species through time.** This curve is also the slider that moves the run forwards and back.
- **Two trees, face to face.** One is the history of the species. The other is what their traits alone suggest. Groups found in both are blue.
- **Trait space.** Each species is joined to the one it came from, in the plane where species differ most.

![Two trees with bands that join the same species, and a plot of species in trait space.](assets/screenshots/UI-B.png)

[Sub-Species Level Diversification and Phylogeny Reconstruction](https://qtj.me/writing/subspecies-level-diversification/) explains the ideas behind these figures and how to read them.

## The model

A run starts with one lineage. The waiting times between events are exponential (Gillespie's algorithm). At each event, one living lineage

- buds an identical daughter, which has the same traits,
- buds a changed daughter, whose traits each take a random step, or
- dies out.

The steps wander freely (Brownian) or are pulled back to the starting point (OU).

Species are read from the record by a rule: a daughter founds a new species once a chosen number of changes have built up since the last founder. At 0, every daughter does.

The trait tree joins species by average linkage (UPGMA) of the distances between their traits. EvoLab counts the groups that both trees share and correlates the number of splits between two species in one tree and in the other, over all pairs of species.

## Using it

- Drag a blue number in the text, or select it and press the arrow keys. The run is computed again with the same seed, so the difference comes from that setting.
- Play the run, or drag across the curve of lineages through time.
- Point at a species in one figure to find it in the others.
- Start from a ready-made setting: Balanced, High turnover, Rapid radiation or Traits held back.
- Save the picture (PNG), both trees (Newick) or the whole run (JSON).
- Copy the link. The address holds the settings, the seed and the moment on the screen.

## The file

`evolab.html` holds the model, the interface, the styles and the fonts. It uses no external libraries and works offline. In the script, the random numbers and the model come first and do not depend on the page, so `evolve`, `speciate` and the tree functions can be used elsewhere.

To put EvoLab into a page of your own:

```html
<iframe src="evolab.html" title="EvoLab" style="width: 100%; height: 80vh; border: 0"></iframe>
```

In a frame from the same site, EvoLab follows the light or dark theme of the page around it (`class="dark"` or `data-theme` on `<html>`).

## Changes in v0.2

- A new interface: one large figure of the record, the two trees face to face, and the model in sentences.
- A run is computed at once. You can go back and forth in it, and a link opens the same run at the same moment.
- The agreement between the two trees uses all pairs of species. Version 0.1 used about half of them, so its values differ.
- The trait tree is saved with branch lengths. Version 0.1 wrote the heights of the nodes in their place.
- A seed gives the same lineages as before.

## License

MIT License. The fonts, Funnel Display and Funnel Sans, are under the SIL Open Font License 1.1.
