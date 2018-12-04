# How to get started with Git

### This document will briefly explain how to set up Git on your computer, pull content from the directory and start coding. 
## Installation
Start by downloading Git
* [On Windows (not recommended)](http://git-scm.com/download/win)
* On Mac:
    * git --version. If you don’t have git installed, it will prompt you to install it. You will also be asked if you want to install Xcode Command Line Tools. Do it. 
* [Also available on Mac here](https://desktop.github.com/)
* [For Linux check this site](https://git-scm.com/download/linux)

## Getting started
Once you have Git installed you have to download the Git repository of Pumba. For this to work you must have a Github Account and the owner of the project needs to invite you. Once you have been invited you need to change directory to the folder you want to download the project to. Some useful commands to move around in folders using the terminal:
* ls stands for “list” and lists all the files and folders available in the current directory
* mkdir followed by a name will create a new folder with that name in your current directory. 
Ex: 
    * “mkdir repos” will create a folder named pumba in your current directory. 
* cd stands for “change directory” and is followed by either the name of the directory 
you wish you change to, or .. (two dots) to jump out one step. 
Ex:
    * “cd repos” will change folders into the pumba folder. 
    * “cd ..” will change folders outwards. If you are in /Desktop/repos and use [cd ..] you will change to Desktop.

* Next you need to clone down the project using the following command: 
git clone https://github.com/pumpumba/project_TBD.git. 
* ALL THE CODING MUST BE DONE IN THE DEVELOPMENT BRANCH!

This is how it can look once you have downloaded and installed everything: 
[Getting started MacOS](https://github.com/pumpumba/project_TBD/blob/git_readme/readme_files/Gettingstartedmac.png)

## More commands
* git clone  &lt;address&gt; - Clones down the project. Only has to be done once. 
* git status – Look at what has been added for a commit. 
* git add &lt;filename&gt; -Adds a file for commit.
* git add -u – Adds all the files you have changed for a commit. Does NOT include files you have created or removed. 
* git commit – Commits the changes locally. 
* git push – Uploads your local commits. 
* git pull – Downloads commits.
* git diff – Lets you see what you have changed but not committed. 
* git checkout – Changes to another branch.
* git branch – Creates a branch.
* git stash – Removes your changes you have done locally. Can be used when you want to do a git pull but Git says you have made changes locally and you want to throw away what you have done locally. 

There are more commands. Look at this PDF for more info: https://education.github.com/git-cheat-sheet-education.pdf

A beginner's guide that explains everything:
https://www.techspot.com/guides/835-linux-command-line-basics/
