# Overview

The purpose of the wave simulator is to produce a SVG that is based on the simulation currently running, with the user having a choice of what waves they want to see. This is not just true for waves for electrical components (e.g. counters and logic gates that are clocked by a FF), but also true of how memory is managed in the simulation. For example, if a series of instructions is stored within RAM as a series of hexadecimal numbers, the user can view both the executing instruction and the impact of the instruction on the selected waveforms. The user will also be able to see the effect of instructions on values stored in memory. 

## Simulation Mechanism
* Waveforms consist of many rows (depending on what the user selects) of three columns, the three columns being the label of the waveform, the waveform, and the associated value of the waveform at a given clock cycle. This is given by `nameRows`, `waveRows` and `valueRows` within `WaveSim.fs`.
* `SelectedWaves` has to be called before the three columns are generated.
* If possible, text elements corresponding to the values in the waveforms will be shown
* `refreshWaveSim` is a recursive function that generates waves for extended wave simulations. It can only be called if there has been an initial simulation done. The extension of simulation, if any, is estimated by the length of the initial simulation, and a progress bar created if needed.
* `getWaveValues` in `WaveSimHelpers.fs` obtains the values of waves at each clock cycle as an `int`. The data is stored (with improvements from the FYP) as typed arrays.

## Wave Selection
* The choice of wave depends on the component label, port name, and bit width of wave.
* Functions are present in `WaveSimSelect.fs` that gets names for waves from input and output ports as a subset of all waves that are able to be simulated.