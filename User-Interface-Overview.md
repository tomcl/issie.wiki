# Key Operations
The user interface controls the generation of elements, notably the results of the wave simulation and the truth tables. Key files include:
* `MainView`,`ModelType` and `ModelHelpers`: top-level design of Issie UI.
* `WaveSim`: Corresponds to the Wave Simulator, displaying values to an appropriate number of clock cycles as scaled on the screen, and the values for the highlighted clock cycle. Also includes functions for updating waves as the simulation is extended.
* `TruthTable`: Generates truth table based on function input. Functions to reduce truth tables on don't cares and common outputs are present.
* `CatalogueView`: Describes the right-hand-side menu together with `SelectedComponentView`.
*  `CustomCompPorts`: Manages the presence of custom components and how the I/O of a constituent component changing may affect the top-level design, while highlighting new bad connections as required.
* `MemoryEditorView`: Allows the editing of memory elements (e.g. RAM)

Please refer to the individual pages on WaveSim and TruthTable for a more in-depth explanation of the two modules.