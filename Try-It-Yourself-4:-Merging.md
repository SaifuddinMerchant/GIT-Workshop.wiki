### Fast Forward Merge (No Demo)

### Merging Feature 1 to Master (No Conflicts)

`git pull`

git pull is a shortcut available for _git fetch_ and _git merge_

* check all the branches you have pulled down

`git branch -a`  
`git remote -v`

* Merge feature1 to the master branch

`git merge feature1`

![Merge Branch 1](https://dl.dropboxusercontent.com/u/439270/GIT/GIt%20Repo%20-%20%20Merge%201.jpg)

### Merging Feature 2 to Master (Conflicts!)

`git merge feature2`

* Handling of conflicted files

* Push the master branch to remote repository - so that repository gets synced up with merged Master

`git push`