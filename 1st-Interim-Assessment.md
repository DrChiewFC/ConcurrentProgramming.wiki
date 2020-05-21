## Group members' details :
* A'qilah binti Mohamed Basri - 17082272/1
* Amirah Fathiah binti Abdullah - 17131671/2
* Fatin Qistina binti Nahar - 17126915/1 
* Fatin Nabila binti Mohd Fadli- 17100907/1 
* Abdul Bari bin Mohd Niza - 17133878/1 

## Responsibility
We have broke down the project into two main sections - Coding for the Game and User Interface Creation.

For the first section, members involved will code most of the part of the system following the requirements of the assignment. The code will apply the concepts learnt in Concurrent Programming class (concurrency, lock, wait, etc.).

For the second section, members involved will create the GUI to illustrate the functionality and output of the system. The members involved will also help the members in the first section in areas applicable.

We have distributed the work among 5 group members. The details of delegation of task are as follow:
* A'qilah - To create the GUI for the system.
* Amirah Fathiah - To create the GUI for the system.
* Abdul Bari - To code for the game.
* Fatin Nabila - To code for the game.
* Fatin Qistina -  To code for the game.

## Project Planning
Week 7 - Receive project, distribute task among group members, create github organization and repository.

Week 8 - Create basic function of the game.

Week 9 - Implement related concurrency technique.

Week 10 - Implement related concurrency technique.

Week 11 - Integrate GUI with system coding.

Week 12 - Prepare documentation.

Week 13 - Finalize system.

Week 14 - Submission of project.

## Contribution
**13/5/2020** - Created Driver class and Points class (Fatin Nabila)

**16/5/2020** - Created Thread class for edge generation (Fatin Qistina)

**17/5/2020** - Created GUI for input prompt (Amirah & Aqilah)

**18/5/2020** - Implement locking technique in Thread class (Abdul Bari)

**20/5/2020** - Modify the algorithm to generate random points (Fatin Nabila & Fatin Qistina)

## Selection of Development Tool
Programming Language : Java

GUI : JavaFX

Collaboration tool : Github

## Progress of Project
Week 7 - Received project, distributed task among group members, created github organization and repository.

Week 8 - Created basic function of the game.

Week 9 - Implemented related concurrency technique.

## Program Design

**Pseudocode Game**

_Input number of points_

_Input thread number_

_While thread number > number of points_

	Output warning

	Input thread number

_Endwhile_

_Input duration for the program_

_Declare new points class_

_Call points.generateRandomPoints method_

_Declare executors_

_While i<t_

	Declare CreateThread class

	Execute thread

_Endwhile_


**Pseudocode Points Class**

_Create float arraylist for xPoint and yPoint_

_Create new lock object_

_Create constructor(s)_

_Declare generateRandomPoints method with passed n variable_

	Create an instance of random class

	Initialize i to zero

	While i<n

		Randomly add float points to xPoints and yPoints

		Initialize j to zero

		While j<i

			While xPoint and yPoint is not unique

				Set new float points

		Print xPoint and yPoint

_Declare getxpoint and getypoint method with passed index variable_

	Create synchronized

		Return xPoint and yPoint at index index


**Pseudocode CreateThread class**

_Implements Runnable in CreateThread class_

_Declare integer n, point1, point2_

_Declare float array selectedPoint1[2], selectedPoint2[2]_

_Declare float arraylist xPoint, yPoint_

_Initialize points class_

_Create an instance of random class_

_Declare class constructor_

	Assign pass parameter to local variable

_Declare setNode method_

	Assign pass parameter to local variable

_Declare setPoint method_

	Call points.generateRandomPoints class

_Declare setPoints method_

	Assign random integer to variable point1 and point2

	Assign selectedpoint array to points x and y

_Declare run method_

	Put thread to sleep for 300 m.s

	Call setPoints method

	Print coordinate of thread

	Put thread to sleep for 300 m.s


**Flowchart**

[Link to flowchart](https://drive.google.com/file/d/1qwt-M6ugYYnEN4zeH-XSPzD1_cCi6Qr4/view?usp=sharing)

## Issues and Solution

Issue : 
* Not familiar with GUI development.
* Cannot access Points value from other classes.

Solutions : 
* Learn from tutorial videos in Youtube.
* Declare Points value in thread class.

## Demonstration Video
[Link to demonstration video](https://drive.google.com/open?id=1vyLpwghDUfMcjnsZoMQcrk15N33BT-X2)
