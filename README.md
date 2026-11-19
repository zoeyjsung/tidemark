# Tidemark

A scroll-driven cyanotype story about a girl stranded on an island who finds her way back home. Made for Hypercinema at NYU IMA. Inspired by SBS's *The Boat*.

The reader's scroll moves time forward. Illustrations sit in layers that drift and sway, the text comes in word by word, and the sound (wind, sea, a hum, the sun) changes with where you are in the story.

## Adding illustrations

1. Put scans in `art/`.
2. In `index.html`, find the `ART` block and replace `src:null` with the path, for example `shore: { src:'art/shore.png', aspect:2.2 }`.
3. Real cyanotype scans: keep `INK_MODE = false`. Black ink on white: set `INK_MODE = true`.

Anything without art shows an empty "illustration" frame with its name.

Illustrations by Zoe Sung.
