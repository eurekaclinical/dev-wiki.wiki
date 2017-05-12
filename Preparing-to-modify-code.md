To make changes to the a codebase, first obtain a copy of the code and create a personal fork, as described on [[Creating and forking projects|Creating and forking projects]] page.

Now, checkout the personal master branch, make sure it's up to date, and then create a new feature branch from that branch

# Modifying code in Git repository
```
$ git checkout upstream-master # checkout the local branch that tracks the remote upstream branch
$ git pull # update the branch to get latest changes to upstream
$ git checkout master # change to personal fork's master branch
$ git rebase upstream-master # pull in all the changes from upstream
$ git checkout -b bugfix # create a "bugfix" branch, and change to it
$ vi ImportantObject.java # make changes to the code
$ git checkout upstream-master # change to the local branch that tracks upstream master
$ git pull # update to the latest upstream
$ git checkout master # change to the person master branch
$ git rebase upstream-master # update the personal fork master to latest upstream
$ git checkout bugfix # back in the "bugfix" branch
$ git rebase master # pull in any changes since the "bugfix" branch was started
$ # if rebase is fine, perform QA to make sure the fix works with latest code
$ # if rebase fails, fix conflicts and make a new commit in the "bugfix" branch
```