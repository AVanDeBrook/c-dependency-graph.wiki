# Engineering Notebook -- Luis Mora

## 10/19/2020 - 10/23/2020
 * have been working on changing the design of graph - node to node - edge
 * merged second draft of parser --- parser absorbed job of graph manipulator
 * graph objects were removed and will be handled with Node and Edge type array lists
 * handling edge cases with aaron for module prefixes --- ex/ RTOS functions do not follow the XXX_function naming convention ---- ex/ \_\_attribute__ is ignored as it produces an empty string
 * removed duplicate nodes from global arraylist
 * am and will work on finishing parser with team

## 10/12/20 - 10/17/20

* worked on initial implementation of parser
 * handled major cases except edge case
 * helped in refactoring the parser -- suggested using maps instead of loops to speed up process
 * brainstorming/designing next step in the logic flow -- removing internal connections within manipulator
 * finding and solving errors in logic flow --- are nodes added unique? how are we saving connections? 
 * design - should the parser make modules or the manipulator?
 * thinking of test cases for parser


## Things I have learned this semester
  * Markdown
  * Git Links/ Wiki's
  * how to work with Gradle
     * build.gradle contains the settings needed to automate the build process
     * settings.gradle specifies where the project starts
     * gradle run --args="provide java application arguments here"