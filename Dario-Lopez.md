Saturday 10/28/17
Downloaded Microsoft Project into computer. Also, we did meet with the team to touch base on our project. We worked on setting up milestones and setting up tasks. We broke down the project into tasks to make it more manageable and to set up goals. We also worked on a testing board prototype for a Chip. 


Sunday 10/29/17
Worked with Steven on soldering 74HC132 chip into a Copper board and wiring this chip to Arduino and LCD display.
We finished wiring but did not test it (I mean we did not measure resistance, inductor or capacitance). The reason we did not measure or test the board is that we need to download and set up a couple of libraries for the Arduino code to work. 

NEXT WEEK: we need to test and download libraries in to Arduino. Also, we need to test, revise and review circuit and schematics.

Monday 11/6/17

The group met on to discuss the schematic, the layout, Homework 5, power supply and miscellaneous things pertaining to the Project. 

Tuesday 11/7/17
Worked with Steven to test the RLC meter.

We obtained a thru hole 74HC138 Chip to test our circuit. initially, Steven was using a Surface mounted chip. He had problems building a prototype board. But with the Thru hole chip, we were able to test our circuit. The part of the circuit that measure capacitor works, although some debugging or more testing needs to be done to improve accuracy. We were not able to measure Resistance or inductance with this prototyping board since the frequency of the clock signal set by our RCL is in the Mega Hertz. Since we are using a breadboard we think that this high frequency is causing a lot of noise and our circuit is not working properly. We might need to build and solder our circuit in a small prototyping board with very small wires as possible to make sure our circuit does not have noise.
We think that the high frequency is making noise, and the breadboard is also adding parasitic capacitance to our circuit. This is either making our circuit to oscillate to slow or too fast (making it very unstable). More debugging needs to be done to determine cause of problem. 

Wednesday 11/8/17
Helped Kimi on HW 5 (block diagram) for a short time. Also, She and I worked on HW 5 on The prior day as well.

I emailed the group about the possibility of getting more parts from DG key, specially USB connector for adding power supply to our prototyping board. 

I purchased 6 more 74HC138 chips form surplus gizmos. These chip are backup chips (testing chips) in case we have problems with the ones we have now. 

We will continue to work on testing this weekend. We need to polish our Layout, Schematic, and touch up our design accordingly. We need to probably meet again soon to discuss progress and requirements. We need to debug and test (lots of debugging this weekend. 

 
NEXT WEEK: We will meet again to continue working and look at where we are at.
  
Monday 11/13/17 (Date of this entry in wiki)
Met on Sunday on (11/12/17) to work on breadboard prototype. We tested Circuit on Breadboard. We continue to have issues to measure inductance. 
We decided to used a PCB board and solder out circuit. This circuit improved our measurement (we were able to measure RLC values) but we still had issues with measuring inductance some inductance. Our circuit still had noise.

We decided to soldered another circuit but this time on a piece of Copper board (New York Style). 
This board improved our measurement (this style of board reduced the noise dramatically).  We were able to finally measured all RLC values and they were within +- 10 %.

This week our plan is to work on calibration of the Meter and also start getting some data (spread sheet of different Values). Compare this values with RLC meter from Tektroniks Lab. 

We also need to work on layout. Specifically add USB to serie 6 Pin Female part to our lay out. Also we need to add ICSP to our layout. ICSP will be used to booth Arduino libraries to our Atmega chip. 

The group is meeting on Tuesday to work on the above details. 

We are in good shape as of now. we are some kind of certain that our final board will work better (will hopefully be less noise since it will have less wires).  