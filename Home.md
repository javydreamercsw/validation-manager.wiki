![Logo](https://github.com/javydreamercsw/validation-manager/blob/master/VM-Core/src/main/resources/com/validation/manager/resources/icons/vm_logo.png?raw=true)
# Welcome to the Validation Manager wiki!
Have you been drowning in documentation for a project?

* Requirements
* Test Cases
* Reports
* Issues
* Multiple Executions
* Test Coverage

Me too, way too often. That's why I started working on Validation Manager!

There are other options out there, but they either cost an arm and a leg or doesn't cover everything I need under one system.

# Features
## Web Based
The application is web based for ease of access. Desktop, phone, etc. it's accessible.
## Import Data
Import requirements and test cases from Excel to make the transition even easier from the paper based one.
## Context sensitive menus
Based on selected item and your [permissions](#groups-roles-and-permissions) you are presented with available actions and data views relevant to those permissions. Control what users see and can do within the system.
## Project Management
### Create 
Create a Project.

![Create Project](images/screens/Create-Edit-Project.png)
### Edit
Edit a project and it's attributes.

![Edit Project](images/screens/Create-Edit-Project.png)
### Add Items
Add from the following options:

![Project Menu](images/screens/Project-Menu.png)
## Requirement Management
Create various levels of requirement documentation: 

* **User Need:** Higher level of requirements.
* **Requirements:** Detailed version of the User Needs. Usually the lowest level of requirement for non-software projects.
* **System Design:** Systems design is the phase where system engineers analyze and understand the business of the proposed system by studying the user requirements document.
* **Architecture Design:** List of modules, brief functionality of each module, their interface relationships, dependencies, database tables, architecture diagrams, technology details etc.
* **Module Design:** The designed system is broken up into smaller units or modules and each of them is explained so that the programmer can start coding directly.

### Create 
Create a Requirement.

![Create Requirement](images/screens/Create-Edit-Requirement.png)
### Edit
Edit a requirement and it's attributes.

![Edit Requirement](images/screens/Create-Edit-Requirement.png)
### Add Items
Add from the following options:

1. Requirement Node

![SpecNode Menu](images/screens/SpecNode-Menu.png)
## Audit Trail
Items have versions and history including who modified them, when it was modified and for what reasons for a complete audit trail
## Test Execution
Once you have requirements in the system, the next phase is testing them. For that create test cases and test plans to carry out the verification and/or validation activities.
![Available Tests](images/screens/AvailableTests.png)
### Create

![Test Project Menu](images/screens/TestProject-Menu.png)

Create a Test Plan with Test Cases to test requirements. Link requirements to specific steps on the Test Cases to start building traceability.
### Plan
Select all or some Test Cases to meet your scope of testing.

![Create Execution](images/screens/Create-Execution.png)
### Assign for Execution

![Execution Menu](images/screens/Execution-Menu.png)

Assign Test Cases to different uses for execution.

![Assign Execution](images/screens/Assign-Execution.png)
### Execute
Execute test cases, recording results, adding attachments as supporting data. Everything is electronically signed and execution time recorded for analysis later.

![Test Result](images/screens/Test-Result.png)
### Review
Optionally have a person review the execution.
## Traceability
Trace requirements from the User Needs down to the test cases and specific steps. This allows to provide report details like requirement coverage and requirement change impact scope among others. Right there at your finger tips.
## Groups, Roles and Permissions
Give permissions to groups or individuals. From creating content, to executing test cases, to only viewing. You decide who sees what, globally or in a per project basis!