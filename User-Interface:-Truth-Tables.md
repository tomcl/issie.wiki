# Overview

The files within the `TruthTables` folder seeks to generate a truth table and then subsequently simplify it as required, due to the presence of Don't Cares. It also allows for the creation of truth tables from a subset of the components and the resolution of incomplete connections as a result. 

# Key Operators

* `CorrectCanvasState` within `TruthTableView.fs` adds relevant connections and IOs for components which are not connected to anything by the creation of dummy IO ports and connections. The width is used in conjunction with `BusWidthInferrer`
* `makeSimDataSelected` provides a simulation view for selected elements
* Operators in `TruthTableReduce.fs` help to reduce the size of the truth table based on don't cares, with `reduceTruthTable'` recursively reducing the truth table until no further changes can be made.
* `TruthTableCreate.fs` creates the truth table by partitioning items into numeric and algebraic inputs, which is then fast simulated (the input values in the fastSimulation are mutable) to get the output values on the RHS.