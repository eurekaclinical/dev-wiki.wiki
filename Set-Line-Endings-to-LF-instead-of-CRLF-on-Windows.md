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

# Setting IDE (Eclipse) properties for Windows/Unix new line formatting

Set file encoding to UTF-8 and line-endings for new files to Unix, so that text files are saved in a format that is not specific to the Windows OS and most easily shared across heterogeneous developer desktops:
```
Navigate to the Workspace preferences (General:Workspace)
Change the Text File Encoding to UTF-8
Change the New Text File Line Delimiter to Other and choose Unix from the pick-list
```
Source: [Eclipse and Windows newlines](https://stackoverflow.com/questions/1886185/eclipse-and-windows-newlines)