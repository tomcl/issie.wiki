The symbol block displays Issie circuit components (`Component`) on the DrawBlock schematic as schematic *symbols* (`Symbol`). These are usually displayed as rectangular boxes. In addition Symbol keeps track of the input and output *ports* (`Port`) of each symbol. Every symbol is associated with its corresponding Issie component, however symbols can contain extra information to make operation more performant.

## Key Operations

* Symbol rendering
* Symbol movement
* Port position and orientation calculation

## Features

### Symbol rendering

Every distinct component type must be displayed differently, as determined by its `ComponentType`. A good implementation of the possible variations, capturing regularity, would make it much easier to add new components with different symbols. The current code tries to do this but is a mess. cleaning this up would be worthwhile

### Performance

The view function must be fast in the case that no or few symbols are moved.

### Symbol rotation and flipping

* All symbols except custom components can be rotated (multiples of 90 degrees) and flipped by a Transform.
* Custom Components cannot be rotated by a Transform. However, their ports can be arbitrarily re-ordered and moved. Rotating a custom component rotates the component ports around its edges and is similar to otehr component rotation - except that the movement of ports changes the symbol dimensions.

### Port Orientation

Rotation changes all port orientations. Another way to do this is by allowing ports from top or bottom side of symbols. This could be by symbol. For example a MUX select input should be at the bottom of the symbol, not the LHS as now. Or customisable (with a suitable drag-and-drop UI) on custom component symbols, where the ability to move some ports to any side of the symbol would be good.

### Port Arrangement

On custom components it would be nice to add space between different sets of ports on one side to distinguish different logical groupings of signals.



