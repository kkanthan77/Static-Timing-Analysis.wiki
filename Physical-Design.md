# Physical Design 

* The process of converting a synthesized gate-level netlist into a layout

## Inputs for Physical Design

### Gate level Netlist (.v)

* A netlist is a representation of the connectivity and logical relationships between different components and elements within the design.

* It contains the information about the following 
 
  * _**Components**_ like flip-flops, gates and other logic cells.
  * _**Connections**_ between the components that allow information to flow through the circuit
  * _**Circuit relationships**_ like the logic gates and functions that describe how the inputs to the circuits are combined to produce the desired output
  * _**Timing information**_ like how the delay values are associated with interconnections which are to ensure proper signal propagation and synchronization.

### Synopsys Design constraints

* The following constraints are given to the design using SDC file
 
   * ***_Timing_***
   * ***_Power_***
   * ***_Area_***

