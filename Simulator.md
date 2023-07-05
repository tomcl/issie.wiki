## Simulation Pages
`Simulation.fs`: Top-level information on the simulation process
`Numberhelpers.fs`: Allows for the conversion of different types of numerical values between binary, hexadecimal and decimal
`Synchronoushelpers.fs`: Deals with synchronous logic. Refer to this page for more information.
`CanvasStateAnalyzer.fs`: Ensures that certain checks are in place for a successful simulation. These conditions cannot be violated by user behaviour.
`SimulationGraphAnalyzer.fs`: Analysis of simulation graph results. Refer to this page for more information


## Simulation Process
`Simulation.fs` consists of the top-level functions to run a simulation, which are: 
1. Building a simulation graph made of SimulationComponents.
2. Merging all the necessary dependencies.
3. Analyse the graph to look for errors, such as unconnected ports, combinatorial loops, etc...
4. Setting the values of the input nodes of the graph to kickstart the simulation process.