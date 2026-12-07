# Tide Grid

An interactive colour grid prototype. Cells of 184 × 40px fill the page top to bottom, then left to right, and blend through a cycle of greens, blues and oranges one step a second, each cell a quarter second behind the last.

- **Hover:** the cell under the pointer eases 3 tints lighter.
- **Click or tap:** the cell eases 8 tints lighter, and the lightening ripples along the row every ⅛ second and up and down every ⅙ second.
- **Grain:** a faint fixed film grain over everything.

Open `index.html` in a browser: the grid fills the whole window. To tune it, edit the settings line (`const S = { … }`) near the top of the script.

Colour cycle: g12 → g1 → b1 → g12 → o9 → o1 → g4 → g12 (7 transitions × 12 steps, 84 s a loop).
