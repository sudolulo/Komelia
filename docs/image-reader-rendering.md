# Image reader rendering

How the image reader turns a decoded page into what is drawn on screen, and why zoomed pages never show black regions.

## Full resize and tiling

`TilingReaderImage` (`komelia-domain/core/src/commonMain/kotlin/snd/komelia/image/TilingReaderImage.kt`) receives an update request with the viewport size, zoom factor and visible region. It picks one of two paths from the number of pixels the page occupies at the current zoom:

| Display pixels at current zoom | Path | Tile size |
| --- | --- | --- |
| up to 2048 x 2048 | full resize: one bitmap of the whole page | - |
| up to 4096 x 4096 | tiled | 1024 |
| up to 6144 x 6144 | tiled | 512 |
| larger | tiled | 256 |

Animated images always take the full-resize path.

On the tiled path, only tiles that overlap the visible region widened by 1.5x are rendered. Tiles outside it are released. The new tile set is published to the painter in one step once the pass finishes.

## Fit-scale base layer

Every tiled frame draws a whole-page bitmap at fit-to-screen scale as its bottom layer, with the zoomed tiles over it. Panel navigation and panning move the viewport before the tiling pass for the new region finishes, so without this layer the newly exposed area would show the black background until the tiles arrive. With it, that area shows the page slightly soft and sharpens as the tiles are drawn.

- The base is created once per page and reused across zoom and pan updates. When the page was last drawn at fit scale by a full resize, that bitmap is adopted as the base instead of being resized again.
- It is rebuilt when the fit size changes, or when processing settings change (stretch, downsampling kernel, linear-light downsampling, processing pipeline changes), because those reload the last request.
- Cost: one extra fit-to-screen bitmap per tiled page.
- The base is excluded from the tiles released after a pass, and released separately when it is replaced or the image is closed.

Large screens reach the tiled path at much lower zoom than small ones, so the black regions were most visible on devices such as the Pixel 9 Pro Fold's inner display.
