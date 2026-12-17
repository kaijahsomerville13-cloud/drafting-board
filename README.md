# Drafting board

A simple 2D and 3D drafting tool that runs in the browser. It's built for drawing tote racks and bins in inches, and it saves and opens DXF files for AutoCAD and FreeCAD. It is not a full CAD package.

![Isometric view of the sample tote rack](docs/iso-view.png)

## Use it

- **Online:** turn on GitHub Pages (Settings → Pages → Deploy from branch → `main`, folder `/`). The app is then at `https://<your-user>.github.io/drafting-board/`. Free GitHub Pages needs a public repository.
- **Install as an app:** open it in Chrome or Edge and press **Install app** in the title bar, or use the install icon in the address bar. It then works offline in its own window.
- **Locally:** run `python -m http.server` in this folder and open http://localhost:8000. Opening `index.html` directly also works, but it won't install or run offline that way.

There's no build step. Everything is in `index.html`.

## Features

- Line, polyline, rectangle, circle, arc and text tools
- Dimensions (horizontal, vertical, aligned) and a measure tool
- Move, copy, rotate, mirror, offset, explode, erase, undo and redo
- Grid and grid snap, object snaps (endpoint, midpoint, center, quadrant, intersection) and ortho
- An AutoCAD-style command line: `L`, `PL`, `REC`, `C`, `A`, `T`, `DIM`, `MEA`, `M`, `CO`, `RO`, `MI`, `O`, `X`, `E`, `Z`, `TOP`, `ISO`, `FRONT`
- Typed input: `10,5` absolute, `@24,0` relative, `@36<90` polar, or a bare length such as `18` along the cursor direction. Lengths accept `3-1/2`, `1'6` and `2'-3 1/2"`
- Layers with colour, show/hide and lock
- Lengths shown in decimal inches or feet and inches
- **3D:** give objects an elevation and a height to extrude them. View them as Iso SE/SW/NE/NW, Front, or orbit freely, shaded or wireframe. Front-elevation drawings can be set so that drawing Y is the height
- **Files:** save and open DXF (R12, inches; heights are written as DXF thickness), save and open the project as JSON, and export SVG

## Limits

- Dimensions are exported to DXF as plain lines, solids and text, not as AutoCAD dimension objects.
- When a DXF is opened, blocks (INSERT), hatches, splines, ellipses, dimensions and 3D solids are skipped. Polyline arcs (bulges) are turned into short straight segments.
- 3D uses extrusions (2D shape plus height). It's good for racks, bins and boxes, not for curved or freeform solids.
