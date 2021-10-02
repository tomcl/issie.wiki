Sheet is the top-level module in the DrawBlock code implementing an interactive schematic editor. It is driven by commands from the rest of Issie, or user mouse and key events in the schematic pane. In turn it drives Symbol and BusWire modules.

Sheet does a lot of work and is generally well written and complete at the moment.

At a structural level the DrawBlock code is implemented strictly so that Sheet -> BusWire -> Symbol. Because each module has its own Model type, the Symbol code cannot use the BusWire defined Wire type. Arguably this strict division is not helpful. it would be possible, and perhaps nicer, to put all three `Model` types, and all three `Msg` types, together in one single DrawBlock type definition file before any of the DrawBlock code and visible to all of it. That would allow more flexibility in the types of interfaces allowed between blocks, and allow slightly less cumbersome passing of messages.

The current structure works quite well so no need has been seen for a change as yet. That might change.