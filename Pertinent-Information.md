# Gathering Pertinent Information
## Introduction
Machines  can  perform  highly  repetitive  tasks  better  than  humans.  Worker  fatigue  on  assembly  lines  can  result  in reduced performance, and  cause  challenges  in  maintaining product quality. An  employee who  has been performing an inspection task over and over again may eventually fail to recognize the color of product. Automating many of the tasks in the industries  may help  to  improve  the  efficiency of manufacturing  system. The purpose  of  this  model  is  to design and implement  a  system  which  automatically  separates  products  based  on  their  color and size.[1]
## Different prototypes of sorting machine
### Arduino Color Sorter(TCS3200) 
![color sorter](https://howtomechatronics.com/wp-content/uploads/2016/07/Arduino-Color-Sorter-Project.jpg)

All we need for this Arduino project is one color sensor (TCS3200) and two hobbyist servo motors, which makes this project quite simple but yet very fun to build it. Initially, the colored skittles which are held in the charger drop into the platform attached on the top servo motor. Then the servo motor rotates and brings the skittle to the color sensor which detects its color. After that the bottom servo motor rotates to the particular position and then the top servo motor rotates again till the skittle drop into the guide rail.[2]

### PLC Based Product Sorting Machine System
![PLC based color sorter](https://nevonprojects.com/wp-content/uploads/2018/06/PLC-based-product-sorting-machine.jpg)

Manual sorting is a time and effort intensive process. Automatic sorting systems allow for fast and efficient sorting of products. To demonstrate thesorting system we develop a PLC based sorting system project that uses pistons with color sensingsystem powered by PLC control to achieve this functionality.
Mechanism: Sorting systems are used to bridge between production and packaging machinery. Sorting systems are used to sort items based on various criteria so that they can be packaged accordingly. Manual sorting is a time and effort intensive process. Automatic sorting systems allow for fast and efficient sorting of products. To demonstrate the sorting system we develop a PLC based sorting system project that uses pistons with color sensing system powered by PLC control to achieve this functionality. The system consists of a conveyor belt to carry products from one end to collection baskets. It consists a color sensor to sense the type of products using color sense, the system now utilizes 3 pistons with piping and control valves to control their operations. The system is powered by a PLC to control the sorting system. 3 collection baskets are used to collect samples sorted by the pistons mounted parallel to each one. The PLC coordinates with sensors and piston valves in order to achieve the desired functionality and demonstrate the fully automated product sorting system[3].

### Components
•	Conveyor Belt
•	DC Motor
•	Pneumatic Actuator
•	Pneumatic Pipes
•	Pneumatic Fittings
•	Pneumatic Valves
•	AB PLC
•	Color Sensor
•	Brackets & Mounts
•	Supporting Frame
•	Joints & Fixtures
•	Couplings
•	Screws & Bolts

### IOT Color Based Product Sorting Machine Project
![](https://nevonprojects.com/wp-content/uploads/2018/08/IOT-Color-Based-Product-Sorting-System-using-Raspberry-Pi-sm.jpg)
Color Based Object Sorting has a wide usage in fruit sorting as well as candy sorting industries. This system puts forward a mechanism to detect color and sort items through image processing. Once identified a mechanism is used to sort the candies into particular bins baskets. We here demonstrate this mechanism using a camera with electronic circuitry along with sorting mechanism using 3 bins. The system uses raspberry pi connected to a controller circuit to achieve this task. The controller circuit consists of a camera attached to it that detects color of a small object in front of it. A motor is used to feed an object to the camera chamber. As soon is the color is detected a signal is sent to the sorter mechanism which uses a motor to position the sorting tube towards respective section. A feeder is then used to push the object towards the tubs so that it gets sorted and next object is pulled in by the feeder. The action details are sent to the IOT server using iotgecko platform to keep track of the number of objects sorted in each section. Thus we achieve a completely automated IOT based sorting system[4].

# Arduino Based Coin Sorting And Counting Machine
![](https://www.electromaker.io/uploads/images/projects/734/story/medium/Lewis_story_image_1546522016915912.png)

This Arduino powered machine separates coins of different dominations and then tallies up their total value. This is shown on an 8 digit 7 segment display. Reflected infrared sensors (TCRT5000s) are used to detect the coins.
This machine is designed to sort coins based on their physical size and then count them up to calculate their total value as it's sorting them [5].

### References
1.International Journal of Research and Innovations in Science and Technology
Volume 2 : Issue 2 : 2015 published by Kunhimohammed C. K, Muhammed Saifudeen K. K, Sahna S, Gokul M. S and Shaeez Usman Abdulla
Link: https://www.researchgate.net/publication/294878316_Automatic_Color_Sorting_Machine_Using_TCS230_Color_Sensor_And_PIC_Microcontroller

2.link:  https://howtomechatronics.com/projects/arduino-color-sorter-project/

3.link: https://nevonprojects.com/plc-based-product-sorting-machine/

4. link: https://nevonprojects.com/iot-color-based-product-sorting-machine-project/

5.link: https://www.electromaker.io/project/view/arduino-based-coin-sorting-and-counting-machine

