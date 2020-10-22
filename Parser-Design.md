NOTE: Page is in need of updating to reflect new design changes

# Parser Design
* If we want a fully functional parser we'll need a parser/lexer system, otherwise we can use string functions built-in to Java's String class

* Create object for each graph:
  * Needed attributes:
    * Graph name
    * Graph module (graph prefix e.g. in MODULE_funcitionname() MODULE is the module prefix)
    * List of nodes
    * List of connections (possibly omit)

* Create object for each node:
  * Needed attributes:
    * Node name (label in the attribute list)
    * Node ID (will take the form Node`N` where `N` is a number)
    * attribute key, value pairs
    * attribute string (for debugging)

* Create graph/node objects as is, worry about details later
* Connections between nodes should just be Node object references

## Notes
* Assume parser will be passed contents of file, will not have to read them
* Worth making a lexer(?)
* All call graphs are digraph (directed graphs)
* Could use a template system to make writing graphs easier (see [other repo](https://github.com/AVanDeBrook/dot-expander) for example)
* Can probably make a general storage class and extend off of that for specific uses (e.g. node, graph, module, etc.)