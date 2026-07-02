#### To view in preview mode, do CTRL + SHIFT + V

### NOTE:
"--" denotes boolean flags in an terminal. A singular - next to a word for example will try to break each letter into their own flags. Ex: -oneline into -o, -n, -e, ... -e. ALSO, a standalone "--" by itself means that everything after it is not an option, allowing you to mention file names with dashes in the start of them for example.

### git init
Creates a .git file in a directory and stores every file modication onward. Without doing ```git init -b <INSERT MAIN BRANCH NAME>```, it would automatically create a branch using a default name based on the local installation of git. For me, it makes a master branch.

### git branch
Prefix command used to perform an action on your current branch.

### ```git branch -m <new branch name>```
In this context, -m is the move/rename flag. It's called move as well, since it refers to a Linux concept in which renaming a file is simply moving its reference path pointer to another.

### ```git add <file name>```
Used to add a file to the staging area, which is to say it is being prepped for commition/version saving. It takes a snapshot/copy of your file and saves it in the staging area. ```git add .``` will save everything in the current directory. Note that this command acts recursively, and that changing a file after staging it will not also stage those latest changes unless you stage them again.

### ```git commit ```
Opens the default text editor and forces you to write a message before committing. Commiting will create a save point/version using the staged files. NOTE: saving a commit in a text editor this way means the very first line must be the title, then the second line is blank, then the 3rd line and below is the description.

### ```git commit -m <message in quotes>```
This commits your stages changes and allows you to enter a message inline. Note that by default, one -m message flag will make the message you pass act as the title. Chaining another -m flag makes the text after that one a more detailed message. All every -m flags are just new paragraphs in the body of the commit.

### ```git log``` and ```git log --oneline```
git log will output your commit history of the branch you are on. The --oneline flag will prune the results, showing the pruned commit hashes and their titles.

### ```git remote add origin <url>```
remote lets git know we are configuring settings for a cloud server location rather than locally. add will register a new link path destination. origin is a nickname for the cloud repo, and it can be named anything. the url represents where the empty github project is hosted.

### ```git push -u origin main```
push tells the computer to upload the local commits to the live Github. -u stands for upstram, and builds a permanent relationhip tracking link between the local and cloud branch. Because of this link, from now on you only have to type git push and it knows where to send it. origin is the nickname mapping to the github url that tells Git where the files will be sent. main tells git which local branch data will be uploaded and this MUST be specified for the very FIRST TIME.