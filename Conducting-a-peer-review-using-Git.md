This document describes the steps needed to ask for, and to perform a peer review on source code for any Eureka! Clinical project.  For this document, we will use the Eureka! Clinical Analytics codebase as an example.

# Requester process
After the code is modified, and works with the latest codebase, submit a pull request to GitHub.  

# Project owner process
The project owner will review the changes online and ask questions through GitHub's commenting mechanism. The reviewer may merge the request or ask for additional changes. 

As the reviewer, if you want to test the changes in the pull request, do the following:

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