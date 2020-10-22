NOTE: This page is in need of updating to reflect new design changes!

# Program Flow Design

The project has a Manager class, which serves as an intermediary between the other classes. They do not pass information to each other; instead they give it to the Manager which will provide it to the next class in the sequence.

### Configuration Class
This is first in the sequence. Here, the command-line arguments from the user are used to determine the location of a single DOT file or directory containing DOT files.
* In: Command line arguments
* Out: Location of DOT file(s)

### Reader
The DOT file(s) are read from their locations and their contents are converted to a string. A file to a string is a one-to-one relationship. These strings are collected into a list and passed to the Manager, which will provide them to the Parser class one by one.
* In: Location of DOT file(s)
* Out: A list of strings (file contents)

### Parser
The parser can only receive one string at a time, hence the usage of the Manager to feed them from the list provided by the Reader. It parses that string and creates a graph object. These are passed back to the Manager class to be collected and re-formed into a list there.
* In: Single string (file contents)
* Out: Graph object

### Graph Manipulator
The graph manipulator requires all of the graph objects at once. It removes connections within a graph object and adds connections between functions in separate modules (not functions inside the module).

To be added to this page later: The Graph, Modules, and Nodes are contained in Object-Oriented style.