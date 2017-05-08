The git workflow the AIW team has chosen is to have one central, upstream repository, which consists of a stable version of the code, and individual developer forks, which are used for developing new features until they are ready. This page provides instructions for creating projects and forking them.

# Forking an existing Git repository
Most commonly, developers will want to fork an existing repository, which can either be the upstream copy or another developer's. In order to do so, the developer makes a server-side, bare clone of the source repository:
```
$ ssh user@git.cci.emory.edu
# Now on git.cci.emory.edu
$ cd /opt/git/user
# Assuming source repo is in upstream
$ git clone --bare /opt/git/aiw/project.git
$ exit
```
This will create a bare clone of the source repository in the developer's personal repo directory. Now, the developer can clone this new repo as origin:
```
# Back on user's local machine
$ git clone https://github.com/eurekaclinical/project
...
$ cd project
$ git remote add origin https://github.com/user/project.git
$ git remote -v
origin    https://github.com/user/project.git (fetch)
origin    https://github.com/user/project.git (push)
```
Finally, the developer can add the upstream remote, or any others:
```
$ git remote add upstream https://github.com/eurekaclinical/project.git
$ git remote -v
origin    user@git.cci.emory.edu:/opt/git/user/project.git (fetch)
origin    user@git.cci.emory.edu:/opt/git/user/project.git (push)
upstream    user@git.cci.emory.edu:/opt/git/aiw/project.git (fetch)
upstream    user@git.cci.emory.edu:/opt/git/aiw/project.git (push)
```
Then, push the local master branch to upstream as follows:
```
$ git push -v --tags --set-upstream upstream refs/heads/master:refs/heads/master
```
Now that you have an upstream master branch, create a tracking branch to make using it easier:
```
$ git branch --track upstream-master upstream/master
```
Now, you can push to upstream/master from upstream-master with:
```
git push upstream upstream-master:master
```

# Creating a new Git repository
The process for creating a new git repo differs depending on whether it will be a shared repo or an individual repo. For individual repos, find your user directory on git.cci.emory.edu in /opt/git, and initialize a bare git repository:
```
# From local machine
$ ssh user@git.cci.emory.edu
# Now on git.cci, switch to user git directory
$ cd /opt/git/user
# Initialize a bare git repo
$ git init --bare project.git
# Make sure to change the group to aiw!
$ chgrp -R aiw project.git
# Verify that the permissions are set correctly: group has read-only permissions
$ ls -ld project.git
drwxr-xr-x. 7 user aiw 4096 Dec  9 16:23 project.git
```
Creating a shared, upstream repo is similar, but it is done in the aiw directory, and git must be told that the repo will be a shared one:
```
# On git.cci, go to aiw repo directory
$ cd /opt/git/aiw
# Initialize a bare, shared git repository
$ git init --bare --shared=group project.git
# Verify the permissions are set correctly: group has full permissions
$ ls -l
drwxrwsr-x. 7 user aiw 4096 Dec  9 17:20 test.git
```
In either case, you can now add the repository as a remote from your local machine, and then perform the initial push to it:
```
# On local machine
$ cd /path/to/local/project
$ git remote add origin user@git.cci.emory.edu:/opt/git/user/project.git
$ git push origin --all
$ git push origin --tags
```