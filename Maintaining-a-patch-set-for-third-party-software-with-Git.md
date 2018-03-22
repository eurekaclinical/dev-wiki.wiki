We maintain patches for the i2b2 PM cell and the i2b2 web client. We employ the following Git-based process for re-integrating our patches with a new release of i2b2:
1) Create an `upstream-releases` branch that starts at the commit just prior to the patches. If you are maintaining two copies of the repository, one in eurekaclinical and a personal copy, call the local tracking branch for your personal copy `upstream-releases`, and call the local tracking branch for your eurekaclinical copy `upstream-upstream-releases`. This somewhat awkward naming maintains consistency with how we name the `master` and `upstream-master` local tracking branches.
2) In the `upstream-releases` branch, replace the contents of the repo with the new version of the i2b2 software (except for the `.gitignore`). If you were successful, Git should show the diff between the old and new versions of the software as uncommitted changes. Review the changes to determine if any changes are likely to conflict with the patches.
3) Commit the changes. The commit message should indicate the new version of the third-party software.
4) Tag the commit above with the new version of the software. Each repo has its own naming convention -- follow it.
5) Checkout the master branch.
6) Rebase on the `upstream-releases` branch with `git rebase upstream-releases`.
7) Invoke `git pull origin master` to merge the rebased branch with the master.
8) If the previous 2 steps were successful, Git applied the local patches to the new version of the software successfully.
9) If there were conflicts, you will need to resolve them.   
11) Create a new alpha or beta release of the patched software by creating a new tag. Each repo has its own naming convention -- follow it.