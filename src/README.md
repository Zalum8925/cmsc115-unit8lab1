# Lab Reflection: Unit 8 Lab 1 - Git Version Control + Debugging (BuggyProgram)

## Student Name
Enter your name here.
William Magden
## GitHub Repository URL
Paste your GitHub repository URL here.
https://github.com/Zalum8925/cmsc115-unit8lab1
---

# Commit 1: Initial Commit

## What did you include in this commit?
-
The project files without any edits
## What was the purpose of this commit?
-
To start the project with all necessary files and show the progress that is made through editing them.
---

# Commit 2: Task 1 (getGrade)

## Which tests in Task1Test were failing before your fix?
-
Both test grades and test edges were failing.
## What was the issue in the code?
-
There were two lines that had incorrect words like "Meets" and "Exceeds", and in the Buggy Program the errors were missing equal signs.
## What change did you make to fix it?
-
I changed the incorrect Meets/Exceeds nd added the equal signs in the buggy program.
## How did the tests help guide your fix?
-
They told me that there were errors and marked the section where the errors most likely were
---

# Commit 3: Task 2 (sumEvenNumbers)

## Which tests in Task2Test were failing before your fix?
-
All three tests were failing
## What was the issue in the code?
-
The issues were that in Buggy Program the sum started with 1 and the for loop was set to go until i was less then or equal to the length of the list
## What change did you make to fix it?
-
I changed the sum to strat at 0 and for the for loop to go while i is less than the length of the list  
## How did the tests help guide your fix?
-
They told me which tests were still failing.
---

# Commit 4: Task 3 (sumRange)

## Which tests in Task3Test were failing before your fix?
-
The reverse order failed
## What was the issue in the code?
-
the code is only set to run with the first number being smaller than the second.
## What change did you make to fix it?
-
I added to the sumRange an if statement that made it so if the first number is bigger than the second, then i is equal to the second number, and it loops while it is greater than or equal to the first number.
## How did the tests help guide your fix?
-
they told me which sections failed, and what the actual/expected outcomes were.
---

# Overall Reflection

## Which task was the easiest to fix? Why?
-
Task 2 was easiest for me, I only had to change sum to start at 0 and remove a less than sign.
## Which task was the most difficult? Why?
-
Task 1 was the hardest because it required changing more of the code overall.
## How did Git help you track your progress through the debugging process?
-
It allowed me to save the changes I made easily in a way that I can then access from somewhere else.
## Why is it important to make small, frequent commits when debugging code?
-
So that you can save the program in stages in case you break something later and need to go back to a version where everything was working again, or if your computer crashes and you hadn't saved in a while.
## What did you learn about using JUnit tests to guide debugging?
-
They are very useful to have when you know what the outcome should be so it can point out that theres an error.
---

# Commit 5: Final Reflection

## What did you complete or update before making this final commit?
-
Nothing, I just made sure that everything was completed.
## `Why is it useful to document your work after completing a programming task?`
-
It explains the changes made to a program, can help wit future maintenance/debugging, and helps others understand the reasoning behind the code and development decisions.