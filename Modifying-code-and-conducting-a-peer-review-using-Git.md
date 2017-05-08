This document describes the steps needed to ask for, and to perform a peer review on source code for any Eureka! Clinical project.  For this document, we will use the Eureka! Clinical Analytics codebase as an example.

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

After the code is modified, and works with the latest codebase, submit a pull request to GitHub.  

# Conducting a peer review
The peer reviewer will review the changes online and ask questions through GitHub's commenting mechanism. The reviewer may merge the request or ask for additional changes. The reviewer may also test the changes, if needed, as follows:

* Find the ID number of the pull request. This is the sequence of digits right after the pull request's title.
* Fetch the reference to the pull request based on its ID number, creating a new branch in the process:
```
git fetch upstream pull/ID/head:BRANCHNAME
```
* Switch to the new branch that is based on this pull request:
```
git checkout BRANCHNAME
```
At this point, you can do anything you want with the branch. You can review code, or build and run it.