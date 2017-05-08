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

After the code is modified, and works with the latest codebase, send an email for a peer review.  The peer reviewer should perform the following steps to get the code changes in order to validate them.  Replace 'other-developer' with the username of the person requesting the peer review.  Replace $USER with the peer reviewer's username.

# Performing a code review
```
$ git remote add other-developer $USER@git.cci.emory.edu:/opt/git/other-developer/eureka # add other developer's repository, if it doesn't exist already
$ git fetch other-developer # fetch the latest changes from the developer's repository
$ git checkout other-developer/bugfix # checkout whichever branch needs to be peer reviewed
$ git diff master # diff the branch against whichever branch you choose (master, upstream-master, etc)
$ # test the changes, if needed
```

If the code changes are valid, then the code can be integrated into upstream with a merge.

# Integrate code changes
```
$ git checkout upstream-master # switch to the local branch that tracks remote upstream branch
$ git merge other-developer/bugfix # bring changes from other-developer's "bugfix" branch into upstream (should generally be a fast-forward merge)
$ git push upstream upstream-master:master # if the merge is successful, send the local upstream master branch to the upstream master branch
```
Now, the upstream code should contain the bugfix from other-developer.