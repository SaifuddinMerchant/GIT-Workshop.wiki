### Basic Folder Setup
1. Create a project called **My-Application-Test**
2. Content: https://dl.dropboxusercontent.com/u/439270/Introduction%20To%20GIT/Introduction%20To%20GIT.zip
3. Create a folder structure locally - src/main/java
4. Copy the ReadMe.md File provided to the project home folder

## Local Repository

### Initialize the local GIT repository

`git init` 

### Check the initial status of your files

`git status`  

![GIT Init view Status](https://dl.dropboxusercontent.com/u/439270/GIT/GIT%20status%20-%20Init.jpg)

### [Stage](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics) and Commit your files

`git add .`  
`git commit --message "Initialize the My Application Test project"`

alternate (for non new files): `git commit -am "Initialize the My Application Test project"`  

**New Option** -a OR --all  
Tell the command to automatically stage files that have been modified and deleted, but new files you have not told Git about are not affected.

### View commit history

`git log`  
alternate: `git log --stat --pretty=short --graph`

## Remote Repository

### Push changes to remote repository

1. Create a blank remote repository called **My Application Test** on github

`git remote add origin <git repository link>`  
`git remote -v`  
`git push origin master` OR alternate: `git push`

## Switch User

### Team Member gets this project from the remote repository so he/she can work on it

`git clone <git repository link>`  
`git remote -v`