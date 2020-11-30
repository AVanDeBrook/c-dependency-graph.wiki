NOTE: Page is in need of updating to reflect new design changes

# Parser Design
* If we want a fully functional parser we'll need a parser/lexer system.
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