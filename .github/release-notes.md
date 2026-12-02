# TaskAdmin 1.0.11

* The launcher icon finally shows up in the application grid. The bitmap is now
  built as 24 bpp (`SOURCE c24,1`): the E51 draws 8 and 4 bpp icons through its
  own fixed palette and ignores the palette embedded in the bitmap, so the blue
  tile came out green at 8 bpp and teal at 4 bpp.
* The mask was inverted, so only the four rounded corners were opaque and the
  rest of the icon was transparent. It is now white outside the tile and black
  inside, which is what the phone expects.
* Verified on a virtual E51: icon correct in the grid and in the title bar, and
  the task list opens normally.


## 1.0.10

* The launcher icon is now a simple blue tile with a white window glyph, and it
  is declared as a single icon. The previous package claimed two icons for an
  MBM that only holds one bitmap and its mask, so the application grid looked
  for a picture that was not there. Nothing is drawn inside the app.
