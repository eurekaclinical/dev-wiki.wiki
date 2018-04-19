1. Open a git bash window, cd to the home directory, type in the command (
This will ensure all future pull and push will set line endings to lf instead of crlf):

```git config --global core.autocrlf false```
  
2. To convert the existing files in each of the repos, open an Ubuntu bash window and ensure dos2unix is installed by running:   
```sudo apt-get install dos2unix```     

3. In the Ubutu bash window, cd to the root of each repo and run the following command to recursively run through the directories and run dos2unix on each of the files: 

```find . -type f -print0 | xargs -0 dos2unix```

4. Once the conversion of crlf to lf is complete, switch back to git bash, cd to the repo dir and run the following to stage the changes: 

```git add . -u```

5. Remove the index and reset it: 
```
rm .git/index
git reset
```
6. Prep the converted files to be committed and pushed to origin:
```
git add –u
git commit –m “changing crlf to lf”
git push origin master
```