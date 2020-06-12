## Group members' details :
* A'qilah binti Mohamed Basri - 17082272/1
* Amirah Fathiah binti Abdullah - 17131671/2
* Fatin Qistina binti Nahar - 17126915/1 
* Fatin Nabila binti Mohd Fadli- 17100907/1 
* Abdul Bari bin Mohd Niza - 17133878/1 

## Responsibility
Original responsibilities:

We have distributed the work among 5 group members. The details of delegation of task are as follow:
* A'qilah - To create the GUI for the system.
* Amirah Fathiah - To create the GUI for the system.
* Abdul Bari - To code for the game.
* Fatin Nabila - To code for the game.
* Fatin Qistina -  To code for the game.

Changes in responsibilities for 2nd Interim Assessment:

* A'qilah - To code for the game.
* Amirah Fathiah - To code for the game.
* Abdul Bari - To code for the game.
* Fatin Nabila - To code for the game.
* Fatin Qistina -  To code for the game.

## Project Planning

Changes in Planning : 

Week 7 - Receive project, distribute task among group members, create github organization and repository.

Week 8 - Create basic function of the game.

Week 9 - Implement related concurrency technique.

Week 10 - Implement related concurrency technique.

Week 11 - Implement related locking technique.

Week 12 - Implement restrictions for the system.

Week 13 - Finalize system, integrate system with UI, prepare for documentation.

Week 14 - Submission of project.

## Contribution

A'qilah - Modify the resource to be shared between threads.

Abdul Bari - Modify the setPoints method to assign points for thread.

Amirah - Created the GUI for input.

Fatin Nabila, Fatin Qistina -

- Modify synchronization implementation when accessing points

- Implement restriction of the systems (Number of attempts and duration).

Notes : We discuss and code together simultaneously and one person commit the changes.

## Selection of Development Tool

Programming Language : Java

GUI : JavaFX

Collaboration tool : Github

## Progress of Project

Week 10 - Created GUI for input from user section.

Week 11 - Revised and modified the code from 1st Interim Assessment by implementing related locking technique.

Week 12 - Modified the code from 1st Interim Assessment to meet the assignment requirements and tried to integrate with 
          UI.

## Program Design


### Pseudocode for Game class (driver class)

_Input number of points_

_Input thread number_

_While thread number > number of points_

	Output warning

	Input thread number

_Endwhile_

_Input duration for the program_

_Declare new Points class_

_Call points.generateRandomPoints method_

_Declare new fixed thread pool_

_Declare new Stopwatch class_

_Start stopwatch_

_While timetaken <= m && i<t_

	Declare Thread class

	Execute thread

_Endwhile_	

_Print total time taken_

_Execute shutdown thread_



### Pseudocode for Points Class

_Create float arraylist for xPoint, yPoint and isTaken_

_Create int edge_

_Create new lock object_

_Create constructor(s)_

_Declare generateRandomPoints method with passed n variable_

_Create an instance of random class_

	For int i=0, i<n, i++
		Generate random xPoint
		Generate random yPoint
		For int i=0, i<n, i++
			While xPoint of the index not unique
				Generate new random xPoint
			While yPoint of the index not unique
				Generate new random yPoint
			Endwhile 

_Print list of points_

_Declare synchronized getxpoint method with passed index variable_

	If index not taken
		Set index to taken
	Return xPoint at index

_Declare synchronized getxpoint method with passed index variable_
       
        Return yPoint at index 



### Pseudocode CreateThread class

_Implements Runnable in CreateThread class_

_Initialize points class_

_Declare integer n, point1, point2_

_Declare float array selectedPoint1[2], selectedPoint2[2]_

_Declare float arraylist xPoint, yPoint_

_Create an instance of random class_

_Declare class constructor_

	Assign pass parameter to local variable

_Declare setPoint method_

	Call points.generateRandomPoints class

_Declare setPoints method_

	Assign random integer to variable point1 and point2

	Check if point1 is taken
	If taken, generate new index for coordinate 1

    	check if point2 is taken
	if taken, generate new index for coordinate 2

	Assign selectedpoint array to points x and y

_Declare run method_

	Call setPoints method

	Print thread name and coordinate of thread
              Print is taken status of points

	Put thread to sleep for 300 m.s

### Pseudocode for Thread class

_Declare int attempt1, attempt2, exit1, exit2, n, point1, point2 and initialize to 0_

_Declare selectedpoint1, selectedpoint2, xPoint and yPoint arraylist_

_Initialize Points class_

_Create an instance of random class_

_Declare class constructor_

	Assign passed parameter to local variable

_Declare setPoints method_

	Generate random index for point1 and point2
	While point1 is taken && attempt1<20
		Generate new random index for point1
		Increase attempt1
	Endwhile 
	If attempt1 == 20
		Set null to selectedPoint1  
	Else 
		Increase attempt1
		Set xPoint and yPoint to selectedPoint1
	Initialize exit1 to 1

	While point2 is taken && attempt2<20
		Generate new random index for point2
		Increase attempt2
	Endwhile 
	If attempt2 == 20
		Set null to selectedPoint2  
	Else 
		Increase attempt2
		Set xPoint and yPoint to selectedPoint2
	Initialize exit2 to 1

_Declare run method_

	While exit1 and 2 == 0
		Call setPoints method
		Print thread name, selectedPoint1 for coordinate 1, selectedPoint2 for coordinate 2,
		number of attempt 1 and 2



### Pseudocode for Stopwatch class

_Declare static long startTime and finishTime_

_Declare start method_

	Initialize startTime to nanoTime

_Declare finish method_

	Initialize finishTime to nanoTime

_Declare timeTaken method_

	Call finish method
              Convert finishTime – startTime to second and return


### Flowchart

[Link to Flowchart](https://drive.google.com/file/d/1ORSAc6MQBOUjXZuFqGly6aib5Wfxi6P4/view?usp=sharing)

## Issues and Solution

Issue : 
* Cannot find suitable mechanism to represent program visually.
* Integration of modified code with GUI.

Solutions : 
* Finding resources on GUI development using Java
* Learn from more resources i.e.Youtube Videos, JavaFX Tutorial from reliable websites.

## Demonstration Video

[Link to demonstration video 1](https://drive.google.com/file/d/15IuSPT444TBpgt8lOPA90TszYkYBAmyk/view?usp=sharing)

[Link to demonstration video 2](https://drive.google.com/file/d/1p8y08W_Zlmby9d9QNTXIByMSPmx-eQ1B/view?usp=sharing)