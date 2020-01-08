# Precharge/Discharge Project Description
### Responsible Engineers
Andrei Divinagracia, Ryan Heo & Isabelle Trujillo
### High Level Project Objective
To design the inverter precharge and discharge circuit, interfacing with shutdown circuit as needed.
### Purpose of the Project
The inverter on the DC side has a bank of capacitors that when initially has voltage applied to acts like a short circuit, therefore a massive inrush of current is possible if this is left un-checked. The precharge limits this inrush, and the discharge circuit takes the energy out of the capacitors once it has been decided to shut the vehicle down, making the vehicle safe.
### Deliverables
* Create a summary of all the rules pertaining to precharge/discharge, from both the 2017-18 and 2019 versions
* Present your findings and a description of the system functionality (guaranteed discharge enabled whenever AIRs are open, and guaranteed no way for discharge to be enabled when AIRs are closed)
* Calculations showing 90% of voltage reached within a certain amount of time (reference rules for exact requirements)
* High level system block diagram with how the precharge/discharge connects to the rest of the vehicle
* BOM for precharge/discharge
* Schematic for precharge/discharge
* PCB if required (2 layers, within 100mmx100mm)
