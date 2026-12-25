# VISUALIZER.Like.audio architecture

## Layout

| Path | Role |
| --- | --- |
| `2d.html`, `3d.html`, `4d.html`, `analyzer.html`, `index.html` | Page entries; `<body data-viewer>` picks the renderer |
| `src/main.jsx` | One entry; lazy loads one renderer |
| `src/shell/` | `ViewerApp` (bridge, model, view, selection, empty state), `Index` |
| `src/core/` | `bridge`, `infer`, `scale`, `stats`, `pca`, `solid`, `csv`, `demo`, `viewers`, `ifcModel` |
| `src/viewers/` | `Scatter2D`, `Cloud3D`, `FaceBall4D`, `Analyzer`, `Model3D`, `Legend`, `Tip`, `WebGLGate` |
| `contract/` | `host@1` schema and samples, validator |
| `dist/` | Built, tracked |

## Flow

```
data -> buildModel -> proposeView -> "fields" (and "error" when a required role is empty)
select -> highlighted indices        view -> merged into the view
fly -> latest six-axis frame, read in the renderer's frame loop
user picks a field -> "view";  clicks a record -> "pick";  picks a set -> "select"
```

The renderer draws and never sees a message.

## Stack

React 19, Vite 8, three 0.185, `@react-three/fiber` and `drei`. The 2D and Analyzer pages do not fetch three.js.

## Tests

`node --test test/*.test.mjs` and `node contract/validate.mjs`.
