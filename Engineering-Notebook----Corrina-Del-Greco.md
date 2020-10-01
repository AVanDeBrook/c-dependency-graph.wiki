# Engineering Notebook -- Corrina Del Greco

### 10/1/2020
* Resolved issue with submitting SRS/SDS documentation (we had a markdown wiki, Canvas assignment asked for .dox).
* Sprint 1 Demo

### 9/30/2020
* Met with team to work on SDS
* Discussed Parser--whether looping through each "file" (string) and collecting results was the Manager's job (send one string at a time to the Parser) or the Parser's (receive list, return list). Decided on Parser for simplicity's sake.

### 9/29/2020
* Met with team to work on SDS

### 9/24/2020
* Met with team, worked through Luis' merge conflict issue

### 9/22/2020
* Helped Sam pull the changes that I made to the master branch into her PR branch
   * Encountered merge conflicts
   * Set up merge tool
* Updated wiki page [Setting Up Dev Environment](https://github.com/AVanDeBrook/c-dependency-graph/wiki/Setting-Up-Dev-Environment) to include steps to set up to Tortoise Git as a merge tool to
* Helped with Reader (story card #11) - add checks for invalid file/directory
* Met with team to work on SRS

### 9/??/2020
* Wrote wiki page [Setting Up Dev Environment](https://github.com/AVanDeBrook/c-dependency-graph/wiki/Setting-Up-Dev-Environment)

### 9/17/2020
* Fixed previous PR
   * [Pull Request for Hotfix](https://github.com/AVanDeBrook/c-dependency-graph/pull/24)
   * Removed instances of Manager in the other classes that were leftover from refactoring
* Helped with Reader (story card #11)

### 9/15/2020
* Completed story card #9, Manager
   * [Pull request for story card #9](https://github.com/AVanDeBrook/c-dependency-graph/pull/20/files)
   * Created skeleton code based on [program design flow](https://github.com/AVanDeBrook/c-dependency-graph/wiki/Program-Flow-Design)
   * Created method stubs for future stories to know what the expected input and output is
   * Refactored my code
      * Originally had the helper classes (Reader, Parser, Manipulator, etc) creating instances of the Manager class so they could call a provideXXX() method to give the Manager their result (the thinking behind this was the design: the Manager serves as an intermediary and the classes do not share data)
      * Decided that ^ was ridiculous and instead properly used return types (had Manager call a method in the class to return the result).

### 9/??/2020
* Met with team to discuss program design and workflow
   * Wrote wiki page [Program Flow Design](https://github.com/AVanDeBrook/c-dependency-graph/wiki/Program-Flow-Design) to summarize our talk about program flow
   * Updated wiki page [Project Workflow](https://github.com/AVanDeBrook/c-dependency-graph/wiki/Project-Workflow) on Git to show review process and more Git commands