# Engineering Notebook -- Corrina Del Greco

### 9/22/2020
* Helped Sam pull changes I made to the master branch into her PR branch.
* Encountered merge conflicts. Set up Tortoise Git as a merge tool.
   * [Download Tortoise Git](https://tortoisegit.org/download/)
   * Run in git bash:
```bash
git config --global mergetool.tortoisemerge.cmd '"C:/Program Files/TortoiseGit/bin/TortoiseGitMerge.exe" -base:"$BASE" -theirs:"$REMOTE" -mine:"$LOCAL" -merged:"$MERGED"'
```
```bash
git config merge.tool tortoisemerge
```
   * (to open and use the tool to resolve merge conflicts)
```bash
git mergetool
```
* Helped with Reader story card (#11) - add checks for invalid file/directory
* Team met to work on SRS

