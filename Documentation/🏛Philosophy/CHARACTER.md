# VISUALIZER.Like.audio character

**What it cares about:** looking at whatever it is handed, and being honest about what it read.

## Voice

The headers are declarations: "READ THE CONTENTS, NOT A DATASET" (`src/core/infer.mjs`), "ONE SHELL FOR FOUR VIEWERS" (`src/shell/ViewerApp.jsx`), "SOMETHING TO LOOK AT WHEN NOBODY HAS SENT ANYTHING" (`src/core/demo.mjs`).

The demonstration data is "A made-up set of \"stars\", deliberately nobody's real data" (`src/core/demo.mjs`).

The ball explains itself to the user: "A record that resists the pull disagrees with its category." (`src/viewers/FaceBall4D.jsx:222`).

## Odd choices

- A truncated icosahedron with 32 faces is the fourth dimension. Twelve pentagons are dealt first, then twenty hexagons.
- The demo uses one deliberate outlier, so the Analyzer has something to find.
- `dist/` is tracked, so hosts can frame a checkout.
- The validator is the CAD's, copied byte for byte.

## Scars

The 2D tab of Scanalyzer was capped at 3000 points and drawn with a chart library; the canvas scatter here has no point limit (ROAD-3571). The fly motion stops after 200 ms without frames, so a dead input does not leave the camera drifting.
