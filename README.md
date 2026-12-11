# 20261210_ElectronHoleTransport_Animation

An interactive, single-file HTML animation that shows **electron–hole transport in a silicon lattice** in an isometric 3-D view. Nine Si atoms sit in a flat 3×3 grid. A constant electric field **E** drives the carriers, and you can watch thermal generation, drift and recombination happen.

## Setup

There's nothing to install or build, and the page needs no internet connection.

1. Clone or download this repository.
2. Open `si-electron-hole-transport.html` in any modern browser (Chrome, Edge, Firefox or Safari).

```powershell
start .\si-electron-hole-transport.html
```

The file is self-contained: the HTML, CSS and JavaScript are all inside it, and it uses no external libraries or assets. You can email it, put it on a USB stick or drop it into a slide deck as a linked file.

## What the animation shows

| Visual | Meaning |
|---|---|
| Grey sphere labelled **Si** | Silicon atom (4 valence electrons) |
| **Two parallel blue lobes** between atoms | A covalent bond: one shared electron pair |
| Faded lobes at the edge | Bonds to the rest of the crystal beyond the 9 atoms shown |
| **Dotted red lobe outline** | A hole (h⁺): a bond that is missing one electron |
| **Glowing blue sphere** | A free (conduction) electron (e⁻) |
| Yellow arrow / moving dashed floor lines | The applied electric field **E** (points along +x) |
| Translucent plates marked **+** and **−** | The contacts at each end of the crystal |

### Events

- **Thermal generation:** a yellow flash, then one lobe lifts out of its bond and turns into a free-electron sphere, leaving a dotted red hole behind. The simulation keeps about two thermally generated pairs in play at a time.
- **Hole motion:** a bonding electron from a neighbouring bond shifts over to fill the hole, so the hole appears where that electron came from. Hops are biased along **E**. Sideways hops are penalised, and the penalty weakens as temperature rises.
- **Electron motion:** random thermal motion plus a steady drift against **E**. Electrons drift faster than holes (higher mobility, as in real Si).
- **No significant upstream travel:** with a field on (E > 0.2), no carrier ever moves more than 0.5 units back against its drift direction.
- **Injection from the contacts:** electrons occasionally enter at the **(−)** contact and holes at the **(+)** contact. A hole enters when a bond electron is pulled out into the contact.
- **Collection:** electrons leave through the **(+)** contact and holes through the **(−)** contact.
- **Recombination:** whenever an electron comes within one bond-half (1.0 units in-plane) of a hole, one chance roll decides whether they recombine. On success the sphere spirals down into the empty lobe position, the hole disappears, and a purple flash marks the energy released. The default per-encounter chance (44%) gives about **1 recombination per 4 generated pairs** at the default settings.

A caption under the title describes each event as it happens. The panel at the bottom left counts carriers: generated, recombined, injected and collected.

## Controls

| Control | Effect | Default |
|---|---|---|
| Field strength E | Drift strength for both carriers | 1.6 |
| Temperature | Higher T means more random motion and lower mobility (less drift per unit E), applied the same way to electrons and holes | 1.0 |
| Recombination chance per encounter | Probability of recombining on each close electron–hole encounter | 44% |
| Injection from contacts | How often carriers enter from the contacts (scaled by E; none at E = 0) | 2.0 |
| Playback speed | Simulation time scale | 1.0× |
| Show pair partners | Labels e⁻/h⁺ ids and links each thermally generated pair | off |
| Pause / Play | Freeze the simulation | — |
| Generate pair | Force a thermal generation event now | — |
| Recombine next | Make the next close encounter recombine for certain | — |
| Reset view | Return to the true isometric view | — |

**Camera:** drag on the scene to rotate (azimuth and elevation). Double-click to return to isometric.

On narrow windows (< 900 px) the control panel starts collapsed. Click **Controls** to open it.

## How it works (for modifying the file)

Everything lives in one `<script>` block in `si-electron-hole-transport.html`:

- **Camera / projection:** `updView()` builds orthographic screen axes from azimuth and elevation (true isometric is 45° / 35.264°). `proj()` maps world coordinates to screen coordinates, and objects are depth-sorted with `depth()` each frame.
- **Lattice:** `atoms` (3×3, spacing `D = 2`), `bonds` (interior bonds plus edge "stub" bonds) and `slots` (two lobe positions per bond). Each slot tracks whether it holds an electron (`filled`) or a hole.
- **Carriers:** `electrons[]` (free, continuous motion) and `holes[]` (hop between neighbouring slots). Animated transitions (hops, generation, capture) live in `flights[]`, and energy flashes in `flashes[]`.
- **Physics knobs** (near the top of the simulation section):
  - `mob()`: temperature-dependent mobility shared by both carriers
  - `UP_MAX`: the largest upstream excursion allowed
  - `CAP_R`: the "close proximity" radius for recombination
  - hole hop weights in `hop()`: field bias `beta` and lateral penalty `gamma`
- **Rendering:** lobes are drawn as projected prolate spheroids (`ellipseOf()`) with shaded radial gradients (`blob()`). Atoms and electrons are drawn as spheres.

The model is a teaching visualization, not a quantitative device simulation. Rates and speeds are chosen so the behaviour is easy to see.

## License & attribution

© 2026 David Orser. This work is licensed under the **[Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/)**. The full license text is in [LICENSE](LICENSE); the copyright notice is above and in the HTML file header.

You are free to **share** (copy and redistribute) and **adapt** (remix, change and build on) this work for any purpose, including commercially, as long as you:

- **Give credit:** name the author, link the license, link the source, and say whether you made changes.
- **ShareAlike:** if you change the work, release your version under CC BY-SA 4.0 (or a compatible license).

This license is compatible with Wikipedia and Wikimedia Commons.

### How to credit this work

Please use this wording (adjust the form to suit your medium):

> "Electron–hole transport in a silicon lattice" by David Orser, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Source: <https://github.com/davidorser/20261210_ElectronHoleTransport_Animation>

If you modified it, add for example "Modified from the original by …" and briefly describe your changes.

## Files

| File | Purpose |
|---|---|
| `si-electron-hole-transport.html` | The animation (self-contained) |
| `README.md` | This document |
| `RELEASE_NOTES.md` | Version history |
| `LICENSE` | CC BY-SA 4.0 license text |
