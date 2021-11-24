Welcome to the G12 COMP-3607-Project wiki!

# Introduction
##  Team Members:
Jediah Castle: 816020426  

Jared Sandy: 186018721

Ishika Gopie: 816018253 

Alphonso Balbosa-Armour: 816018750

## Project Scope:
## Reason:
For assignments, students must use a specific file naming convention. The convention however is usually not specified nor is it always followed. Now an issue emerges when the files are downloaded by lecturers the myElearning platform renames the assignment files and when ready for re-uploaded the myElearning platform rejects the file because the filename doesn’t follow the given convention. The goal of this project  is to create a solution that accepts a csv (comma separated value) file and a collection of marked up assignment files and changes the names of the files to ones that follow the given convention.

## Objectives:
 1. Accept a csv file and a collection of marked up assignments.
 2. The CSV file and collection of marked up assignments would be placed in a file called “filesToRename” .
 3. The names of each file would be read, the relevant information from each name would be extracted and the files would be renamed according to the myElearning requirements. 
 4. The renamed files would be placed in a folder called “renamedFiles” which is inside the “filesToRename” folder
 5. The original files and the renamed files would be correctly matched to the students. 
 6. The CSV file would be used to compare and generate a list of missing submissions. 

## Assumptions:
1. The solution will use Visual Studio Code as both its development and testing environment.
2. All group members are expected to complete their respective tasks within the schedule planned efficiently and the project is expected to be complete within the expected timeline.
3. No additional hardware will be required either to create or use the solution.

## Constraints: 
1. Time constraints.
2. Development language: Java.
3. Use of SOLID design principles.
4. Use of two design patterns.
5. Processes and renames PDF documents.
6. Adheres to file naming conventions.


Acceptance Criteria:

The project will be considered a success when the program both duplicates a current file located in one folder and correctly reads and manipulates said file’s current naming convention. The file should then be duplicated with a completely new naming convention based on the requirements proposed. The duplicate file should be placed within its required folder as specified by the requirements.



## Purpose:
To create a program which accepts CSV (comma separated values) and a collection of marked up assignment files. The collection of assignment files would then be renamed to conform to the convention that would be accepted by myElearning for upload.

# Analysis
##  Major Requirements 

The renaming files to following naming convention.
Use of SOLID design principles.
At least two design patterns used.

##  Use Cases
ID: 001

Name: The finding, Renaming, and relocation of files. 

Description: Files are located, identified, and renamed. 

Actors: Lecturer, Student

Preconditions: PDF and CSVs files or a ZIP folder to be placed in the 'filesToRename' directory. 

Primary Scenario:
1. If a ZIP folder is found, the ZIP folder is located and unzipped. The PDF and CSV files are then retrieved.

2. Student information is identified and extracted from the CSV file. 

3. The file is then renamed following the naming convention using the extracted student information. 


Alternative Scenario:
1a. The pdf files cannot be found.

1b. The CSV files cannot be found.

3a. Some files are renamed incorrectly.

3b. Not renaming files of students present in the CSV file.

Priority: High

***

ID: 002

Name: Confirming missing student submissions.

Description: A list of missing students are compiled based on missing PDF file submissions.

Actors: Lecturer

Preconditions: Student information extracted from the CSV. 

Primary Scenario:
1. The status of whether a student's submission file is missing is determined.

2. If a student's submission is missing, the student is added to a list. 

3. The complete list is then written to a text file within the 'filesToRename' directory. 

Alternative Scenario:

1a. Wrong status of a student file is given.

3a. File not being output to the directory.

Priority: Medium

***
ID: 003

Name: The storing of student information.

Description: Student information is stored in a list.

Actors: Lecturer

Preconditions: Student information must be located in a CSV file. 

Primary Scenario:

1. The CSV file is located.

2. The participant ID, name, and student ID is extracted and placed in the Student class 

Alternative Scenario:

1a.  CSV can’t be located 

Priority: High


## Target Students
 The target students would-be student who submits assignments through myElearning. 