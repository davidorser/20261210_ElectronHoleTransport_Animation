# Release Notes

## v1.0.1 — 2026-12-11

### Licensing
- The project is now licensed under **CC BY-SA 4.0** (Creative Commons Attribution-ShareAlike 4.0 International). It can be reused anywhere, including on Wikipedia and Wikimedia Commons, as long as you credit the author and share changed versions under the same license.
- Added a `LICENSE` file with the unmodified CC BY-SA 4.0 legal code, so GitHub detects the license. The copyright notice is in the README and the HTML header.
- Added an SPDX license header, author metadata and a license link to the HTML file.
- Added a small credit footer to the page (© author · license · source link), so attribution travels with the file. It's hidden on narrow windows.
- Added a "License & attribution" section to the README with the preferred credit wording.

## v1.0.0 — 2026-12-11

First versioned release of the silicon electron–hole transport animation (`si-electron-hole-transport.html`).

### Visualization
- Isometric 3-D view of 9 Si atoms in a flat 3×3 lattice, drawn on HTML canvas. You can drag to rotate and double-click to reset.
- Covalent bonds are drawn as two parallel electron lobes. Bonds at the edge of the grid fade out to suggest the rest of the crystal.
- Holes are drawn as a missing lobe with a dotted red outline. Free electrons are glowing blue spheres.
- Field arrow, moving field lines on the floor, and **+** / **−** contact plates.
- A live caption describes each event, and a counter panel tracks generation, recombination, injection and collection.

### Carrier behaviour
- **Thermal generation:** a lobe lifts out of its bond and becomes a free electron, leaving a hole. About two thermally generated pairs are kept in play.
- **Hole transport:** a neighbouring bond electron shifts over to fill the hole. Hops are biased along E, and sideways hops are penalised in a way that depends on temperature, so holes spread sideways less than electrons.
- **Electron transport:** random thermal motion plus drift against E. Electrons are faster than holes.
- **Shared temperature model:** a hotter lattice gives faster random motion and lower mobility, for both carriers.
- **No significant upstream travel:** with E > 0.2, no carrier moves more than 0.5 units against its drift direction.
- **Contact injection:** electrons enter at the (−) contact and holes at the (+) contact. Electrons are collected at (+) and holes at (−).
- **Recombination by encounter:** each time an electron comes within 1.0 units of a hole, one chance roll decides whether they recombine. The default chance of 44% gives about 1 recombination per 4 generated pairs (tuned by simulation). Recombination is shown as the electron spiralling down into the empty lobe, with an energy flash.

### Controls
- Field strength (default 1.6), temperature, recombination chance per encounter (default 44%), injection from contacts (default 2.0), playback speed.
- Pause/Play, Generate pair, Recombine next, Reset view, and a "Show pair partners" toggle.
