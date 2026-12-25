# VISUALIZER.Like.audio principles

1. **The viewers know no dataset.** Field kinds are judged from the values (`src/core/infer.mjs`, header); a host hint always wins over a guess.
2. **The host says what a record means.** The viewer is never told; meaning stays in the host.
3. **One path into a viewer.** A host, `?src`, a dropped file and the demo all arrive as the same `data` message (`src/core/bridge.mjs`, header).
4. **The same field means the same place** in 2D, 3D and on the ball (`src/core/scale.mjs`).
5. **Absent is not lowest.** A missing value goes to the centre, not the bottom (`src/core/scale.mjs`).
6. **One outlier must not squash the rest.** A robust scale takes the 2nd to 98th percentile (`axisScale`, `src/core/scale.mjs`).
7. **Trust the host window only.** Messages from other windows are dropped; `ready` carries no data.
8. **Grow without breaking.** Unknown types and fields are ignored within `@1`.
9. **Load heavy things only when needed.** Each page loads only its renderer; web-ifc loads only for a model (`src/main.jsx`).
10. **Say each failure as itself.** A missing role is answered with a sentence and an `error` message; a GPU that will not start and a rendering bug are different sentences (`src/viewers/WebGLGate.jsx`).
