## Introduction

Adding a new component is now a very easy process because of the powerful `Ionide` IDE. All you need to do is add your component in the `Common/CommonTypes.fs` file under the `type ComponentType` definition and in the same file add it to `JSONComponent.ComponentTypes` as well (in the `module JSONComponent`).

`Ionide` will then identify all the incomplete pattern matches (when matching `ComponentType`) and guide you to the files that require changes. 

Apart from the incomplete pattern matches, you must also create the component's creation button and popup, which is done in the `UI/CatalogueView.fs` file.

Another thing not obvious from the pattern match warnings is that you need to edit
some simulation functions as well (see below for exact procedure).

Last but not least, you can customise your symbol in `DrawBlock/SymbolView.fs` by speicifying the `points` and `additions` and giving details for your component in the following functions:
1. `getPrefix`
2. `portNames`
3. `getComponentLegend`

Ionide won't identify a missing pattern in the aforementioned cases because the wildcard pattern `_` is used in them.

## Step-By-Step

The full procedure will be analysed here following this format:
```
Directory
- File
  - function1
  - function2
```

### Common

- CommonTypes.fs
  - `type ComponentType` (add the new component)
  - `type ComponentType` in `module JSONComponent` (add same component)
- WidthInferer.fs
  - `calculateOutputPortsWidth` function


### DrawBlock

- Symbol.fs
  - `getPrefix` function
  - `portNames` function
  - `getComponentLegend` function
  - `getComponentProperties` function
  - `getSymbolColour` (if you don't want the default yellow colour)
- SymbolView.fs
  - `points`, `additions` (variables inside the `drawSymbol` function)

### Simulator

- Builder.fs
  - `getDefaultState` function
- FastCreate.fs
  - `getPortNumbers` function
  - `findBigIntState` function
  - `addComponentWaveDrivers` function
- FastReduce.fs
  - `fastReduce` function
  - `fastReduceFData`
- SynchronousUtils.fs
  - `hasSynchronousComponents` function
  - `couldBeSynchronousComponent` function
- Verilog.fs
  - `getVerilogComponent` function

### UI

- CatalogueView.fs
  - add component's button (HTML) (in `viewCatalogue` function)
  - create Popup function
- SelectedCompView.fs
  - `makeDescription` function
- WaveSim/WaveSimHelpers.fs
  - `getCompDetails` function
- WaveSim/WaveSimSelect.fs
  - `getInputPortName` function
  - `getInputName` function
  - `getOutputName` function
  - `getOutputPortName` function
