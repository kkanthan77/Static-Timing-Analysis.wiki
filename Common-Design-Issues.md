# Common Issues
# Antenna Effect or Plasma Induced Gate Oxide damage

* Gate Oxide of a MOS transistor is the most sensitive part and special care needs to taken to prevent it from getting damaged.

* This arises due to the plasma etching process during the fabrication of VLSI chips.

* Though this happens during the fabrication stage, fabrication lab provides the antenna rule file which must be checked and designed should be cleaned during the physical sign-off stage.

* FEOL - Front End of the Line, this involves the fabrication of all MOS transistors.
  BEOL - Back End of the Line, this involves the fabrication of metal interconnects. Antenna effect comes into picture during BEOL.

### Plasma Etching

* A process used to fabricate the metal interconnects.

* This is a dry and anisotropic etching process, used for selective etching. It contains high energetic ions and radicals which get collected by the metal interconnects while the etching of metal interconnects.

### Antenna Effect

* The amount of charge accumulated depends on the surface of the interconnect. 

* These collected ions increase the potential of the interconnect and if the interconnect is connected to the poly gate, ultimately the potential of the gate will increase.

* Due to the increased potential of the gate, a drainage path may be formed through the gate oxide to substrate to balance this extra charge accumulation. 
 
* If the accumulated charge is high, the drained path through the gate oxide may either breakdown the gate oxide which leads to the permanent damage of the MOSFET. 

* The metal interconnect which collects the plasma(ions) and is connected to the gate is basically termed as the **_antenna_**.

### Methods to overcome Antenna Violation

* a. Reduce the amount of charge accumulated and this is achieved by reducing the area of metal interconnect connected to the gate of a transistor.

* b. Increase the gate area so that the ratio ( Metal Area/ Gate Area ) becomes lesser than the permitted ratio.

* c. Provide an alternative path to get discharge the accumulated charges on the gate of the transistor which is the addition of the _**antenna diode**_.


### Antenna Rule

* Ratio of the metal area connected to the gate to the total area of the gate.

* Antenna area/ Gate area < Maximum antenna ratio


### Three basic techniques to prevent antenna violation

* _**Metal hopping**_

  Break the lengthy metal into small pieces and using jumpers route them through other metal layers.
  This is called jumper insertion of metal hopping.
  
* **_Floating gate attachment_**
   
  * Effective gate area can be increased by attaching a dummy transistors. This  will decrease the antenna ratio and help meeting the antenna rule. 
  * We attach the input of buffer/ inverter to the concerned net and leave the output floating. This will increase the effective gate area.
  
* _**Antenna diode**_
  
  * Should be kept near to the gate and reverse biased.

# Latch-up in CMOS

### Latch-up
* This is a condition where a low impedance path is formed between supply pin and ground.