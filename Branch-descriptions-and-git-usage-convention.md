# Branches in our tree.

* **1.3.x** : Our main development branch. This is the default branch, and is what you should initially pull from.
   *  Compatible Java 6. no support for Java 5
   * multiDB
* **master**: No version on this branch. Main differences compare to 1.3.x are:
  * LVEnhancer / LocalVariableEnhancer : used bytecodeparser
  * different implementation of multi-DB
* **1.2.x**: Maintenance branch for 1.2.x (only security issues will be added). Compatible Java 5.
* **1.2.5.x-security**: Maintenance branch for 1.2.5.x (only security issues will be added). Compatible Java 5.
* **1.2.6-security**: Maintenance branch for 1.2.6.x (only security issues will be added). Compatible Java 5.

# Git usage convention. 

No one should push changes directly in any branches. All changes should go through a Pull request.
