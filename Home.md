# Commands


## Track 1

 * `stash`: Stores your local changes (changes only, no new files). Useful to store uncommited changes between checking out other branches or pulling changes
 * `cherry-pick`: you take a single commit (changeset) existing in other branch into your current branch. git tries to apply the changeset and if fails or conflict you will have to resolve it before continuing
 * `revert`: creates and applies a reverse changeset from one already existing. This is useful to roll back single commits (or even whole merge commits) in branches which can't be force updated.
 * `merge conflict`: resolve conflicts when it happens. Reproduce and resolve the merges during the order phase

## Track 2

 * `clean`: removes files (and directories) not added yet to the repository. This helps keeping your directory free of cruft and avoid accidental additions to the repository. Try creating few files and directories and apply `git clean -f *.txt` or `git clean -df` to remove all files and directories.
 * `reset`: changes the working tip of your branch keeping all the changes between your state and the commit you targetted. Try this: 
   1. create a new branch
   1. write down or copy sowmerhere the current commit of the branch
   1. make changes and create three commits
   1. reset to the copied commit
   1. check the git status... what do you have=
   1. Check the history... where are you?
   1. When can you use this?
 * `reset --hard` changes the working tip of your current branch discarding all the changes from commits after that. Repeat the steps of `reset`
 * `checkout --`. It replaces the contents of a single file with the contents as seen from other reference. Some things to try:
   1. checkout a file from the `empty` branch `git checkout origin/empty -- path/to/file`
   1. change a file and reset local contents of the file to the ones in previous commit `git reset -- path/to/file` (this equals to `git reset HEAD -- path to file`)

## Track 3

 * `log`: Use it to explore the commits in a branch, this is useful to copy commit ids
 * `reflog`: keeps a log of all the actions you did and keeps a reference of the commit you were in, this is very useful to trace back your steps in case you think you screw up something
 * `diff`: compare the files between revisions, branches, etc. 
   1. Check compare in GitHub
   1. Try to make diffs of changes between commits A..B A...B (hint: https://stackoverflow.com/questions/462974)
   1. Try using `git difftool` for a gui
 * `blame`: Shows line by line who edited a file. Check this in GitHub. Follow the history of each line a bit
 * `references`: Read a bit about what HEAD, ORIG_HEAD, FETCH_HEAD, MERGE_HEAD, CHERRY_PICK_HEAD. https://www.atlassian.com/git/tutorials/refs-and-the-reflog try to see how they change when you push, pull, etc. Investigate fancy references like `git log master@{"10 minutes ago"}` or `git log HEAD^^^`, `git diff master~2`
 * `bisect`: Runs a binary search to find in what commit something broke. This I don't know myself too well, so you are on your own here. You can make few commits and one explicitly breaking a file json format. Follow the bisect manual: https://git-scm.com/docs/git-bisect

## Track 4

 * `commit --amend` Fixes the previous commit you did. Super useful if you did some typo or you want to rewrite the last commit you made. This is better used when you haven't pushed your changes already to the remote. Try this:
    1. Make a commit with a typo
    1. Make changes to a file, add the file and do `git commit --amend`
    1. Make another `git commit --amend` to change the description only
 * `commit --fixup` This is useful when there are some things you want to fix some commits that happened down the line in your branch. You will need to use `git rebase -i --autosquash` (from track 5) to complete this. For now try this.:
    1. Make a commit with a typo write down its commit id
    1. Make 2 more changes and commit them commits
    1. Fix the typo, add the file and run `git commit --fixup=<commit_id_to_fix>`
    1. Check how the log looks
    1. Remember this for track 5

## Track 5

 * `submodule`: Reference other modules. Key points to understand:
    * Adding submodules
    * Updating submodules
    * Forcing submodule to a commit
    * Recursive submodules
 * `rebase`: Allows replaying commits on top of another branch. It can be used to get cleaner and linear history instead of using merges. It also allows rewriting and cleaning up the branch history. Ask the mentors for some exercise with this
 * `rebase -i`. Allows you to see the changes to be applied as part of rebase before they happen. You can then edit the list of commits to be applied. But for now just run a simple rebase with `-i` and familiarise with the things that can be done
 * `rebase -i (edit)`: In the `rebase -i` screeen, mark a commit for edit. It will stop the rebase and let you make changes with `--amend`. Follow the instructions on how to complete the rebase after that
 * `rebase -i (squash)`: In the `rebase -i` screeen, mark a commit for squash, it will merge the marked commit with the one above it, making it one. You will be asked to provide a new message for it.
 * `rebase -i --autosquash`: This picks up from the `git commit --fixup`, if you run `git rebase -i --autosquash` you will see the fixup commit under the commit you referenced for the fix. It will perform a special kind of squash of those 2 commits without prompting to change the message.
 * `bonus 1` ask the mentor if you get there (Work in progress)

 ## Track 6

This is work in progress, but ask the mentor what possible tricks you can do for these:

 * `bonus 1`
 * `bonus 2`
 * `bonus 3`
 
