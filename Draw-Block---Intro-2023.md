# Introduction

The Issie Draw Block consists of many source files in the `DrawBlock` directory, and divides into:

* `DrawModelType`. Types common to one or more draw block modules. Contains submodules: `SheetT`, `BusWireT`, `SymbolT` with types for the relevant blocks.
* `Symbol`. Block split into many similarly named source files that implements **symbols**
* `BusWire`. Block split into many similarly named source files which implements **wires**
* `Sheet`. Block split into many similarly named modules which implements top-level draw block operations, e.g. mouse and key actions.
* *Miscellaneous files*
   * `BlockHelpers` - general helper functions for drawblock
   * `PopupDrawingView` - hacky way to implement popups in drawblock using a copy of the Issie popup code `PopupView`. Should be cleaned up.
   * `RotateScale` - advanced operatiosn using symbol and buswire that rotate and scale multiple symbols

![VS project explorer drawblock list of source files](https://github.com/tomcl/issie/blob/master/docs/img/drawblock-files-july-2023.png)

All persistent state in the draw block is contained in the Issie Elmish `model` as nested records one for each block. Each `model` has associated with it a set of Messages that can be dispatched to change model state (type `Msg`).




```
model: Model (Issie to level)
    model.Sheet: SheetT.Model (Sheet)
        model.Sheet.Wire : BusWireT.Model (Buswire)
        --> contains field Wires: Map<ConnectionId,Wire>
            model.Sheet.Wire.Symbol : SymbolT.Model (Symbol)
            --> contains field Symbols; Map<ComponentId, Symbol>
```


# BusWire

The BusWire block is the part of the DrawBlock code in Issie which implements a drag and drop schematic editor. Buswire implements the wires (or busses) on the schematic. Electrical connections between components are represented on the schematic by lines: every connection has an associated width (in bits). Connection widths are inferred automatically on correct circuits by function `inferConnectionsWidth` code in `common/widthinferrer.fs`. A bus is simply a wire with inferred width > 1.

* Every wire is an ordered list of connected segments, where each segment is vertical or horizontal
* Every wire connects between an output port on a symbol and an input port on a symbol, with the source of a wire being the output leading to a destination input
* Every wire is uniquely associated with an instance of the corresponding Issie `Connection` datatype in `Common\CommonTypes.fs` and provides extra data used by Buswire. The vertices of the schematic wire are defined in the corresponding Connection datatype used by the non-DrawBlock part of Issie. This is read and written to design files by Issie.
    * In order to maintain compatibility with Issie files wires can be completely reconstructed from the corresponding connection. Extra information is inferred, or got by coding vertex coordinates as positive or negative. All coordinates on the SVG are positive, so a negative vertex coordinate can code one bit of information about that vertex. Currently negative vertices are used to represent manually routed segments than therefore do not autoroute when symbols are moved.
* Buswire uses the Wire datatype to represent schematic connections and translates to/from the Connection datatype on load or save. Wire is optimised to make DrawBlock operations: rendering a wire as an SVG figure, changing wires when editing, as simple and performant as possible.


## Key Internal Operations

* `singleWireView`. Each wire is (independently of other wires) *rendered* in the view function to make an SVG shape. Wires render as appropriate lines and text representing width annotations. React is used to cache the rendered state of each wire so that when the view function is re-evaluated any wire with identical `WireRenderProps` does not need to get re-rendered. This allows performant animated drag-and-drop of single wires, or small groups of wires.
* `updateWire` (in `BusWireUpdateHelper.fs`). Adjusts the position of a wire after its endpoints (symbol ports) have been moved, with partial autorouting being prioritised over full autorouting.
   * `autoroute` (in `BusWireUpdateHelper.fs`). Recreates an automatically routed wire between two ports on symbols. This is called repeatedly when symbols are dragged to update their wires.
   * `partialAutoRoute` (in `BusWireUpdateHelper.fs`). The same as `autoroute` but deals with the case where a wire has segments manually routed and therefore which should stay fixed when the end segments are moved to keep the wire attached to a moved symbol. If the wire endpoint moves too far this may no longer be possible, causing the wire to change shape, in which case the wire is autorouted and the manual adjustment is lost.
   * `reverseWire` (in `BusWireUpdateHelper.fs`). The wire is directional, with the tail of wire being joined to the input and the head of wire being joined to the output of an electrical component. `reverseWire` allows the wire to be processed in the opposite way.
* `moveSegment` (in `BusWireUpdateHelper.fs`). Implements manual dragging of individual segments on a wire. Segments drag in a direction perpendicular to the segment. An auto-routed segment becomes manually routed when dragged.
* In order for Sheet to implement drag operations on segments, and select single or multiple wires, each segment must have a bounding box used to make it clickable.
* `makeAllJumps` (in `BusWireUpdateHelper.fs`). When wires cross the horizontal wire must be rendered with a *jump*. Jump positions are expensive to calculate and this is done by after any operation that changes wires finished (not in the middle of a drag-and-drop). This can be seen in `ResetJumps` and `MakeJumps` in `BusWireUpdate.fs`, which only recomputes the jump positions after the drag operation is complete. The jump positions are held in the wire data structures and used when rendering the wire to render visible half-circle jumps.

## Key Interfaces

BusWire interfaces with Sheet and Symbol. Sheet collects user operations (from mouse events and UI operations) and drives Buswire to implement them. It also interrogates Buswire for bounding box information where necessary to decide what on the schematic has been clicked. Symbol hold the current positions of symbols, and hence ports (the endpoints of wires). This information must be used when autorouting.

See the Elmish `Update` function for the exact coding of messages that change the Buswire Model.

## Code


#### Wires and Segments

Wire info is stored as a start position and a list of segments (this is typically 7 but can be more). Segments can be zero length in specific cases. Undraggable segments at each end of a wire "nubs" serve the function of ensuring that wires cannot bend 90 degrees too close to the edge of a symbol.


### Wire jumps versus dots versus radiussed wires

Wire jumps are the old-fashioned way to indicate crossing wires. The more modern way is to use *dots* black disks as join points on T junctions, and not allow 4 segments on the same electrical net to join at a single point - so that all wire crossings are guaranteed not to be wires in two distinct nets. Moving from jumps to black circles would mean some new algorithm development but should be possible and actually faster than the existing jumps, both to render, and to update. Circles are probably a visual improvement over jumps, though one might keep both an allow user choice.

One more readable (unconventional) option is to use radiussed wires.

Currently (2023) all 3 methods are implemented within the `makeAllJumps` operation.

### Wire autoroute

Autoroute currently implements snap-to-position, it should implement symbol avoidance, and auto-space from other wires to reduce the need for finicky manual adjustment. This has the same aim is interactive snap-to-position, but would be done when recreating a wire that did not previously exist.

Segments are represented in a compact rotation and translation invariant form where the wire has an initial orientation determined by which edge of a symbol it connects to. The segment list alternates orientations from this along the list, with the length being positive or negative according to the change in the relevant coordinate.

Segments can be `Auto` or `Manual`. `Auto` segments are rerouted whenever a wire end changes position. `Manual` segments are fixed in place. Partial autorouting will match up segments as best it can until a manual segment is found. Dragging a segment manually marks it manual so such positioning does not get changed. Moving a wire end enough to change the wire topology will reset all its segments to `Auto`. This is a very intuitive interface!

### Segment and wire interactive snap-to-position

Currently there is a *snap-to-position* function that makes it easy to align segments and components.





