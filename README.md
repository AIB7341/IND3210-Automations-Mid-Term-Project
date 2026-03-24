# IND3210-Automations-Mid-Term-Project
# IND3210-Automation-Mid-Terrm-Project
Automations Projects for Fischer Technic Mini Factory
Factory 4.0 - Multiprocessing + Sorting Line + Pickup Station + Warehouse

Objective

With your assigned lab partner, you will need to get the entire factory working. After placing a colored part on the outside of the Kiln it should be correctly processed through the Multiprocessing Station, the Sorting Line, the Pickup Station, and the Warehouse.  

You should leverage previously developed code and the warehouse example available on the GitHub repository:
https://github.com/njpatter/IND_3210_2026_SpringLinks to an external site. 

Points will be removed for incorrect factory operation including, but not limited to, the following:

Motors stalling during movement attempts through end stop switches
Colored parts falling out of any of the factory stations
Pickup Station Reliability less than 83% (5 out of every 6 should be successful)
Suggestions for improvement when using encoder motors
Re-home after each movement
Pause for a moment after homing
Unify counts to final off-loading position
  

Multi-Processing Station:

The Multi-processing station should start when a workpiece is placed through the kiln light barrier. The kiln has a carriage with two limit switches, a heating lamp, and a pneumatic door. The suction gripper carriage has two limit switches, a pneumatic plunger, and a pneumatic gripper. The turntable has three position switches, a saw, a motor for rotation, and a pneumatic ejector. The conveyor belt is controlled by a motor and has a light barrier at its exit location. A single compressor is connected to each of the pneumatic components.

The part should be exposed to the kiln heating lamp for 5 seconds and the part should pause at the saw station for 3 seconds. 

Pinout:

Connected Accessory	Pin # on Module	                        Slot     Module Number
Reference switch turntable (suction position)	              1	            1
Reference switch turntable (conveyor belt position)	        2	            1
Light barrier end of conveyor belt	                        3	            1
Reference switch turntable (sawposition)	                  4	            1
Reference switch suction (turntable position)	              5	            1
Reference switch oven feeder inside	                        6	            1
Reference switch oven feeder outside	                      7	            1
Reference switch vacuum (kiln position)	                    8	            1
Light barrier kiln	                                        9	            1
Turn motor turntable clockwise	                            1	            2
Turn motor turntable counter clockwise	                    2	            2
Conveyor belt motor forwards	                              3	            2
Motor saw	                                                  4	            2
Retract oven feeder motor	                                  5	            2
Extend oven feeder motor	                                  6	            2
Vacuum towards oven motor	                                  7	            2
Vacuum towards turntable motor	                            8	            2
Lamp kiln	                                                  9	            2
Compressor	                                                10	          2
Valve vacuum	                                              11	          2
Valve lowering	                                            12	          2
Valve kiln door	                                            13	          2
Valve feeder	                                              14	          2
 

 

Pickup (Robot Arm) Station:

The Pickup Arm needs to pick up workpieces from the Sorting Line and place them into the High-Bay Warehouse. The Pickup Arm has three encoder motors which drive horizontal, vertical, and rotational motion. Each axis has a limit switch for positioning. The Pickup Arm also has a compressor which provides pressure to operate its vacuum gripper.

Pinout:

Connected Accessory	Pin # on Module	                        Slot     Module Number
Vertical reference switch	                                  1	            1
Horizontal reference switch	                                2 	          1
Turn reference switch	                                      3	            1
Encoder vertical pulse 1	                                  5	            1
Encoder vertical pulse 2	                                  6	            1
Encoder horizontal pulse 1	                                7	            1
Encoder horizontal pulse 2	                                8	            1 
Turn encoder pulse 1	                                      9	            1
Turn encoder pulse 2	                                      10	          1
ColorWaitingWhite (From Sorting Line)	                      11	          1
ColorWaitingBlue (From Sorting Line)	                      12	          1
ColorWaitingRed (From Sorting Line)	                        13	          1
WarehouseReady (From Warehouse)	                            14	          1
Vertical motor up	                                          1	            2
Vertical motor down	                                        2	            2
Horizontal motor backwards	                                3	            2
Horizontal motor forwards	                                  4	            2
Turn motor clockwise	                                      5	            2
Turn motor anti-clockwise	                                  6	            2
Compressor	                                                7	            2
Valve vacuum	                                              8	            2
WarehouseSignal (To Warehouse)	                            9	            2


