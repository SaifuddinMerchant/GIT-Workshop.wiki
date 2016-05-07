### Basic Folder Setup
1. Create a project called "My Application Test"
2. Create a folder structure locally - src/main/java
3. Copy the ReadMe.md File provided to the project home folder

## Local Repository

### Initialize the local GIT repository

    git init 

### [Stage](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics) and Commit your files

``git add .
git commit --message "Initialize the My Application Test project"

alternate: git commit -am "Initalize the My Application Test project"

View commit history

git log
alternate: git log --stat --pretty=short --graph

Push changes to remote repository

a) Create a blank remote repository called "My Application Test" on github

git remote add origin <git repository link>

git remote -v
git push

Team Member gets this project so he/she can work on it

git clone <git repository link>
git remote -v