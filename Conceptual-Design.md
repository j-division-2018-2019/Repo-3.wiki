# Conceptual Design
# Black Box Representation:
|SL.No|INPUT|OUTPUT|
|-|-|-|
|1|Electrical Energy|Sound Energy|
| | |Light Energy
|2|Erasers|Sorted erasers|
|3|Code and data|Notification(Buzzer)|
| | |Count|

## ![Black Box Representation](https://user-images.githubusercontent.com/47112805/52986414-8addd300-341d-11e9-9ce0-ba0e4e3f8c04.png)

##  Main Functions of a System

 **1. Loading:** to accept and store the object before sorting.
 **2. Controlling unit:** the process of sensing and sorting of color and shape controlled by power.

 **3.Dispensing unit:**  which dispense and stores the stored objects(erasers).



## User Interaction and System Behaviour Table:
 |Steps|User Interaction|System Behaviour|
 |-|-|-|
 | |Loading| |
 |1|Switch on the machine|Checks whether the container is empty or not|
 | | |Indicates container empty to user|
 |2|Loading Objects| |
 |3| |Accept objects(erasers)|
 |4| |Store objects(erasers)|
 | |Controlling Unit| |
 |5|Input signal to start sorting| |
 |6| |starts sorting|
 |7| |takes the objects one by one|
 |8| |sense the shape and color of the object|
 |9| |sort the objects on basis of color and shape|
 |10| |counts the no. of objects sorted based on color and shape|
 |11| |indicates the no. of objects sorted|
 | |Despensing Unit| |
 |12| |Collect the sorted objects in diffderent container|
 |13| |Notify when the sorting is completed|
 |14|collect the container| |

## Functional Tree
![](https://user-images.githubusercontent.com/47131311/52987213-3f78f400-3420-11e9-84cf-c17201d58c67.png)
## Glass Box
![](https://user-images.githubusercontent.com/47131311/53483576-c45eb000-3aa7-11e9-8329-ea9d72000dbb.png)

## Morphological Chart:
|SL no|FUNCTIONS|MEAN 1|MEAN 2|MEAN 3|MEAN 4|
|-|-|-|-|-|-|
|1|Sense color and shape of objects|Automatic sensing by programming|Control through touch screen|Commanding through voice recorder|using sensors|
|2|Movement|Conveyor belt|
|3|Notify|Light|Sound|Stop Sorting|LCD display|
|4|Dispenser|Mechanical push|Gate|Slider|Compaerments|
## Design Alternatives
![WhatsApp Image 2019-05-07 at 7 36 43 PM](https://user-images.githubusercontent.com/47112805/57313551-7d2b1600-710d-11e9-8321-ffa672c7b5ce.jpeg)

![WhatsApp Image 2019-05-07 at 7 36 43 PM(1)](https://user-images.githubusercontent.com/47112805/57313768-e6ab2480-710d-11e9-8f69-3c81805b03e2.jpeg)

![WhatsApp Image 2019-05-07 at 7 36 43 PM(2)](https://user-images.githubusercontent.com/47112805/57313860-10644b80-710e-11e9-856b-5fb60f25787c.jpeg)

![WhatsApp Image 2019-05-07 at 7 36 44 PM](https://user-images.githubusercontent.com/47112805/57313945-3f7abd00-710e-11e9-92db-df3fd5eda5cc.jpeg)
