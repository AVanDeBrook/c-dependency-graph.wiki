# **System Design Document** For Dependency Graph

## ***Team Members:***
* **Corrina Del Greco**
* **Luis Mora**
* **Samantha Shultz**
* **Aaron Van De Brook**

| Version/Author      | Date |
|    :----:   |    :----:   |
| 1.0      | 10.1.20      |

## ***Table of Contents***
1. Introduction
   - 1.1 Purpose and Scope
   - 1.2 Project Executive Summary
     - 1.2.1 System Overview
     - 1.2.2 Design Constraints
     - 1.2.3 Future Contingencies
   - 1.3 Document Organization
   - 1.4 Project References
   - 1.5 Glossary
2. System Architecture 
   - 2.1 System Hardware Architecture 
   - 2.2 System Software Architecture
   - 2.3 Internal Communications Architecture 
3. Human-Machine Interface
   - 3.1 Inputs
   - 3.2 Outputs
4. Detailed Design
   - 4.1 Hardware Detailed Design
   - 4.2 Software Detailed Design
   - 4.3 Internal Communications Detailed Design
5. External Interfaces
   - 5.1 Interface Architecture
   - 5.2 Interface Detailed Design
6. System Integrity Controls

## ***Overview***
  * The System Design Document describes the system requirements, operating environment, system and subsystem architecture, files and database design, input formats, output layouts, human-machine interfaces, detailed design, processing logic, and external interfaces.

## ***1. Introduction***

### 1.1 Purpose and Scope
  * The purpose of the system is to create visual representations of the dependencies between modules to reduce the amount of work necessary to refractor modules.

### 1.2 Project Executive Summary
  * The project creates a visual representation of a software project through a dependency graph between modules.

#### 1.2.1 System Overview
  * The system takes in generated .dot files (from Doxygen) and then reads/parses them to find the different relationships between each of the modules. The system uses these relationships to output a new .dot file with the reformatted graph. The system then takes these generated text files and uses Dot to create an actual dependency graph image (png). The system is required to only take in applicable files. 
#### 1.2.2 Design Constraints
  * The assumptions made by the project team in developing the system design include that the user has generated the Doxygen .dot file(s) and that the user will run with Windows. As long as these assumptions are followed through, there are no conflicts between systems.
#### 1.2.3 Future Contingencies
  * Future contingencies include the addition of a graphical user interface (GUI). The GUI will be used to facilitate a user’s interaction with the system. If the GUI cannot be built, the system shall use command line arguments to generate output. 
   
### 1.3 Document Organization
  * This System Design Document is organized into six sections, including this introduction section. Following this, the document will go over the system architecture, the human-machine interface, the software/hardware and internal communications design, external interfaces, and the system integrity controls.
### 1.4 Project References
  * Product Backlog - 9.8.20
  * Product Vision Statement - 9.15.20
  * System Requirements Specification - 9.25.20
### 1.5 Glossary
  * Doxygen - a documentation generator, a tool for writing software reference documentation
  * Dot - a graph generator, a tool for processing text files with the .dot extension and converting them to PNG images
  * PNG - portable network graphic
  * .dot - . template files created by Microsoft Word to have pre-formatted settings for generation of further DOC or DOCX files

## ***2. System Architecture*** 
  * The system is able to take in applicable .dot files to understand the relationship between modules. Once that is produced, it can then develop a dependency graph for the user to better understand the relationships within their system.

### 2.1 System Hardware Architecture
  * This system requires no hardware. 
### 2.2 System Software Architecture
  * This system is programmed in Java and has various classes. The Manager class acts as an intermediary system that passes along necessary data for lower classes to handle. The Configurator class takes in the file or directory location and ensures that these paths exist. The Configurator then passes these along to the Reader class that then checks to see if these files are valid .dot files and converts their contents into strings which are added to a list. The Parser class then processes this list to figure out the relationships between modules with the help of the Graph Manipulator class. This information is then  given to the Writer class to output reformatted .dot files that will be used to create the images of the dependency graph.
### 2.3 Internal Communications Architecture
  * The system utilizes the Manager class to be a major communication between all of the various classes. When the program is run, each class depends on the class before it to run because it passes the appropriate information that is needed. Just as shown in the Use Case Diagram in the System Requirements Specification Document, at a high level, the program sequence can be viewed sequentially (predictably from one class to the next), but the Manager will serve as an intermediary between classes so that they do not pass data directly between the two.

## ***3. Human-Machine Interface***

### 3.1 Inputs
### 3.2 Outputs

## ***4. Detailed Design***

### 4.1 Hardware Detailed Design
### 4.2 Software Detailed Design
### 4.3 Internal Communications Detailed Design

## ***5. External Interfaces***

### 5.1 Interface Architecture
### 5.2 Interface Detailed Design

## ***6. System Integrity Controls***



