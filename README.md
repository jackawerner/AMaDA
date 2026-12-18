# AMaDA
Audio Mixer and Discrete Amplifier

## PROJECT GOALS:
- Create an amp that performs (and more importantly sounds) superior to my JDSLABS Atom Amp
- Add mixing between the DAC and one of the two analog inputs (switching between both manually)
- allow headphone output and speaker output (switching between both manually)
- NO LLMS AFTER PHASE 0

## ROADMAP
- PHASE 0: Scope
  - review project scope for realism
  - ~~define literary resources~~
- PHASE 1: Research and Calculations
  - benchmark JDSLABS Atom Amp for baseline specs
  - choose amp and mixer specs and targets
  - use literary resources from phase 0
  - calculate all required components for the circuit
- PHASE 2: Simulation and Schematics
  - create schematics for each section of the circuit
  - use LTSpice to test each section
  - repeat phase 1 if any section is not performing correctly
  - create full circuit schematic in Altium
- PHASE 3: Hardware Testing
  - breadboard out each circuit section individually
  - test using lab equipment
  - repeat phases 1 and 2 if any major errors
  - protoboard the entire circuit
  - measure specs using lab equipment
  - if specs significantly below baseline, repeat phase 1 and 2
- PHASE 4: PCB Design
  - use literary resources from phase 0
  - use Altium to design 4 layer audio PCB
- PHASE 5: PCB Assembly and Testing
  - assemble components on PCB
  - benchmark amp using identical setup to JDSLABS Atom Amp baseline benchmark
  - if specs below JDSLABS baseline, repeat from phase 1
- PHASE 6: Beautify
  - perfect user control systems and components (repease phases 4 and 5 if needed)
  - design 3D printed housing
  - process 3D printed housing for looks (i.e. sand, paint, etc)

## Literary Resources
- Audio Power Amplifier Design (6th ed.) by Douglas Self
- Small Signal Audio Design (4th ed.) by Douglas Self
- Intuitive Analog Circuit Design (2nd ed.) by Marc Thompson
- Linear Circuit Design Handbook by Hank Zumbahlen
- Op Amp Applications Handbook by Walt Jung
- The Circuit Designer's Companion by Peter Wilson and Tim Williams
- EMC for Product Designers (5th ed.) by Tim Williams
- Self on Audio (3rd ed.) by Douglas Self
- High Performance Audio Power Amplifiers by Ben Duncan
- Valve and Transistor Audio Amplifiers by John Linsley Hood
