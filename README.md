# DC-Circuit-Simulator

🔗 **Live demo:** https://humnahmustafa.github.io/DC-Circuit-Simulator/


## Project Overview
A plain HTML/CSS/JS DC circuit simulator based on nodal analysis (KCL), solving real G·V = I systems rather than using hardcoded results.

## Highlights

- **Real nodal analysis solver** — builds and solves G·V = I with Gaussian elimination. No hardcoded results.
- **Ghost preview** — semi-transparent component follows the cursor and snaps to the grid before you place it.
- **Rotate before placing** — press R while the ghost is active to choose the orientation first.
- **Rotate with wire detach** — R or right-click rotates a selected component and cleanly detaches its wires.
- **T-junction wiring** — connect ground or any component to the middle of a wire; it joins the same electrical node.
- **Node names on canvas** — N0, N1, … badges with the ground node marked “· GND”. Collision-aware so they avoid component labels and each other.
- **Live V/I reading bubbles** — green bubbles show each component’s solved current and voltage right on the canvas. Toggle with “Show readings”.
- **Correct current-flow dots** — amber dots animate only on wires that actually carry current, and always move in the correct direction, regardless of drawing order.
- **Ammeter and Voltmeter** — ideal meters with live readings above the symbol; voltmeter polarity flips correctly with rotation.
- **Pan and zoom** — mouse wheel zoom centered on cursor, middle-drag or Space+drag pan, pinch-zoom on touch.
- **Save and Load** — export the circuit to a JSON file and restore it later.
- **Light / Dark theme** — one-click toggle.
- **Mobile support** — touch gestures for pan, pinch-zoom, place, select and wire; larger tap targets; responsive layout.
- **Error checking** — floating nodes, open switch, shorted source, invalid values, all reported in the results panel.

## Current Features

### Core circuit editor
- Grid editor with DC voltage source, resistor, ground, switch, and wire.
- Click/drag placement, terminal-to-terminal wiring, rotate (R / right-click), edit values, delete, undo.
- Nodal analysis solver showing node voltages, currents, voltage drops, power, and error checks.
- Animated current-flow dots with Run / Stop Flow.
- Load Example and Clear All.
- Ammeter and Voltmeter.

### Editor UX
- Ghost preview with grid snap and invalid-space highlight.
- Rotate-before-place with R while the ghost is active.
- Pan (middle-drag, Space+drag, or one-finger drag on touch) and zoom (mouse wheel or pinch).
- Light / Dark theme toggle.
- Save / Load circuit as a JSON file.

### Simulation display
- Node names on canvas with collision avoidance.
- Live V/I reading bubbles on the canvas.
- Correct current-flow direction independent of drawing order.
- Meters listed in a separate table in the results panel.

### Wiring and topology
- T-junction support for connecting to the middle of a wire.
- Rotation-aware component labels.
- Wire detach on rotate so wires never pass through a rotated symbol.

### Mobile support
- One-finger drag to pan, two-finger pinch to zoom, tap to place/select/wire.
- Larger invisible hit areas on terminals and grid dots.
- Toolbar wraps; results panel stacks below the canvas.
- Page pinch-zoom disabled so pinch controls the circuit.

## Deployment
- Live via GitHub Pages; latest code is `index.html` and older versions are archived in `old/`.

## Development Process
Built iteratively with an AI assistant acting as code generator. My role was student developer and tester — I ran every version, checked results against hand calculations, and identified bugs for the next iteration. The full prompt history and iterations are documented in `PROMPTS.md`.

## Technologies
- Plain HTML, CSS, JavaScript — no frameworks, no external dependencies.
