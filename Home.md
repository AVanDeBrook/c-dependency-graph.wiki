# Welcome to the C Dependency Graph wiki!

Test-driven development (TDD) has been used widely to improve the quality for software development. To use TDD for embedded systems based on the C programming language, we must be able to run the tests on the host computer, which involves the mockup of the functions designed to run on the target. To reduce the amount of work of mocking-up, we need to reduce the number of function calls  (the dependencies) between modules (a module is usually contained in a single source file) as much as possible. Seeing the graph of dependencies is the first step to reduce it. Doxygen can be used to generate call graphs and caller graphs of all functions in a project by generating the DOT (a graph description language) source files, which can be processed by Graphviz (the tool that processes DOT files). While these graphs can show us the dependencies between different modules, they are too cluttered. We need to reduce these graphs to only display the dependencies between the modules.

# Product Vision
 * Create visual representations of the dependencies between modules to reduce the amount of work necessary to mock functions.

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

**_Team Name:_ !!!!!your team name here** 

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
  * !!!!!You do not have to repeat the standards included in the project plan. Instead, cite any standards that are specific to the system requirements.
* **Definitions, Acronyms, and Abbreviations**
  * !!!!!Include any that are needed to read this document or "none" if document is self-explanatory and no acronyms or abbreviations will be used

***Section 2: Product Overview***
* **Assumptions**
  * The user will provide applicable dot file(s)
  * The user provides only necessary file(s) for the dependency graphs
  * !!!!!
* **Stakeholders**
  * Jianhua Liu
  * Ilhan Akbas
  * Shafagh Jafer
  * !!!!!A stakeholder is anyone who has an interest in the system to be developed. For example, the customer, the various classes of users, applicable regulatory agencies, ... List each category of stakeholder and give a phrase or a sentence to describe their interest or concerns
* **Event Table**
  * !!!!!Look @ Word doc to finish table and create img to put in here
* **Use Case Diagram**
  * !!!!!Look @ Word doc to finish table and create img to put in here
* **Use Case Descriptions**
  * !!!!!Must finish above first

***Section 3: Specific Requirements (!!!!!Fill in charts from word doc to put under each)***
* **3.1 Functional Requirements**
* **3.2 Interface Requirements**
* **3.3 Physical Environment Requirements**
* **3.4 User and Human Factors Requirements**
* **3.5 Documentation Requirements**
* **3.6 Data Requirements**
* **3.7 Resource Requirements**
* **3.8 Security Requirements**
* **3.9 Quality Assurance Requirements**

***Section 4: Supporting Material***
* **!!!!!Here is where you put all your analysis work from which you derived the above requirements. It may include UML or other diagrams, notes, memos, etc.)**

