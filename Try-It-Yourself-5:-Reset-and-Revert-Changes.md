## Resetting changes

* RESET for removing history. Should be only used on branches that have not been shared

### Soft reset

`git reset --soft *_commit-number_*`

### Mixed reset

`git reset --mixed *_commit-number_*`

### Hard reset

`git reset --hard *_commit-number_*`

### Remove all untracked files and directories. 

`git clean -fd`   -- -f is force, -d is remove directories

### Revert Syntax

* REVERT a commit and creates a new commit with the reverted changes. Does not over-right the history. Required if you have remote shared your branch

* Reverting last committed changed 

`git revert HEAD^`

* Revert the changes specified by the fourth last commit in HEAD and create a new commit with the reverted changes.

`git revert HEAD~3`

* Revert the changes done by commits from the fifth last commit in master (included) to the third last commit in master (included), but do not create any commit with the reverted changes. The revert only modifies the working tree and the index.

`git revert -n master~5..master~2`

