Download the latest version of I2B2 software from https://www.i2b2.org/software/   
Be sure to download the source zip files for: I2B2 core server, I2B2 webclient and I2B2 data   
Once downloaded, unzip each file, cd into directory, zip the contents again following our conventions. Calculate shasum and update provisioning with the latest version name and shasum in the groupvars/all file.   
Transfer these three files to eureka-packages.bmi.emory.edu by scp and place them in /var/www/html/ansible-packages.   

We maintain patches for the i2b2 PM cell and the i2b2 web client. We employ the following Git-based process for re-integrating our patches with a new release of i2b2:   
Fork eurekaclinical/i2b2-pm-cas and eurekaclinical/i2b2-webclient-cas into your git repo. For each repo, follow the procedure below to apply the patch:   
1) Clone your repo on your local machine and checkout master branch. 
2) Do a git reset --soft upto the very first commit on the master branch.   
3) All changes will appear as modified files, and now they can be committed as a single commit to your local repo.   
4) Do a git commit and push to your fork.   
5) Checkout `upstream-releases` branch on local. 
6) In the `upstream-releases` branch, replace the contents of the repo with the new version of the i2b2 software that you downloaded from the I2B2 software site (except for the `.gitignore`). If you were successful, Git should show the diff between the old and new versions of the software as uncommitted changes. Review the changes to determine if any changes are likely to conflict with the patches.
7) Commit the changes. The commit message should indicate the new version of the third-party software.
8) Tag the commit above with the new version of the software. Each repo has its own naming convention -- follow it.
9) Checkout the master branch.
10) Rebase on the `upstream-releases` branch with `git rebase upstream-releases`.
11) Invoke `git pull origin master` to merge the rebased branch with the master.
12) If the previous 2 steps were successful, Git applied the local patches to the new version of the software successfully.
13) If there were conflicts, you will need to resolve them. Carefully review the conflicts. You may need to incorporate the changes in the new upgraded version along with the patch code.   
14) Create a new alpha or beta release of the patched software by creating a new tag. Each repo has its own naming convention -- follow it.
15) Update provisioning roles i2b2-hive-1-cas/default/main with the new version and shasum of the patched i2b2-pm-cas code and i2b2-webclient-cas/default/main with the new version and shasum of i2b2-webclient-cas.   
16) Update the provisioning role I2b2-data-1/default/main with the latest version of the downloaded data package and its shasum.