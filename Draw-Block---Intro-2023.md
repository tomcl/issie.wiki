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

See other wiki pages for more details on Sheet, BusWire, and Symbol.