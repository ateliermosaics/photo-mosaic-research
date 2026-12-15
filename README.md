# The Science of Photo Mosaics
## How tile size, photo count and face detection shape a printed portrait

*By [AtelierMosaics](https://ateliermosaics.com/) · Studio notes, No. 1*

Imagine you have 500 photographs for an anniversary gift. Your favorite is a picture of the two of you on a mountain trail. You want that photograph to fill the frame. Up close, you want to find the picture of your first apartment, the dog asleep in the car and the friends who came to your wedding.

Before you spend another weekend digging through old hard drives, look at the mountain photograph. **How much of the frame do your faces occupy?** For a mosaic portrait, cropping that one photograph can make a bigger difference to the likeness than adding another 500 pictures.

We've been making custom photo mosaics at AtelierMosaics since 2017. In this first studio note, we'll walk through the arithmetic behind that advice and explain where face detection helps in our workflow.

## How many photos do you need for a photo mosaic?

At AtelierMosaics, we usually recommend **500 to 1,000 different photos**. Around 200 can work if you're comfortable with some pictures appearing more than once. These are practical guidelines for our studio. The right number depends on how much variety you want to see up close.

Three separate decisions go into the design.

- The **main image** is the picture you see from across the room.
- The **source collection** is the set of individual photos available to build it.
- The **tile count** is the number of places those photos can occupy in the finished design.

A collection of 500 photos can fill 1,200 positions. Even if every photo appears once, 700 positions still need a repeat. Where those repeats land matters. You might enjoy finding the same dog in opposite corners of the print. Three copies side by side will probably catch your eye before the portrait does.

## One portrait, three grids

Let's put the same 500 photos into an **18 × 24 inch print**. For this example, we'll use square tiles, no gaps and a face that spans one fifth of the print width.

| Grid | Tile positions | Width of each printed photo | Tiles across the face | Minimum repeat placements |
|---|---:|---:|---:|---:|
| 24 × 32 | 768 | 0.75 in (19.1 mm) | 4.8 | 268 |
| 30 × 40 | 1,200 | 0.60 in (15.2 mm) | 6 | 700 |
| 48 × 64 | 3,072 | 0.375 in (9.5 mm) | 9.6 | 2,572 |

These are calculated examples. They describe the space available for detail. They don't measure how easily a viewer recognizes a face.

The first grid gives you the largest individual photographs. It also leaves fewer than five tile widths to describe the face from cheek to cheek. The last grid roughly doubles that detail, but a wedding party now has to fit inside a square less than a centimeter wide.

There's another option. Keep the middle grid and crop the mountain photograph so that each face spans 30% of the width instead of 20%. **Each face now covers nine tile widths instead of six.** The individual photos stay exactly the same size, and you haven't added a single repeat.

The cost is scenery. If the mountain is where you got engaged, you may want to keep it. That's a good reason to compare two crops before committing to a print.

### Try the calculation in Python

This example uses only standard Python. Change the dimensions, column count and face width to test your own layout. The calculation assumes a uniform grid of whole square tiles.

```python
def mosaic_layout(width_in, height_in, columns, photos, face_fraction):
    tile_in = width_in / columns
    rows = round(height_in / tile_in)
    if abs(rows * tile_in - height_in) > 1e-8:
        raise ValueError("Choose a column count that gives whole rows.")
    slots = columns * rows
    return {
        "grid": (columns, rows),
        "positions": slots,
        "tile_mm": round(tile_in * 25.4, 2),
        "tiles_across_face": round(columns * face_fraction, 1),
        "minimum_repeats": max(0, slots - photos),
    }

for columns in (24, 30, 48):
    print(mosaic_layout(18, 24, columns, 500, 0.20))
```

The repeat count is a lower bound. A layout that favors a close color match may use a particular photograph several times while leaving others out. If every photograph must appear, that requirement needs to be part of the layout from the start.

## What does a matching algorithm see?

Consider two small photographs. One shows a dark tree line under a bright sky. The other shows a person in a black jacket standing on snow. Both might have the same average brightness, yet the light and dark areas are reversed.

A simple matching algorithm that compares only average brightness would treat them as equally good candidates. At the edge of a smile, the difference can matter.

Here's a small example you can check by hand. Divide the target area and each candidate into top and bottom halves. Give each half a brightness value from 0 for black to 255 for white. Score a candidate by adding the absolute differences between corresponding halves.

| Region | Top | Bottom | Average | Matching error |
|---|---:|---:|---:|---:|
| Target | 200 | 60 | 130 | — |
| Sky above trees | 190 | 70 | 130 | 20 |
| Dark jacket above snow | 70 | 190 | 130 | 260 |

The averages give a tie. Comparing two halves gives a clear preference for the sky above the trees. This simplified example illustrates a design principle behind spatial matching. It leaves out color, repetition and the other choices involved in a finished portrait.

## Why face detection comes before matching

A landscape photo of two friends at opposite ends of a dinner table presents a problem. A square crop through the center may preserve the birthday cake perfectly and cut both friends out of the picture.

In our photo preparation workflow, we use **YuNet**, a face detector, to help position crops. We can review uncertain cases and adjust them manually. Sometimes a wider tile is the best way to keep both people in the picture.

The order of operations matters here. Suppose we measure the colors of the full dinner photograph, select it for a dark part of the portrait, then crop it down to a brightly lit face. The image we place is much lighter than the one we scored. A practical solution is to evaluate the crop that will actually appear in the tile.

Face detection has a limit that matters for family albums. It can help locate the two friends. Only you know that the cake was made by your grandmother and deserves to stay in the frame.

## How to check a mosaic before printing

We recommend looking at a proof at three different scales.

1. **Fit the whole design on screen.** Look at the expression first. Do the eyes and smile still look right? If the face gets lost, compare a tighter crop of the main image.
2. **Zoom in on the individual pictures.** Check the group photos, look for awkward crops and scan for repeated images sitting close together.
3. **Print a small section at its intended physical size.** For the 30 × 40 grid above, a block of 10 × 10 tiles should measure 6 × 6 inches. Print that section at actual size and measure it with a ruler. Pick a section that includes both a close-up and a group shot.

That last check can settle a sizing decision. With the same 30 × 40 grid on a 24 × 32 inch print, each tile grows from 0.6 to 0.8 inches. The face still spans six tiles if you keep the original crop. A larger print makes the little photographs easier to inspect. A tighter crop gives the main face more room in the grid.

## Choosing your starting photos

For an anniversary portrait, we'd start with two versions of the main picture. Keep the wide shot that tells the story and make a closer crop that captures the expression. Then choose the album photos you would genuinely enjoy finding again. If you already have 500, we'd spend the next hour comparing those two crops.

[Explore custom photo mosaics at AtelierMosaics](https://ateliermosaics.com/?utm_source=github&utm_medium=referral&utm_campaign=studio_notes_01). We create each design and share a proof for review before printing.

---

**Technical reference** · [YuNet face detection model in OpenCV Zoo](https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet)

*The grid calculator and brightness example are teaching tools. The photo-count recommendations reflect our studio practice. No customer photos or private project code are included.*
