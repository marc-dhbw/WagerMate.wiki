# Git commit
* Before you commit, go to Code --> Reformat and Cleanup --> Run (automatically adjusts braces layout, indentation)
* Only commit if the code is working (if you have to commit, while it is not working, for whatever reason start it with **WIP:**)
* Written in English
* First letter of the commit message is capitalized
* Starts with verbs like **Added**, **Replaced**, **Changed**, ...
* **Do not commit onto the main branch**
* **Do not force push any changes if you do not know what you are doing!**

***

# Git Branches
* Names in English
* Every User Story gets a new Branch
* The Branch Name has to include the feature you are adding
* When the User Story is completed, create a merge request to the main branch and assign someone
* Example branch: feature-XYZ, refactor-XYZ

***

# Git Pull Requests
* Written in English
* Small Overview
* Name of the Request contains Story / Task Number (e.g. Example Request | Task #TaskNumber)

***

# Code Guidelines
* Interface-, Class-, Method-, and Variable Names are English
* Interfaces begin with a capital _I_ following the interface name, and the first letter is also capitalized(e.g., _IName_)
* Classes begin with a capital _C_ following the class name, and the first letter is also capitalized (e.g., _CName_)
* Methods begin with a capital letter
* Variables start with a upper case letter and are written in pascalcase (e.g., VariableName)
* Functions start with a upper case letter and are written in pascalcase (e.g., FunctionName())
* Braces Layout: “At next line (BSD style)”


***

# Wiki Guidelines
* The Wiki is written in English.
* If you add a feature the user can see like a button, add a short explanation for it in the wiki. If you just add a feature, the user can not see and is irrelevant for the user (something in the background), you don't write it into the wiki.
* The user should be able to use our product, after reading the wiki, and he should not have to figure it out all alone.
