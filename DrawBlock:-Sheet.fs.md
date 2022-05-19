Sheet is the top-level module in the DrawBlock code implementing an interactive schematic editor. It is driven by commands from the rest of Issie, or user mouse and key events in the schematic pane. In turn it drives Symbol and BusWire modules.

Sheet does a lot of work and is generally well written and complete at the moment.

At a structural level the DrawBlock code is implemented strictly so that Sheet -> BusWire -> Symbol. Because each module has its own Model type, the Symbol code cannot use the BusWire defined Wire type. Arguably this strict division is not helpful. it would be possible, and perhaps nicer, to put all three `Model` types, and all three `Msg` types, together in one single DrawBlock type definition file before any of the DrawBlock code and visible to all of it. That would allow more flexibility in the types of interfaces allowed between blocks, and allow slightly less cumbersome passing of messages.

The current structure works quite well so no need has been seen for a change as yet. That might change.

## Screen coordinates, zoom, and scrolling

1. Symbol and wire use object coordinates on the schematic sheet that are fixed (regardless of zoom) and in the range [0..Sheet.model.CanvasSize]. 
2. `XYPos` is used uniformly as type for float XY coordinates. Int coordsa re converted to float internally in DrawBlock.
2. CanvasSize is set to 3500 by default, and can be extended if needed. In order to add a usable border round circuits, when anything moves too near the current edge of the canvas the entire circuit has coordinates rebased so its bounding box is in the middle of this range (both X and Y). This rebasing is transparent to the user, except it alters how far they can scroll.
3. **Screen** coordinates (pixels) are related to **DrawBlock** coordinates by by panning offset and a zoom factor. Coordinates are stored in Model, and also presented as fields in `mMsg: DrawHelpers.MouseT` for every mouse event. See documentation on this type.
    * Coordinate field names are prepended with `Screen` to indicate that they are pixel based (after zoom). 
    * To get from Drawblock coords to screen coords it is necessary to *multiply* by `Sheet.model.Zoom`.
    * `page: ScreenPage` is related to `mousePos: MousePos` by mousePos = (`Sheet.model.ScreenScroll` + `page`)/ `Sheet.model.Zoom`

## Scrolling the Schematic

The schematic sheet can be scrolled:

1. via HTML and the build-in scrollbars or single-finger scroll on touchscreen
2. via automatic scrolling when mouse is near the edge of the editor window: `Sheet.Msg.CheckAutomaticScrolling` implements this.
3. As part of circuit centre-and-fit in Ctrl-W or (using Ctrl-W) when automatic scrolling near to the edge of the SVG canvas.

## Synchronising HTML scrolling and message-based scrolling

This is currently not well sorted out. When `ScreenScrollPos` changes we want to HTML scroll (`canvasDiv.scrollX`, `canvasDiv.scrollY`) to change. Also, when the HTML scroll coordinates change we want the corresponding model `ScreenScrollPos`  to change. How this is done in a way that works is not very clear ATM, even though it works. TODO: sort this out.

Related info:
    * `UpdateScreenScrollPos` - message that updates `ScreenScrollPos` field and the HTML scroll position
    * `writeCanvasScroll` - function that writes the HTML scroll position
    * `UpdateScrollPosFromCanvas` - message that updsates `Sheet.model.ScreenScrollPos` from the current HTML scroll position. This is called by the `OnScroll` callback.

## Snapping

Symbol and Wire **snapping** to preferred poistions drawing segment or symbol drag is implemented in a uniform way via `Snap2DSegment` and `Sheet:snap2DSymbol`. These use `Sheet.model.SnapSegments` and `Sheet.model.SnapSymbols`.

The basic idea is that:

* At the start of a drag operation, based on current circuit and what is dragged, a set of snap positions are precomputed and stored. 
* During the drag, if the dragged thing position hits a precalculated set of limits around the snap position then the object snaps to the snap position and stays there until the drag position it would have been in without snapping exits the limits. 
* Limits and snap positions apply in X and Y directions, independently.
* Snap positions close to the mouse position are highlighted as dotted horizontal or vertical red lines.
* 