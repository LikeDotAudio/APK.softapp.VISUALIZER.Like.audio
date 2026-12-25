# VISUALIZER.Like.audio manual

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

This app has four viewers for data. The viewers draw any list of records. They read the field types from the values.

| Page | Viewer | What it shows |
| --- | --- | --- |
| `dist/2d.html` | 2D Graphs | One point for each record on two fields |
| `dist/3d.html` | 3D Point Cloud | Records in three fields, or an IFC model |
| `dist/4d.html` | 4D Face Ball | Three fields, and a category as ball faces |
| `dist/analyzer.html` | Analyzer | Statistics for every field |

## Before you start

- Serve the folder over HTTP.
- The 3D and 4D viewers need WebGL.
- A host page can send the data. You can also load a file.

## Open a viewer

1. Open `dist/index.html`, or a viewer page.
2. To try the app, add `?demo` to the address.
3. To load data, drop a JSON or CSV file on the page.
4. As an alternative, add `?src=<url>` to the address.

## The screens

![2D Graphs with the built-in demonstration records](../%F0%9F%93%B8Shots/2d-demo.png)

![3D Point Cloud with the demonstration records](../%F0%9F%93%B8Shots/3d-demo.png)

![4D Face Ball with the demonstration records](../%F0%9F%93%B8Shots/4d-demo.png)

![Analyzer with the demonstration records](../%F0%9F%93%B8Shots/analyzer-demo.png)

The demonstration records describe invented stars.

## Operate the viewers

### Choose the fields

1. Select a field for each role in the top bar.
2. Press **+** or **−** beside X, Y or Z to flip an axis.
3. Press a numbered view button, when the host gives presets.

### 2D Graphs

1. Turn the mouse wheel to zoom at the cursor.
2. Drag to move the chart.
3. Double-click to reset.
4. Point at a point to read its name.
5. Click a point, then press the arrow keys to step to the next point.

### 3D and 4D

1. Drag to turn the view.
2. Use the arrow keys to step to the next record.
3. On the 4D ball, move **Category pull** to move records to their faces.
4. Click a face in the list to show it alone.

At 0 % the view is a normal scatter. At 100 % each record sits on its face.

### Analyzer

1. Click a field in the list.
2. Read its counts, average, spread and outliers.
3. Click a bar in the distribution to select its records.
4. Read the correlation grid to see which numbers move together.

### IFC models

1. Drop an `.ifc` file on the 3D page, or add `?ifc=<url>`.
2. The page loads the reader and shows the geometry.
3. Press **Close model** to return to the records.

## Troubleshooting

| Problem | Cause | Action |
| --- | --- | --- |
| "Send data." | No data is loaded | Send data, or press **Show the demo** |
| "needs a field for" a role | No field can fill that role | Add a field to the records |
| A file does not load | The file is not a JSON list or CSV | Correct the file |
| A blank 3D view | WebGL is not available | Enable hardware graphics |

## Limits

- The ball has 32 faces. More than 32 categories share the last face.
- A viewer answers only the page that embeds it or opened it.
- The viewers do not save data.
