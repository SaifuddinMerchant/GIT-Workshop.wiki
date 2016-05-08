## Revering changes
### Revert changes to a previous commit - soft revert

`git reset --soft *_commit-number_*`

### Revert changes to a previous commit - mixed revert

`git reset --mixed *_commit-number_*`

### Revert changes to a previous commit - hard revert

`git reset --hard *_commit-number_*`

Remove all untracked files and directories. (`-f` is `force`, `-d` is `remove directories`)

git clean -fd

Reverting last committed changed 

`git revert HEAD^`

Revert the changes specified by the fourth last commit in HEAD and create a new commit with the reverted changes.

`git revert HEAD~3`

Revert the changes done by commits from the fifth last commit in master (included) to the third last commit in master (included), but do not create any commit with the reverted changes. The revert only modifies the working tree and the index.

`git revert -n master~5..master~2`

