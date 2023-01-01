Issie has > 60 modules and is implemented as a single component Elmish Model-View-Update application. This is the *simplest* type of Elmish application where all state is contained in a single Model type and there are no separate react components with their own internal state.

## Module splitting

Modules larger than about 600 lines are less convenient to edit - and larger than 1000 lines should be split. Typically modules are split in standard ways into multiple files which are independently compiled:

1. NameHelpers (helper functions specific to module)
2. Name (main code)

or, for the modules that implement their own Elmish messages:

1. Name  (module code)
2. NameUpdate (functions needed to implement messages, and the message match function)

Splitting modules needs to respect F# compile order: function calls can only reference previous modules in the compile order.
Within a source file, normally, all references are backward. If absolutely necessary, all functions can be allowed to be mutually recursive using `module rec`. This is bad practice and not currently used in Issie. A contiguous set of functions can be made mutually recursive using `and` instead of `let` in function definition (similarly types).

## Elmish Tricks

Surprisingly, even with a large application, this works well. The Issie message processing loop is at the end of `Renderer\Renderer.fs`. In order to make execution fast enough a few tricks are used:

### Optimising mouse move messages

Draw Block mouse move messages (the only thing that has very high repetition rate) are dealt with specially - grouping them together into a smaller number of larger moves if the app does not have enough time to process them.

### Memoisation (caching) to prevent unnecessary code execution

Normally you do not need to understand how this works - it is used in a few places in the code and transparent - so you can juts ignore it. If you need to add or chnage what gets memoized you will need to understand this section.

Memoisation is used in various places: DrawBlock component and wire view, main Issie display, simulation, so that when the inputs to a potentially long computation remain the same, the computation does not have to be redone. For examples see:

* https://github.com/tomcl/issie/blob/master/src/Renderer/DrawBlock/SymbolView.fs :: `renderSymbol` (use `FunctionComponent.Of` to cache symbol display)
* https://github.com/tomcl/issie/blob/master/src/Renderer/UI/SimulationView.fs :: `prepareSimulationMemoised` (uses custom mutable data store to prevent simulation being redone when circuit has not changed. The simulation code is complex, see documentation elsewhere)

Note the difference: any function that returns the DOM (what you see on the screen, and returned as part of the Elmish View function output) can be cached with built-in React `FunctionComponent.Of`. Functions that do not return react DOM can be cached in whatever way is wished, using a memoize function such as `Common.Helpers.memoizeBy`, or with some custom equivalent code.

## Elmish Messages

The Elmish model (type Model) is structured using nested models within a single record as follows:

Renderer
  ---> Sheet
         ---> BusWire
                ---> Symbol

The nested models, and their types, are as follows:

| Model data | Model Type | Used by|
|------------|------------|--------|
| a | b | c |

Most of the code is top-level with all messages and model global.

The exception is the Draw Block which comprises Sheet, BusWire, and Symbol modules.

Normally each of these components dispatches messages at the same level. However, it is possible for 


