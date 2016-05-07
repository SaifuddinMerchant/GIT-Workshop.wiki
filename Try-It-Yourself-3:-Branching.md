## Create a branch

`git branch` -- view all branches   
`git branch feature1`

![GIT Branch - List of Branches](https://dl.dropboxusercontent.com/u/439270/GIT/Git%20Branch%20-%20List.jpg)

### Create a new Feature 1
* Switch to your feature branch and perform a commit  

`git checkout feature1`  
`git add .`  
`git commit -m "Feature 1 commit"`

alternate: `git checkout -b feature1` --create a branch called feature1 and check it out (switch to it as head)

### Project Manager - Emergency

* The ReadMe.md file must be updated

`git checkout master`  
`git status`  

* Makes changes to the ReadMe.md file

`git commit --am "Making an emergency change as requested"`

* Push the changes in Master to the remote branch
`git push`

### Back to work on Feature 1

`git checkout feature1`

make additional feature changes and commit

Push your new feature branch to the remote repository
`git push origin feature1`

Try It Yourself 3b - Branching

Create a branch

`git branch feature2`  
`git branch`

Switch to your feature branch and perform a commit
`git checkout feature2`  

Make the changes as needed
`git add .`  
`git commit -m "Feature 2 commit"`

Push your new feature branch to the remote repository
git push origin feature2