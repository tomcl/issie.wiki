The symbol module displays Issie circuit components (`Component`) on the DrawBlock schematic as schematic *symbols* (`Symbol`). These are usually displayed as rectangular boxes. In addition Symbol keeps track of the input and output *ports* (`Port`) of each symbol. Every symbol is associated with its corresponding Issie component, however symbols can contain extra information to make operation more performant.

## Key Operations

* Symbol rendering
* Symbol movement
* Port position and orientation calculation

## Features

### Symbol rendering

Every distinct component type must be displayed differently, as determined by its `ComponentType`. A good implementation of the possible variations, capturing regularity, would make it much easier to add new components with different symbols. The current code tries to do this but is a mess. cleaning this up would be worthwhile

### Performance

The view function must be fast in the case that no or few symbols are moved.

### Symbol rotation

* For simple symbols (e.g. gates, MUXes) the ability to rotate the symbol would make it easier to write easy-to-read schematics.
* For complex symbols rotation is very difficult because text legends need to be horizontal and will then maybe not fit. Also, for complex symbols, having different rotations may be confusing.

### Port Orientation

Rotation changes all port orientations. Another way to do this is by allowing ports from top or bottom side of symbols. This could be by symbol. For example a MUX select input should be at the bottom of the symbol, not the LHS as now. Or customisable (with a suitable drag-and-drop UI) on custom component symbols, where the ability to move some ports to any side of the symbol would be good.

### Port Arrangement

On custom components it would be nice to add space between different sets of ports on one side to distinguish different logical groupings of signals.

### Orientation Issues

The current symbols have consistent port orientation:

* Inputs are always on the LHS
* Outputs are always on the RHS

This greatly simplifies BusWire routing and slightly simplifies symbol rendering. Allowing symbol rotation or port orientation makes things more complex:

* For the user, if then it becomes less clear whether a wire going to a component is an input or an output
* For the implementor. Particularly BusWire must implement code for every distinctly oriented type of connection, although it can use symmetries to simplify. Thus, the routing of a connection from a Right to a Top or Bottom port will have 2 or 4 segments. Whereas from Right to Left (as now) must have 3 or 5 segments.
* User confusion can be reduced by limiting which components can be rotated - symbols with text are difficult to rotate properly - and by annotating ports on custom components with status IN or OUT (or this could be done as arrows on wires for these components).

In principle there are 12X2 + 4 = 28 distinct types of routing needed based on port orientation and component positions if all orientations are allowed. Using symmetries (4 rotations + reflection) can reduce this to 5 types. If wires are represented using relative changes for each segment - e.g. turn right or turn left and length of segment with the right or left turn managed using a positive or negative length - symmetries can be easy to incorporate into routing code.

