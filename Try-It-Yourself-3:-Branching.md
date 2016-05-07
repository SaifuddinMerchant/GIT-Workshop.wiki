## Create a branch

`git branch` -- view all branches   
`git branch feature1`

![GIT Branch - List of Branches](https://dl.dropboxusercontent.com/u/439270/GIT/Git%20Branch%20-%20List.jpg)

### Create a new Feature 1
* Switch to your feature branch and perform a commit  

`git checkout feature1`  

* Add new files for Common.java and Feature1.java

`git diff`  
`git add .`  
`git diff --cahced`  
`git commit -m "Feature 1 commit"`

alternate: `git checkout -b feature1` --create a branch called feature1 and check it out (switch to it as head)

### Project Manager - Emergency (**_Manager Fix 1_**)

* The ReadMe.md file must be updated

`git checkout master`  
`git status`  

* Makes changes to the ReadMe.md file

`git commit --am "Making an emergency change as requested"`

* Push the changes in Master to the remote branch

`git push`

### Back to work on Feature 1

`git checkout feature1`

* Make additional feature changes and commit (DIY)

* Push your new feature branch to the remote repository

`git push origin feature1`

### Mean while team 2 is working on new Feature 2

`git checkout -b feature2`  

* Make the changes as needed

`git add .`  
`git commit -m "Feature 2 commit"`

* Push your new feature branch to the remote repository
git push origin feature2

### Remote Repository Status
![Remote Repository Status at end of step](https://dl.dropboxusercontent.com/u/439270/GIT/GIt%20Remote%20Repo%20-%20Status.jpg)