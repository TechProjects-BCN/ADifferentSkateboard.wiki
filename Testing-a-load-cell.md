Welcome to the ADifferentSkateboard wiki!

This is an outline for testing the load cell taken out of the scale at CIC.

A load cell is basically a device that changes its resistance under load

![image](https://github.com/TechProjects-BCN/ADifferentSkateboard/assets/4332426/62b5891a-6040-4a74-9454-b9401bab95a5)

The bathrooms scale at CIC has four similar devices, and one has become detached from the controller board.  
The cable for that one is a flat ribbon with gold ends.

# Measuring  
Can the students use a meter to:

* Measure the resistance of each wire pair to determine which of the gold wires corresponds to the
  * Common red wire
  * Positive strain white wire
  * Negative strain black wire
* Confirm the resistance value from common to positive with no load (is it 1 KOhm?)
* Confirm the resistance value from common to negative with no load (is it 1 KOhm?)
* Measure the resistance value from common to positive with pressure applied (maybe 10 kgm)
* Measure the resistance value from common to negative with pressure applied (maybe 10 kgm)

Please report findings and photos below.

[ your results here ]

# Second phase:

Using the load cell, build the following circuit:

![image](https://github.com/TechProjects-BCN/ADifferentSkateboard/assets/4332426/934530c5-6221-4b79-a3f6-761b78eb2b11)

Write code so the Arduino can measure the values at the analog pins and how they change as pressure is applied to the load cell.

If this does not produce good results then we will need to add an HX711 load cell amplifier to the circuit and read the pressure data in digital format.

![image](https://github.com/TechProjects-BCN/ADifferentSkateboard/assets/4332426/f32e1320-cbbd-4a4b-ab8e-f26812c96b1a)






