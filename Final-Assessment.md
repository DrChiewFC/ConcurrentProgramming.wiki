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

Changes in responsibilities for 2nd Interim Assessment and Final Assessment:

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

A'qilah, Amirah 

* Created GUI for print coordinates
* Integrated GUI with modified codes


Fatin Nabila, Fatin Qistina, Abdul Bari

* Implement restriction of the systems (Number of attempts and duration).
* Integrated GUI with modified codes

Notes : We discuss and code together simultaneously and one person commit the changes.

## Selection of Development Tool

Programming Language : Java

GUI : Java Swing

Collaboration tool : Github

## Progress of Project

Week 10 - Created GUI for input from user section.

Week 11 - Revised and modified the code from 1st Interim Assessment by implementing related locking technique.

Week 12 - Modified the code from 1st Interim Assessment to meet the assignment requirements and tried to integrate with 
          UI.

Week 13 - Modified the code to fulfill the system restrictions .

Week 14 - Integrated with UI and converted into JAR file for submission.

## Program Design


### Pseudocode for Game class 

_Read input from GUI class_

_Declare new Points class_

_Call points.generateRandomPoints method_

_Declare new fixed thread pool_

_Declare new Stopwatch class_

_Declare int stopFlag_

_Start stopwatch_

_While timetaken <= m && stopFlag!=1_

	Declare Thread class

	Execute thread

_for int j=0; j<t; j++_
        
        if attemptcounter.get(j)==20
           stopFlag=1


_Endwhile_	

_Print total time taken_

_Execute shutdown thread_

_Print attempt counts for thread_


### Pseudocode for Points Class

_Create float arraylist for xPoint, yPoint, isTaken and attemptCounter_

_Create boolean haveThread_

_Create constructor(int n, int t)_

     Assign xPoint to new arraylist 
     Assign yPoint to new arraylist 
     Assign isTaken to new arraylist
     For int i=0; i<n; i++
         Add false to isTaken
     Assign attemptCounter to new arraylist
     For int i=0; i<n; i++
         Add 0 to attemptCounter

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

        Create threadName
        If attemptCounter<20
	Generate random index for point1 and point2
	        If attemptCounter<20
                   If point 1 ==0
                      Set attempCounter to index+1
                   Else
                     Set xPoint and yPoint to selectedPoint1
                   Initialize exit1 to 1
                   
                   If point 2 ==0
                      Set attempCounter to index+1
                   Else
                     Set xPoint and yPoint to selectedPoint2
                   Initialize exit2 to 1	
		
	Else
            Initialize exit1 and exit2 to 1

_Declare run method_

	While exit1 and 2 == 0 and attemptCounter <20
		Call setPoints method
		Print thread name, selectedPoint1 for coordinate 1, selectedPoint2 for coordinate 2
		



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
* Integration of modified code with GUI.

Solutions : 
* Finding resources on GUI development using Java
* Learn from more resources i.e.Youtube Videos, JavaFX Tutorial from reliable websites.

## Demonstration Video
