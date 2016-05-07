Revert changes to modified files.

git reset --hard

Remove all untracked files and directories. (`-f` is `force`, `-d` is `remove directories`)

git clean -fd

Reverting a commit changes

git revert *_commit-id_*

Revert the changes specified by the fourth last commit in HEAD and create a new commit with the reverted changes.

git revert HEAD~3

Revert the changes done by commits from the fifth last commit in master (included) to the third last commit in master (included), but do not create any commit with the reverted changes. The revert only modifies the working tree and the index.

git revert -n master~5..master~2

