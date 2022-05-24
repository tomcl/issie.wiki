## Introduction

Issie simulation contains some legacy technical debt because the original simulation method has been replaced by a completely different one.

### Original Method

Issie sheets are recursively examined and turned into `SimulationGraph` datastructures each of which contains one `SimulationComponent` for each corresponding `Component`. Custom component instances of a given component have the underlying sheet graph shared (not copied) as a `SimulationGraph`. The resulting large linked `SimulationGraph` is then simulated by recursively pulling values required for each input from the corresponding connected output, evaluating components as needed to obtain values. Sequential logic is implemented by holding current state in the component definition and having a `feedClock` operation that updates state to its correct value for the next cycle.

This method of simulation has the dubious merit of being purely functional, with no immutable data. It is slow, and does not correctly deal with sheets that combine combinational and clokced outputs in sufficiently complex ways.

Therefore this method was abandoned and is no longer used. However, `SimulationGraph` and `SimulationComponent` structures are still generated and used as an intermediate step in implementing the new *Fast Simulation*.

### Fast Simulation

The current simulation method is *much* faster - probably close to optimal - and conceptually simpler. It consists of the following steps:

1. Turn circuit into a `SimulationGraph` (for convenience)
2. Turn `SimulationGraph` into a sea of interconnected `FastSimulation` components, removing sheets boundaries.
3. Order components linearly so that evalutation can proceed with all inputs guaranteed to be already evaluated
4. Simulate filling up arrays of time-step data for one for each circuit node. The simulation object is very large and contains simulation results for (a large number of time steps) of time.
   * To allow arbitrary-length simulation these arrays are managed as circular buffers so that data from the last 500 simulation steps only is available.
   * The simulation results are cached so that they are only recomputed when this is necessary and do not normally make the view function very low.