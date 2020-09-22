# Welcome to the C Dependency Graph wiki!

Test-driven development (TDD) has been used widely to improve the quality for software development. To use TDD for embedded systems based on the C programming language, we must be able to run the tests on the host computer, which involves the mockup of the functions designed to run on the target. To reduce the amount of work of mocking-up, we need to reduce the number of function calls  (the dependencies) between modules (a module is usually contained in a single source file) as much as possible. Seeing the graph of dependencies is the first step to reduce it. Doxygen can be used to generate call graphs and caller graphs of all functions in a project by generating the DOT (a graph description language) source files, which can be processed by Graphviz (the tool that processes DOT files). While these graphs can show us the dependencies between different modules, they are too cluttered. We need to reduce these graphs to only display the dependencies between the modules.

# Product Vision
 * Create visual representations of the dependencies between modules to reduce the amount of work necessary to refractor modules.

# Team Roles
* **Customer:** [Dr. Jianhua Liu](https://github.com/eraus)
* **Product Owner:** [Tayler King](https://github.com/PikaChuBolt)
* **Scrum Master:** [Corrina Del Greco](https://github.com/corrinadelgreco)
* **Team Members:**
  * [Aaron Van De Brook](https://github.com/AVanDeBrook)
  * [Samantha Shultz](https://github.com/samanthacombs)
  * [Luis Mora](https://github.com/spoofaloof)
  * [Corrina Del Greco](https://github.com/corrinadelgreco)

# System Requirements Specification
### Dependency Graph
### CS490, Fall 2020

**_Team Name:_ The Configurators** 

***Team Members:***
* **Corrina Del Greco**
* **Luis Mora**
* **Samantha Shultz**
* **Aaron Van De Brook**

***Contents of this Document***
* **Introduction** 
  * System to be Produced
  * Applicable Standards
* **Definition, Acronyms, and Abbreviations**
* **Product Overview**
  * Assumptions
  * Stakeholders
  * Event Table
  * Use Case Diagram
  * Use Case Descriptions
* **Specific Requirements**
  * Functional Requirements
  * Interface Requirements
  * Physical Environment Requirements
  * Users and Human Factors Requirements
  * Documentation Requirements
  * Data Requirements
  * Resource Requirements
  * Security Requirements
  * Quality Assurance Requirements
* **Supporting Material**

***Section 1: Introduction***
* **System to be Produced**
  * A system that has the capability to create visual representations of the dependencies between modules to reduce the amount of work necessary to mock functions. The system shall generate dependency graphs based on Graphviz dot file(s).
* **Applicable Standards**
  * Open JDK must be 14 or later
  * Must run with Windows
* **Definitions, Acronyms, and Abbreviations**
  * !!!!!Include any that are needed to read this document or "none" if document is self-explanatory and no acronyms or abbreviations will be used

***Section 2: Product Overview***
* **Assumptions**
  * The user has generated the Doxygen dot file(s)
  * The user will run with Windows
* **Stakeholders**
  * Jianhua Liu (Customer) - Wants to clean up personal research code, and plans to use this program to help with that
  * Ilhan Akbas (Senior Management) - Comes from a professor standpoint, wants success of group
  * Shafagh Jafer (Senior Management) - Comes from a professor standpoint, wants success of group
* **Event Table**

| Event Name      | External Stimuli | External Responses     | Internal Data and State     |
|    :----:   |    :----:   |    :----:   |    :----:   |
| Gives a Single File      | Command line argument       | Produce dependency graph   | Single file passes to the reader class   |
| Gives a Folder of Files   | Command line argument        | Produce dependency graph      | Name of directory passes to the reader class      |
| Gives Wrong File(s)   | Command line argument        | Inform user of wrong file input      | Reader class will return back to Manager class      |
* **Use Case Diagram**
  * !!!!!Look @ Word doc to finish table and create img to put in here
* **Use Case Descriptions**
  * !!!!!Must finish above first

***Section 3: Specific Requirements (!!!!!Fill in charts from word doc to put under each)***
* **3.1 Functional Requirements**

| No.      | FR1 |
| ----- | ----------------- |
| Statement      | The program shall return a statement informing the user of wrongly inputted file(s)       |
| Source   | The Development Team        |
| Dependency   | None        |
| Conflicts   | None        |
| Supporting Material   | Use Case Diagram        |
| Evaluation Method   | By putting in a non-dot file        |
| Revision History   | TBD        |
* **3.2 Interface Requirements**

| No.      | IR1 |
| ----- | ----------------- |
| Statement      | The user shall be able to use the program in its entirety through the command line interface       |
| Source   | The Development Team        |
| Dependency   | None        |
| Conflicts   | None        |
| Supporting Material   | Use Case Diagram        |
| Evaluation Method   | By running the program        |
| Revision History   | TBD        |
* **3.3 Physical Environment Requirements**

| No.      | PER1 |
| ----- | ----------------- |
| Statement      | The user shall run the program with Windows       |
| Source   | The Development Team        |
| Dependency   | All        |
| Conflicts   | None        |
| Supporting Material   | None        |
| Evaluation Method   | By running the program        |
| Revision History   | TBD        |

| No.      | PER2 |
| ----- | ----------------- |
| Statement      | The user shall have a JDK of 14 or higher       |
| Source   | The Development Team        |
| Dependency   | All except PE1        |
| Conflicts   | None        |
| Supporting Material   | None        |
| Evaluation Method   | By running the Java version        |
| Revision History   | TBD        |
* **3.4 User and Human Factors Requirements**

| No.      | UHR1 |
| ----- | ----------------- |
| Statement      | The user shall be able to access the “help” menu through the command line       |
| Source   | The Development Team        |
| Dependency   | None        |
| Conflicts   | None        |
| Supporting Material   | None        |
| Evaluation Method   | Run the argument in the command line        |
| Revision History   | TBD        |
* **3.5 Documentation Requirements**

| No.      | DoR1 |
| ----- | ----------------- |
| Statement      | The programmers shall write a Javadoc        |
| Source   | The Development Team        |
| Dependency   | None        |
| Conflicts   | None        |
| Supporting Material   | None        |
| Evaluation Method   | View generated documentation        |
| Revision History   | TBD        |
* **3.6 Data Requirements**

| No.      | DR1 |
| ----- | ----------------- |
| Statement      | The programmers shall have a general knowledge of tree data structures       |
| Source   | The Development Team        |
| Dependency   | None        |
| Conflicts   | None        |
| Supporting Material   | None        |
| Evaluation Method   | Syntactically correct dot files        |
| Revision History   | TBD        |
* **3.7 Resource Requirements**

| No.      | RR1 |
| ----- | ----------------- |
| Statement      | The programmers shall package the end project into a Java archive (JAR)       |
| Source   | The Development Team        |
| Dependency   | None        |
| Conflicts   | None        |
| Supporting Material   | None        |
| Evaluation Method   | Running the program without having to download/install any external programs        |
| Revision History   | TBD        |
* **3.8 Security Requirements**

| No.      | SR1 |
| ----- | ----------------- |
| Statement      | The program shall log file accesses       |
| Source   | The Development Team        |
| Dependency   | None        |
| Conflicts   | None        |
| Supporting Material   | Use Case Diagram        |
| Evaluation Method   | Run program, read standard output        |
| Revision History   | TBD        |

| No.      | SR2 |
| ----- | ----------------- |
| Statement      | The Development Team shall close all open file buffers when they are not using them       |
| Source   | The Development Team        |
| Dependency   | None        |
| Conflicts   | None        |
| Supporting Material   | None        |
| Evaluation Method   | Check the code        |
| Revision History   | TBD        |
* **3.9 Quality Assurance Requirements**

| No.      | QA1 |
| ----- | ----------------- |
| Statement      | The system shall detect and isolate incorrect file(s) and/or directory/directories       |
| Source   | The Development Team        |
| Dependency   | None        |
| Conflicts   | None        |
| Supporting Material   | None        |
| Evaluation Method   | Run program with faulty file(s)        |
| Revision History   | TBD        |

| No.      | QA2 |
| ----- | ----------------- |
| Statement      | The programmers shall not hardcode file paths       |
| Source   | The Development Team        |
| Dependency   | None        |
| Conflicts   | None        |
| Supporting Material   | None        |
| Evaluation Method   | Run program on several different computers        |
| Revision History   | TBD        |

***Section 4: Supporting Material***
* **!!!!!Here is where you put all your analysis work from which you derived the above requirements. It may include UML or other diagrams, notes, memos, etc.)**

