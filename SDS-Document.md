# **System Design Document** For Dependency Graph

### ***Team Members:***
* **Corrina Del Greco**
* **Luis Mora**
* **Samantha Shultz**
* **Aaron Van De Brook**

| Version/Author      | Date |
|    :----:   |    :----:   |
| 1.0      | 10.1.20      |
| 2.0      | 10.22.20      |

## ***Table of Contents***
[**1. Introduction**](#1-introduction)
   - [**1.1 Purpose and Scope**](#11-purpose-and-scope)
   - [**1.2 Project Executive Summary**](#12-project-executive-summary)
     - [**1.2.1 System Overview**](#121-system-overview)
     - [**1.2.2 Design Constraints**](#122-design-constraints)
     - [**1.2.3 Future Contingencies**](#123-future-contingencies)
   - [**1.3 Document Organization**](#13-document-organization)
   - [**1.4 Project References**](#14-project-references)
   - [**1.5 Glossary**](#15-glossary)

[**2. System Architecture**](#2-system-architecture) 
   - [**2.1 System Software Architecture**](#21-system-software-architecture) 
   - [**2.2 Internal Communications Architecture**](#22-internal-communications-architecture) 

[**3. Human-Machine Interface**](#3-human-machine-interface)
   - [**3.1 Inputs**](#31-inputs)
   - [**3.2 Outputs**](#32-outputs)

[**4. Detailed Design**](#4-detailed-design)
   - [**4.1 Software Detailed Design**](#41-software-detailed-design)
   - [**4.2 Internal Communications Detailed Design**](#42-internal-communications-detailed-design)

[**5. External Interfaces**](#5-external-interfaces)
   - [**5.1 Interface Architecture**](#51-interface-architecture)
   - [**5.2 Interface Detailed Design**](#52-interface-detailed-design)

[**6. System Integrity Controls**](#6-system-integrity-controls)

## ***Overview***
The System Design Document describes the system requirements, operating environment, system and subsystem architecture, files and database design, input formats, output layouts, human-machine interfaces, detailed design, processing logic, and external interfaces.

## ***1. Introduction***

### 1.1 Purpose and Scope
The purpose of the system is to create visual representations of the dependencies between modules to reduce the amount of work necessary to refractor modules.

### 1.2 Project Executive Summary
Test-driven development (TDD) has been used widely to improve the quality for software development. To use TDD for embedded systems based on the C programming language, we must be able to run the tests on the host computer, which involves the mockup of the functions designed to run on the target. To reduce the amount of work of mocking-up, we need to reduce the number of function calls (the dependencies) between modules (a module is usually contained in a single source file) as much as possible. Seeing the graph of dependencies is the first step to reduce it. Doxygen can be used to generate call graphs and caller graphs of all functions in a project by generating the DOT (a graph description language) source files, which can be processed by Graphviz (the tool that processes DOT files). While these graphs can show us the dependencies between different modules, they are too cluttered. We need to reduce these graphs to only display the dependencies between the modules.

#### 1.2.1 System Overview
The system takes in generated .dot files (from Doxygen) and then reads/parses them to find the different relationships between each of the modules. The system uses these relationships to output a new .dot file with the reformatted graph. The system then takes these generated text files and uses Dot to create an actual dependency graph image (png). The system is required to only take in applicable files. 
#### 1.2.2 Design Constraints
The assumptions made by the project team in developing the system design include that the user has generated the Doxygen .dot file(s) and that the user will run with Windows. As long as these assumptions are followed through, there are no conflicts between systems.
#### 1.2.3 Future Contingencies
Future contingencies include the addition of a graphical user interface (GUI). The GUI will be used to facilitate a user’s interaction with the system. If the GUI cannot be built, the system shall use command line arguments to generate output. 
   
### 1.3 Document Organization
This System Design Document is organized into six sections, including this introduction section. Following this, the document will go over the system architecture, the human-machine interface, the software and internal communications design, external interfaces, and the system integrity controls.

### 1.4 Project References
  * Product Vision Statement
  * System Requirements Specification
  * Language Grammar (https://www.graphviz.org/doc/info/lang.html)

### 1.5 Glossary
  * .dot - . template files created by Microsoft Word to have pre-formatted settings for generation of further DOC or DOCX files
  * Dot - a graph generator, a tool for processing text files with the .dot extension and converting them to PNG images
  * Doxygen - a documentation generator, a tool for writing software reference documentation
  * PNG - portable network graphic

## ***2. System Architecture*** 
The system is able to take in applicable .dot files to understand the relationship between modules. Once that is produced, it can then develop a dependency graph for the user to better understand the relationships within their system.

### 2.1 System Software Architecture
This system is programmed in Java and has various classes. The Manager class acts as an intermediary system that passes along necessary data for lower classes to handle. The Configurator class takes in the file or directory location and ensures that these paths exist. The Configurator then passes these along to the Reader class that then checks to see if these files are valid .dot files and converts their contents into strings which are added to a list. The Parser class then processes this list to figure out the relationships between modules with the help of the Lexer class. This information is then  given to the Writer class to output reformatted .dot files that will be used to create the images of the dependency graph.
### 2.2 Internal Communications Architecture
The system utilizes the Manager class to be a major communication between all of the various classes. When the program is run, each class depends on the class before it to run because it passes the appropriate information that is needed. Just as shown in the Use Case Diagram in the System Requirements Specification Document, at a high level, the program sequence can be viewed sequentially (predictably from one class to the next), but the Manager will serve as an intermediary between classes so that they do not pass data directly between the two. {INSERT MODULE DIAGRAM HERE}

## ***3. Human-Machine Interface***
Since there is no need for user input between the input and output stages of the program the user will interact with the program through the command-line. There will be a well-defined list and format of arguments that can be passed to and processed by the program, which are detailed below.
### 3.1 Inputs
The user will input command line arguments to control the program. There are three main commands the system may process, but it can only process one at a time. A help function can be invoked by the system when the user inputs a -h command. The user can also provide a single input file or a single directory location following the command -s and -d respectively. The program processes these arguments, and if they exist and are valid, stores the location for the next class. The syntax for the command line arguments would be:
  * -h : help functions
  * -s <filename> : option to process single file with the path to file provided as argument
  * -d <directoryname> : option to process directory with path to directory provided

### 3.2 Outputs
The program will output a text file formatted according to the Dot language specification (see Appendix A), which will then be processed by the Dot program and converted into an image file with a graphical representation of the dependencies between graphs that were input. The generated image will conform to the following format (Appendix B).

## ***4. Detailed Design***

### 4.1 Software Detailed Design
At a high level, the program flow can be viewed sequentially--that is, from one module to the next in a predictable sequence. Each module serves to perform some kind of transformation which gets the input, DOT file(s), closer to the desired output, an image of a graph.
  * ***Manager*** - will serve as an intermediary between the modules. They do not pass information to each other; instead they give it to the Manager which will provide it to the next class in the sequence.
  * ***Configurator*** - This is the first module in the sequence. Here, the command-line arguments from the user are used to determine the location of a single DOT file or directory containing DOT files. A string containing either the file path or directory is passed (through the Manager) to the Reader.
  * ***Reader*** - If a single DOT file’s path is received, that file is read. If a directory is received, every file determined to be a DOT file in that directory is read. File contents are converted to a string. A file to a string is a one-to-one relationship. These strings are collected into a list passed (through the Manager) to the Parser.
  * ***Lexer*** - The Lexer takes in a line from a dot file and creates it into a token (tokinization). This gives it a type (i.e. node, edge) and it stores the rest of the string. The Parser uses the token type to know how to handle the string.
  * ***Parser*** - The Parser module receives a list of strings, where each string represents the contents of one DOT file. In this case, to parse means to use the string to create objects which represent the connections, modules, and nodes. Only one string (file) will be parsed at a time. The Parser will loop through the list of strings to parse them one by one and collect the resultant graph object into a list of graph objects. It then removes connections within a graph object and adds connections between functions in separate modules (not functions inside the module).
  * ***Writer*** - The writer takes the final modified graph objects and writes a file which Dot can create a visual image of. This is the output to the user.

| Module      | In | In Data     | Out     | Out Data     |
|    :----:   |    :----:   |    :----:   |    :----:   |    :----:   |
| Configurator      | Command line argument       | Args   | Location of DOT file(s)    | String    |
| Reader      | Location of DOT file(s)       | String   | Content of file(s)    | List< String>    |
| Lexer      | Line from a file       | String   | Token    | Object    |
| Parser      | Content of files(s)       | List< String>   | Graph Objects    | Objects    |
| Writer      | The final collection of graph objects       | Objects   | File for Dot to create image   | File    |
* Note: "Objects" refers to developer created Java objects representing needed attributes of the graph (node, connection, etc).

### 4.2 Internal Communications Detailed Design
Communications between the modules within the system will be done through Java primitive types, built-in classes (such as Strings), and well-defined enumerators that will be defined within the specified module package (e.g. Configurator package, which contains the ConfigReturnType enumerator). Otherwise, communication from within modules will be to the user in standard out through Java’s built-in logging functions.

## ***5. External Interfaces***
The external interface, that is outside of the scope of the system and under development, is the graphical visualization program Dot. Dot is a program that takes in the text files (.dot) that will create the png image of the relationship between modules. 
### 5.1 Interface Architecture
Dot is contained within its own binary file. The interactions in our program with the Dot API will be primarily through loading and running the dot binary on the text (.dot) file that the program (Doxygen) has generated to create an image.
### 5.2 Interface Detailed Design
Input files must have a file extension of “dot” in order for the program to recognize them as input files. Additionally, input files must adhere to the dot language syntax in order to be processed by the program’s parser.
Errors detected by the program will result in exceptions raised in their respective modules and handled by the main statement in the Manager module. If, for whatever reason, the error cannot be reconciled by the Manager, the user will be alerted of the error, be provided with any additional error information, and the program will exit.

## ***6. System Integrity Controls***
  * All files handled by this program will make copies of the contents in those files and will never be modifying them directly. The only case in which the contents of a file are modified is upon the creation of the output file. Therefore integrity of data on the system does not need to be addressed.
  * Test cases have been written to ensure proper function of the Reader system. Beyond that, there is no concern over loss of data integrity with this system.


## ***Appendix A: Dot Language Specification***
The formal specification of the Dot Language can be found here: https://www.graphviz.org/doc/info/lang.html

## ***Appendix B: Manually Generated Graph***
![Manually Generated Graph!](https://github.com/AVanDeBrook/c-dependency-graph/blob/master/wiki/images/ManuallyGeneratedGraph.png)
