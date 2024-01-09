### On-Chip Variation

* Process and environmental parameters may not be uniform across different portions of the die. 

* Due to process variations, identical MOS transistors in different portions of the die may not have similar characteristics. These are due to process variations within a die.

* Different portions of the design may also see different power supply voltage and temperature. It is therefore possible that two regions of the same chip are not at identical PVT conditions. There differences arise due to many factors, including:

    ***On Chip Variations:***
    * IR drop variation
    * Voltage threshold variation of the PMOS or the NMOS device
    * Channel length variation of PMOS or NMOS
    * Temperature variations due to local hot spots
    * Interconnect metal etch or thickness variations impacting the interconnect resistance or capacitance

* These variations can affect the wire delays and cell delays in different portions of the chip. 

* OCV effect is typically more pronounced on clock paths as they travel longer distances in a chip. 

* STA can include the OCV effect by derating the delays of specific paths, that is, by making those paths faster or slower and then validating the behaviour of the design with these variations.

* The cell delays or wire delays or both can be derated to model the effect of OCV.
* Cell and net delays can be derated using the **_set_timing_derate_** specification.

### Common Path Pessimism (CPP) or Clock Reconvergence Pessimissm Removal (CRPR)

* Applying different derating for the launch and capture clock is overly pessimistic as in reality this part of the clock tree will really be at one PVT condition, either as a maximum path or a minimum path, but never both at the same time.

* The pessimism caused by different derating factors applied on the common part of the clock tree is called Common Path Pessimism (CPP).

![image](https://github.com/kkanthan77/Static-Timing-Analysis/assets/151114338/370d8daf-0acf-4e22-b818-95d0e4dc969c)

* CPPR is the removal of artificially induced pessimism between the launch clock path and the capture clock path in timing analysis.

* CPP itself is the delay difference between along this common portion of the clock tree due to different deratings for launch and capture clock paths.

* The difference between the minimum and the maximum arrival times of the clock signal at the common point is the CPP. 

* The common point is defined as the output pin of the last cell in the common portion of the clock tree.

  CPP = Late Arrival Time @ common point - Earliest Arrival time @ common point

* OCV variations modeled by these derating factors can increase the minimum clock period which in turn reduces the maximum frequency of operation of the design.

### Analysis with OCV at worst PVT condition

  TBD

### HOLD analysis with OCV

  TBD

### Time Borrowing (Cycle Stealing)

* This occurs at a latch.

* In a latch, one edge of the clock makes the latch transparent, that is, it opens the latch so that output of the latch is the same as the data input; this clock edge is called the opening edge.

* The second edge of the latch closes the latch and data present at the input cannot be available at the output, this is called closing edge.

* Data should be ready at a latch input before the active edge if the clock. Since, a latch is transparent when the clock is active, data can arrive later than the active edge, that is, it can borrow times from the next cycle. 

* If such time is borrowed, the time available for the following stage is reduced.

### Observation

* The first rule in timing to a latch is that if the data arrives before the opening-edge of the latch, the behaviour is modeled exactly like a flip-flop.

* The second rule applies when the data signal arrives while the latch is transparent (between opening and closing edge). The output of the latch, rather than the clock pin, is used as the launch point for the next stage. 

### Clock Gating checks

* A clock gating check occurs when a gating signal control the path of a clock signal at a logic cell.

* **One condition** for  a clock gating check is that the clock that goes through the cell must be used as a clock downstream.

* The downstream clock usage can be either as a flip-flop clock or it can fanout to an output port or as a generated clock that refers to the output of the gating cell as its master.

* If the clock is not used as a clock after the gating cell, then no clock gating check is inferred.

* **Another condition** for the clock gating check applies to the gating signal. The signal at the gating pin of the check should not be a clock or if it is a clock, it should not be used as a clock downstream.

### Types of clock gating checks inferred

* Active-high clock gating check : Occurs when the gating cell has an and or a nand function
* Active-low clock gating check  : Occurs when the gating cell has a nor or an or function