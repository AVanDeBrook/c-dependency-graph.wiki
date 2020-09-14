# Welcome to the C Dependency Graph wiki!

Test-driven development (TDD) has been used widely to improve the quality for software development. To use TDD for embedded systems based on the C programming language, we must be able to run the tests on the host computer, which involves the mockup of the functions designed to run on the target. To reduce the amount of work of mocking-up, we need to reduce the number of function calls  (the dependencies) between modules (a module is usually contained in a single source file) as much as possible. Seeing the graph of dependencies is the first step to reduce it. Doxygen can be used to generate call graphs and caller graphs of all functions in a project by generating the DOT (a graph description language) source files, which can be processed by Graphviz (the tool that processes DOT files). While these graphs can show us the dependencies between different modules, they are too cluttered. We need to reduce these graphs to only display the dependencies between the modules.

# Product Vision
 * To reduce the amount of work of mocking-up, we need to reduce the number of dependencies between modules by creating images of the dependency graphs to be able to view a top-layer design of a project
 * define one sentence/statement that clearly communicates the vision for your product to be delivered by November 24th. Example vision statement for a messaging app product: "To allow content sharing between groups of friends on smart phones". Publish your vision statement on your team github. You can place it by your product name or description box.

# Team Roles
* **Customer:** [Dr. Jianhua Liu](https://github.com/eraus)
* **Product Owner:** [Tayler King](https://github.com/PikaChuBolt)
* **Scrum Master:** [Corrina Del Greco](https://github.com/corrinadelgreco)
* **Team Members:**
  * [Corrina Del Greco](https://github.com/corrinadelgreco)
  * [Aaron Van De Brook](https://github.com/AVanDeBrook)
  * [Samantha Shultz](https://github.com/samanthacombs)
  * [Luis Mora](https://github.com/spoofaloof)