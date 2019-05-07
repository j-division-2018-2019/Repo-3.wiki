# CONCEPT SELECTION AND PRODUCT ARCHITECTURE
##  WEIGHTS ASSIGNED TO PRIORITISED OBJECTIVES :
|Objectives|Weightage|
|-|-|
|Interactive| 6|
|Portability|5 |
|Aesthetic| 3| 
|Rugged|2|
## PUGH CHART :
|Objectives|Weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|-|-|-|-|-|-|
|Interactive|6|0|Datum|+|-|
|Portability|5|-|Datum|-|+|
|Aesthetic|3|+|Datum|++|0|
|Rugged|2|-|Datum|0|+|
|+ score||3|0|12|7|
|- score||-7|0|-5|-6|
|Total||-4|0|7|1|
## Justification of Pugh chart:
|Design Idea No.|Objectives|Scores given|Justification|
|-|-|-|-|
|1|Interactive|0|The looks of machine is unattractive|
| |Portability|-1|The machine is not portable|
| |Aesthetic|1 | This is not interactive|
| |Rugged|-1|This design is less rugged since many sophisticated parts are used|
|2|Interactive|0|Datum|
| |Portability|0|Datum|
| |Aesthetic|0| Datum|
| |Rugged|0|Datum|
|3|Interactive|1|The looks of machine is attractive and non clumsy|
| |Portability|-1|The machine is easily portable|
| |Aesthetic|2| This is more interactive than design 2|
| |Rugged|1|This is more rugged and stable than design 2|
|4|Interactive|-1|The looks of machine is comparatively attractive|
| |Portability|1|The machine is portable but is bit difficult|
| |Aesthetic|0|This is interactive but bit difficult|
| |Rugged|1|This is less rugged since many conveyors are used|
## Identified Sub Systems list:
|Sl.No|Sub system name|
|-|-|
|1.|Loading unit|
|2.|Controlling unit|
|3.|Dispensing unit|

|Sl.No|Sub system name|Name|
|-|-|-|
|1.|Loading unit|Latashree & Kushal|
|2.|Controlling unit|Kartik|
|3.|Dispensing unit|Manali|
## System Interaction Details Table
  **Material interaction:** solids,liquids and gases that flow from one subsystem to next.

  **Energy interaction:** energies that must be transmitted or shielded between sub systems.

  **Data interaction:** Signals(tactile,acoustic,electrical,visual,etc.)that must be processed from one system to next.

  **Spatial interaction:** Geometrical dimensions,degree or freedom,tolerances and constraints that must be maintained 
  between the subsystems.

|Subsystem 1| | | |
|-|-|-|-|
| |Subsystem 2|Subsystem 3|
|Energy Interaction|1|1|
|Data Interaction|0|0|
|Material Interaction|1|1|
|Spatial Interaction|1|0|

**Justification:** The current is passed from subsystem 1 to 2 and both for moving the conveyar belt and servo-motor.The data will be fed to the sensor by arduino of sensing the color,size and  movement of servo motor. The object to be sorted will be passed from subsystem 1 to 2. The object move from subsystem 1 to 3 which are spatially connected via 2.

|Subsystem 2| | | |
|-|-|-|-|
| |Subsystem 1|Subsystem 3|
|Energy Interaction|1|1|
|Data Interaction|0|1|
|Material Interaction|1|1|
|Spatial Interaction|1|1|

**Justification:** The energy is consumed in moving the conveyer belt which came from source.the sensed color and size is passed from subsystem 2 to 1.the product is passed from subsystem 2 to 3.

|Subsystem 3| | | |
|-|-|-|-|
| |Subsystem 1|Subsystem 2|
|Energy Interaction|1|1|
|Data Interaction|0|1|
|Material Interaction|1|1|
|Spatial Interaction|0|1|

**Justification:** There is a interaction energy between subsystem 1 and 3 .The product is transferred from system 2 to 3 so there is interaction of material between these subsystems.The object is moved from subsystem 1 to 3 which are spatially connected via 2. 