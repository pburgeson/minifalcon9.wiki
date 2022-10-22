# Rocket v1 Design Journal
Record of design process and decisions made for rocket v1.

## 2022-10-22 - Avionics Block Diagram v1
Created first pass at block diagram for the flight computer which encapsulates all of the avionics for the v1 rocket.  Next step will be to start creating the schematic for the complete flight computer.  I will rely on components sold by Sparkfun electronics as they make their schematics available.

![Rocket v1.0 Concept](https://github.com/pburgeson/minifalcon9/blob/master/avionics/Avionics%20Block%20Diagram%20v1.png)

## 2022-10-14 - Ejection Charge Placement Change
Tweaked concept to place ejection charge on the fixed avionics housing.  This eliminates the issue of having the wiring for the ejection charge be attached a moving bulkhead.  This created a new issue of protecting the parachute from the ejection charge.  A moving bulkhead is shown, but some simple wadding may be an easier, more reliable solution.

![Rocket v1.0 Concept](https://github.com/pburgeson/minifalcon9/blob/master/mechanical/Rocket%20V1/Rocket%20v1_1%20Concept.png)

## 2022-10-13 - New Rocket Concept
Designed new concept and reorganized project with version.  New concept uses custom avionics with an 18650 battery.  Ejection charge controlled by flight computer.  The parachute will be protected by placing the ejection charge on a moving bulkhead above the parachute. The engine doesn't have any significant restraining clips as it would have an ejection charge and therefore should only be pushed into the rocket.  Like the v0 design (formerly Basic Model Rocket), the nose cone has a nose cone 3D printed as a single piece.
mechanical/Rocket V1/Rocket v1_0 Concept.png

![Rocket v1.0 Concept](https://github.com/pburgeson/minifalcon9/blob/master/mechanical/Rocket%20V1/Rocket%20v1_0%20Concept.png)

## 2020-10-11
Closed bottom of integrated tail to support ejection charge.  I considered closing the top off but that would have created substantially more support material that would have to be removed after printing. Testing ejection charge may prove a need to reduce volume between the engine and the nose cone.

## 2020-10-08
Test fit on rocket body and adjusted accordingly.  Took 2 partial prints to get fit right.

## 2020-10-07
Design first version of 3D Printed Integrated Tail.  It includes fins, engine mount, and launch lug.
![Integrated Tail v1 View 1](https://github.com/pburgeson/minifalcon9/blob/master/mechanical/Rocket%20v0/Integrated%20Tail%20v1%20View%201.jpg)
![Integrated Tail v1 View 2](https://github.com/pburgeson/minifalcon9/blob/master/mechanical/Rocket%20v0/Integrated%20Tail%20v1%20View%202.jpg)

## 2020-10-06
3D Printed update to design to address issues from 10-5.  This version worked quite well.  I increased the width of the engine clips and made them thicker.  Widening the clips also stiffened the system but I'd say it was still a bit flimsy.  The wall thickness was higher but it required the printer to vibrate back and forth for the interior where I was going for a smooth 3 smooth shells.  I'll reduce wall thickness slightly to try to address this.  I may need to just get the open source controller for my printer to have more control.

[CAD Model](https://a360.co/30GIt5Y)

![Engine Clips](https://github.com/pburgeson/minifalcon9/blob/master/mechanical/Rocket%20v0/Engine%20Clips%20-%2010-6.jpg)

## 2020-10-05
Engine mount concept was printed.  Changes are needed:
* Engine was way too loose of a fit.  It appears that the engine is actually 17.64 mm instead of 18 mm
* Clip flange did not print well.  Will need to make larger in some form
* Clip was too elastic.  Need to stiffen
* One clip side was bonded to wall of engine mount.  Will need to increase gap between clip and wall
* Engine mount was a bit flimsy.  Need to increase wall thickness

All in all, this was a good test.  In hindsight, I should definitely taken measurements from the engine itself before printing.  I considering adding a metal slip so that the 3D printed parts would just need holes.  While appealing, I did not want to get myself into a situation where a small metal clip would have to be precisely formed to fit adequately.  That and the issue of having additional parts made me feel that I should simply come up with a better single part to fit all needs for the engine mount.

## 2020-10-02
Create a concept for a 3D printed integrated tail section.  Intent is that this is inserted into body tube and is engine mount and fins in one continuous part.  Must be sure to leave room glue the part in place.

![Concept Sketch](https://github.com/pburgeson/minifalcon9/blob/master/mechanical/Rocket%20v0/Integrated%20Tail%20Section%20Concept%20Sketch.png)