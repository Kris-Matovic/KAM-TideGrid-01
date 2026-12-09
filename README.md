Tide Grid

An interactive colour grid. Long, low cells (4:1 to 8:1, rows always filling the height) sit in responsive columns with no gutter: 12 columns from 1240px, 8 from 600px, 4 below.

Sequence: a 64-step sequence of teals and deep blues, with orange as a brief accent, drifts down the grid without stopping (6 s per block, 48 s a loop). Heavy easing inside each block holds its start and end colours in broad bands; slow noise bends the bands so they are never uniform. G1, G8, B1 and B8 are muted and slightly darkened.
Hover: cells within 120px of the cursor ease up to 2 tints lighter, strongest right under it.
Click or tap: the cell eases 8 tints lighter, rippling along the row (every 0.125 s) and up and down (every 0.15 s) across the whole grid.
Grain: a faint moving film grain.

Open index.html in a browser: the grid fills the whole window. To tune it, edit the settings (const S = { … }) near the top of the script.