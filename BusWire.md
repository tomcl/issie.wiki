
BusWire is part of the DrawBlock code in Issie which implements a drag and drop schematic editor. Buswire implements the wires (or busses) on the schematic. Electrical connections between components are represented on the schematic by lines: every connection has an associated width (in bits). Connection widths are inferred automatically on correct circuits by function `inferConnectionsWidth` code in `common/widthinferrer.fs`. A bus is simply a wire with inferred width > 1.

* Every wire is an ordered list of connected segments, where each segment is vertical or horizontal
* Every wire connects between an output port on a symbol and an input port on a symbol
* Every wire is uniquely associated with an instance of the corresponding Issie `Connection` datatype in `Common\CommonTypes.fs` and provides extra data used by Buswire. The vertices of the schematic wire are defined in the corresponding Connection datatype used by the non-DrawBlock part of Issie. This is read and written to design files by Issie.
    * In order to maintain compatibility with Issie files wires can be completely reconstructed from the corresponding connection. Extra information is inferred, or got by coding vertex coordinates as positive or negative. All coordinates on the SVG are positive, so a negative vertex coordinate can code one bit of information about that vertex. Currently negative vertices are used to represent manually routed segments than therefore do not autoroute when symbols are moved.
* Buswire uses the Wire datatype to represent schematic connections and translates to/from the Connection datatype on load or save. Wire is optimised to make DrawBlock operations: rendering a wire as an SVG figure, changing wires when editing, as simple and performant as possible.


## Key Internal Operations

* `singleWireView`. Each wire is (independently of other wires) *rendered* in the view function to make an SVG shape. Wires render as appropriate lines and text representing width annotations. React is used to cache the rendered state of each wire so that when the view function is re-evaluated any wire with identical `WireRenderProps` does not need to get re-rendered. This allows performant animated drag-and-drop of single wires, or small groups of wires.
* `updateWire`. Adjusts the position of a wire after its endpoints (symbol ports) have been moved.
   * `autorouteWire`. Recreates an automatically routed wire between two ports on symbols. This is called repeatedly when symbols are dragged to update their wires.
   * `partialAutoRoute`. The same as `autoroute` but deals with the case where a wire has segments manually routed and therefore which should stay fixed when the end segments are moved to keep the wire attached to a moved symbol. If the wire endpoint moves too far this may no longer be possible in which case the wire is autorouted and the manual adjustment is lost.
* `moveSegment`. Implements manual dragging of individual segments on a wire. Segments drag in a direction perpendicular to the segment. An auto-routed segment becomes manually routed when dragged.
* In order for Sheet to implement drag operations on segments, and select single or multiple wires, each segment must have a bounding box used to make it clickable.
* `makeAllJumps`. When wires cross the horizontal wire must be rendered with a *jump*. Jump positions are expensive to calculate and this is done by after any operation that changes wires finished (not in the middle of a drag-and-drop). The jump positions are held in the wire data structures and used when rendering the wire to render visible half-circle jumps.

## Key Interfaces

BusWire interfaces with Sheet and Symbol. Sheet collects user operations (from mouse events and UI operations) and drives Buswire to implement them. It also interrogates Buswire for bounding box information whre necessary to decide what on the schematic has been clicked. Symbol hold the current positions of symbols, and hence ports (the endpoints of wires). This information must be used when autorouting.

See the Elmish `Update` function for the exact coding of messages that change the Buswire Model.

## Code improvements

Parts of the Buswire code have been incrementally rewritten and are locally good, other parts remain the original code which was poorly written. The overall data structures and code organisation have not been changed and need overhaul. One particular issue is how best to represent segmented wires (the `Wire` record). See below.

#### Segments

The current segment representation has a very large amount of redundant data. Rewriting all with a less-redundant data structure would simplify the code, and , if done carefully, make more performant. The problem at the moment is that the wire datatype represents what is rendered (a set of segments) rather than the wire itself.
* All wires have 7 segments even though some are not used and zero length
* Segments have two organisations (right-to-left, an autorouted 5 segment line, and left-to-right, and autorouted 3 segment line). These are coded into the 7 available segments
* Each segment is specified by two endpoints (4 coordinates) and a direction (which is determined by the coordinates). Because wires must be perpendicular and orthogonal all that is really needed is one coordinate per segment (its length) and what is the type of wire (left-to-right or right-to-left).

## Feature Upgrade

### Performance

BusWire works pretty well, but would benefit from being faster on very large schematics. The main requirement is fast execution of the view function when nothing has changed. Although there is no rendering the wireRenderProps of every single wire must be recreated from the model. Adjusting `WireRenderProps` and `Wire` datatypes might help with this. In addition anything else that gets redone every time the view function is called matters. Issie has easy-to-use instrumentation that allows the time of any function to be checked while using Issie.

### More flexible routing

Wires should work with any orientation at either end. See the Symbol page for comments on this. If an optimal *relative position* data structure is used to represent segments it should be quite easy to incorporate rotation and reflection symmetries so that the code needed for the many different cases is much simpler.

### Wire jumps versus dots.

Wire jumps are the old-fashioned way to indicate crossing wires. The more modern way is to use *dots* black disks as join points on T junctions, and not allow 4 segments on the same electrical net to join at a single point - so that all wire crossings are guaranteed not to be wires in two distinct nets. Moving from jumps to black circles would mean some new algorithm development but should be possible and actually faster than the existing jumps, both to render, and to update. Circles are probably a visual improvement over jumps, though one might keep both an allow user choice.

### Smart wire autoroute

Autoroute could implement snap-to-position, symbol avoidance, and auto-space from other wires to reduce the need for finicky manual adjustment. This has the same aim is interactive snap-to-position, but would be done when recreating a wire that did not previously exist.

### Segment and wire interactive snap-to-position

Currently there is no *snap-to-position* that makes it easy to remove kinks from wires. That is because "snap-to-position" on drag is currently symbol-based and not very useful. The same mechanism currently used to make symbols align with gridlines could be used to make it easier to adjust symbols or wire segments so that connecting wires have no kinks, or segments on one so that they align: prefer T-junctions over staggered junctions, separate parallel adjacent segments by standard minimum separation, etc).





