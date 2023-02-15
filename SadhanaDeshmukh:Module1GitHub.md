# GIT
Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency.

Version control software keeps track of every modification to the code in a special kind of database. If a mistake is made, developers can turn back and compare earlier versions of the code to help fix the mistake.

Open source is a term that originally referred to open source software (OSS). Open source software is code that is designed to be publicly accessible. Anyone can see, modify, and distribute the code as they see it right.

# git config
The most basic use case for git config is to invoke it with a configuration name, which will display the set value at that name.
eg. 
```
git config user.email
```
This will give email, if any associated with it.

The git config command can accept arguments to with different level to operate on. The following configuration levels are available:
* --local
* --global
* --system


**--local** : By default, git config will write to a local level if no configuration option is written. Local configuration values are stored in a file that can be found in the repo's .git directory: .git/config

**--global** : Global level configuration is user-specific, meaning it is applied to an operating system user. Global configuration values are stored in a file that is located in a user's home directory. ~ /.gitconfig on unix systems and C:\Users\\.gitconfig on windows

**--system** : System-level configuration is applied across an entire machine. This covers all users on an operating system and all repos. The system level configuration file lives in a gitconfig file off the system root path. On windows this file can be found at C:\Documents and Settings\All Users\Application Data\Git\config.

eg. To set email for current OS : 
```
git config --global user.email "your_email@example.com"
```
### **git config editor - core.editor**

We can set editor for us according to our choice.One of the most common use cases for git config is configuring which editor Git should use.
```
* Atom  
  $ git config --global core.editor "atom --wait"
* emacs   
  $ git config --global core.editor "emacs"
* nano  
  $ git config --global core.editor "nano -w"
* vim  
  $ git config --global core.editor "vim"
* Sublime Text (Mac)   
  $ git config --global core.editor "subl -n -w"
* Using Visual Studio Code as your editor   
  $ git config --global core.editor "code --wait"
* Using Notepad++ as your editor  
  $ git config --global core.editor "'C:/Program Files (x86)/Notepad++/notepad++.exe' -multiInst -notabbar -nosession -noPlugin"
```

### Colors    
eg. git config --global color.ui false
By default, color.ui is set to auto which will apply colors to the immediate terminal output stream. The auto setting will omit color code output if the output stream is redirected to a file or piped to another process.

### Aliases   
Aliases are custom shortcuts that helps us to execute a command frequently. Git provides its own alias system. A common use case for Git aliases is shortening the commit command. This example creates a ci alias for the git commit command. You can then invoke git commit by executing git ci. Aliases can also reference other aliases to create powerful combinations.


# Repository  
* Repositories in contain a collection of files of various different versions of a Project. 
* These files are imported from the repository into the local server of the user for further updating and modifications in the content of the file. 
* A VCS or the (Version Control System)is used to create these versions and store them in a specific place termed a repository. 
* The process of copying the content from an existing Git Repository with the help of various Git Tools is termed cloning. 
* Once the cloning process is done, the user gets the complete repository on his local machine. 
* Git by default assumes the work to be done on the repository is as a user, once the cloning is done. 
* Users can also create a new repository or delete an existing repository.   

Repositories can be divided into two types based on the usage on a server. These are:
* Bare Repositories
* Non-Bare Repositories

**Bare Repositories**: These repositories are used to share the changes that are done by different developers. A user is not allowed to modify this repository or create a new version for this repository based on the modifications done.  

**Non-bare Repositories**: Non-bare repositories are user-friendly and hence allow the user to create new modifications of files and also create new versions for the repositories. The cloning process by default creates a non-bare repository if any parameter is not specified during the clone operation.

We make a directory, a repository by writing 
```
git init
```
![i1](https://user-images.githubusercontent.com/124679059/218956618-71ad01ac-1768-4b4e-bd2a-4918cec2585f.PNG)

# **Commit**
* Adding commits keep track of our progress and changes as we work. 
* Git considers each commit change point or "save point". 
* It is a point in the project you can go back to if you find a bug, or want to make a change. 
* When we commit, we should always include a clear message. 

To commit something first we need to add it to the staging area.
AND to add it to staging area we write 
```
git add FILENAME
```
then we commit
eg. 
```
git commit -m "First release of Hello World!"
```
If we write
```
git commit
```
then it will open our default or set editor and tell us to write a commit message. If we don't then it aborts the commit.

![i2](https://user-images.githubusercontent.com/124679059/218957052-a7025506-dabd-4091-b181-f78d1d90b419.PNG)

# Stages of a file 

Whenever an operation is committed by the user, Git will look only for the files which are present in the working area, and not all the modified files. Only the files which are present in the working area are considered for commit operation. The user of the working tree gets to change the files by modifying existing files and removing or creating files. There are a few stages of a file in the working tree of a repository:

### Untracked:     
In this stage, the Git repository is unable to track the file, which means that the file is never staged nor it is committed.   
### Tracked:     
When the Git repository tracks a file, which means the file is committed but is not staged in the working directory.    
### Staged:       
In this stage, the file is ready to be committed and is placed in the staging area waiting for the next commit.    
### Modified/Dirty:     
When the changes are made to the file i.e. the file is modified but the change is not yet staged.    

![i3](https://user-images.githubusercontent.com/124679059/218957573-52290f98-3d8f-486e-b897-db8ae7479e46.png)

# gitignore
* You can configure Git to ignore files you don't want to check in to GitHub. 
* You can create a .gitignore file in your repository's root directory to tell Git which files and directories to ignore when you make a commit. 
* To share the ignore rules with other users who clone the repository, commit the .**gitignore** file in to your repository.

**The rules for the patterns you can put in the .gitignore file are as follows:**
*Blank lines or lines starting with # are ignored.**
*Standard glob patterns work, and will be applied recursively throughout the entire working tree.**
*You can start patterns with a forward slash (/) to avoid recursivity.**
*You can end patterns with a forward slash (/) to specify a directory.**
*You can negate a pattern by starting it with an exclamation point (!).**


Command to create a .gitignore file
``` 
touch .gitignore
```
AND you can write names of that file there.
  
* If the file you are adding is already checked in, you will first need to untrack the file by using the command:  
```
git rm --cached FILENAME
```

# Diffing
* Diffing is a function that takes two input data sets and outputs the changes between them. 
* git diff is a multi-use Git command that when executed runs a diff function on Git data sources.
* These data sources can be commits, branches, files and more. 
* It helps us to find out the difference between staging and commit area. 

If we have updated a file and we are using command as **git diff** then it will give us the exact record what is changed and you can see something like this- 
--- a/diff_test.txt
+++ b/diff_test.txt
Here changes from a/diff_test.txt are marked with a --- and the changes from b/diff_test.txt are marked with the +++ symbol. Because b/diff_test.txt are added or updated with some content

![i4](https://user-images.githubusercontent.com/124679059/218961795-885d8b17-b824-421f-aea7-4a6b082aca08.PNG)

# Branch
A branch represents an independent line of development. Branches serve as an abstraction for the edit/stage/commit process. You can think of them as a way to request a brand new working directory, staging area, and project history. New commits are recorded in the history for the current branch, which results in a fork in the history of the project.
The git branch command lets you create, list, rename, and delete branches. It doesn’t let you switch between branches or put a forked history back together again. For this reason, git branch is tightly integrated with the git checkout and git merge commands.
It's important to understand that branches are just pointers to commits. When you create a branch, all Git needs to do is create a new pointer, it doesn’t change the repository in any other way. If you start with a repository that looks like this:

![image](https://user-images.githubusercontent.com/122849716/212863107-7a0eaf1c-bbdd-4bd5-b805-2e95e62c7e81.png)      
Then, you create a branch using the following command: **git branch crazy-experiment**       
The repository history remains unchanged. All you get is a new pointer to the current commit:                 

![image](https://user-images.githubusercontent.com/122849716/212863513-227e3464-47b2-47f9-8a86-29b5c1db9768.png)         
Note that this only creates the new branch. To start adding commits to it, you need to select it with git checkout, and then use the standard git add and git commit commands. 
The Operations that can be performed on a branch:

**Create Branch**
You can create a new branch with the help of the git branch command. This command will be used as:    
``` 
$ git branch  <branch name> 
```
### List Branch      
You can List all of the available branches in your repository by using the following command.
Either we can use git branch - list or git branch command to list the available branches in the repository.                 
Syntax:    
```
$ git branch --list     
$ git branch  
```
        
### Delete Branch            
You can delete the specified branch. It is a safe operation. In this command, Git prevents you from deleting the branch if it has unmerged changes. Below is the command to do this.              
Syntax:   
``` 
$ git branch -d<branch name>  
```
### Delete a Remote Branch                    
You can delete a remote branch from Git desktop application. Below command is used to delete a remote branch:               
Syntax:    
```         
$ git push origin -delete <branch name>  
```
### Switch Branch            
Git allows you to switch between the branches without making a commit. You can switch between two branches with the git checkout command. To switch between the branches, below command is used:             
Syntax:      
```     
$ git checkout<branch name>   
```
### Switch from master Branch       
You can switch from master to any other branch available on your repository without making any commit.           
Syntax:           
$ git checkout <branch name>    

![i7](https://user-images.githubusercontent.com/124679059/219005954-fa8cbfee-afca-478a-9a7f-ba5bdd0f0cf5.PNG)


# Log command
The records allow us to retrieve the data like commits, figuring out bugs, updates. But, all of this history will be useless if we cannot navigate it. At this point, we need the git log command.
Git log is a utility tool to review and read a history of everything that happens to a repository. Multiple options can be used with a git log to make history more specific.
Generally, the git log is a record of commits. A git log contains the following data:                         
```
$ git log
```
![i8](https://user-images.githubusercontent.com/124679059/219006114-0165c7b8-0f21-4d77-820e-c1e6f0a06dc0.PNG)

We can perform some action like scrolling, jumping, move, and quit on the command line. To scroll on the command line press k for moving up, j for moving down, the spacebar for scrolling down by a full page to scroll up by a page and q to quit from the command line. 

### Git Log Oneline
The oneline option is used to display the output as one commit per line. It also shows the output in brief like the first seven characters of the commit SHA and the commit message. The --oneline condenses each commit to a single line. By default, it displays only the commit ID and the first line of the commit message.                          
```
$ git log --oneline       
```
![i10](https://user-images.githubusercontent.com/124679059/219006534-2fa0a1ca-b72a-4716-9126-dd087da84de1.PNG)

### Git Log Stat   
The log command displays the files that have been modified. It also shows the number of lines and a summary line of the total records that have been updated. Generally, we can say that the stat option is used to display the modified files, The number of lines that have been added or removed, A summary line of the total number of records changed, The lines that have been added or removed.                
```
$ git log --stat  
```
![i1](https://user-images.githubusercontent.com/124679059/218999403-f35b3052-5fd4-4292-a1e8-596cb58a5d77.PNG)


### Git log P or Patch                
The git log patch command displays the files that have been modified. It also shows the location of the added, removed, and updated lines.             
```
$ git log --patch
$ git log -p
```
![i11](https://user-images.githubusercontent.com/124679059/219009798-ea56ab74-3959-43fe-85ec-8e0f66d862cd.PNG)

### Git log graph            
Git log command allows viewing your git log as a graph. To list the commits in the form of a graph, run the git log command with --graph option.          
command - $ git log --graph

![i2](https://user-images.githubusercontent.com/124679059/218999448-3109d949-8243-4e06-bb14-d751faabafad.PNG)

We can filter the commits by various aspects  
```         
**By dates** : $ git log --after="yy-mm-dd"              
**By duration** : git log --after="21 days ago"             
**In between specific time** : $ git log --after="2019-11-01" --before="2019-11-08 "               
**By author name** : $ git log --author="Author name"               
**By commit msg** : $ git log --grep=" Commit message."    
```  

# Reset and Revert            
You can also think of git revert as a tool for undoing committed changes, while git reset HEAD is for undoing uncommitted changes. 
 
### git checkout 
git checkout is used to discard the changes in the working repository.             
```
git checkout <filename>         
```

![i3](https://user-images.githubusercontent.com/124679059/218999664-77faa4b3-99e9-4580-b590-143c0b483a82.PNG)

### git reset
git reset is used when we want to unstage a file and bring our changes back to the working directory. git reset can also be used to remove commits from the local repository.           
```
git reset HEAD <filename>                  
```
![i4](https://user-images.githubusercontent.com/124679059/218999719-18e5caaf-268d-4104-8807-765c4f02c800.PNG)

### git revert 
git revert is used to remove the commits from the remote repository. Since now our changes are in the working directory, let’s add those changes to the staging area and commit them.           
```
git revert <commit id of the commit that needs to be removed>          
```
**NOTE** : Using git revert we can undo any commit , not like git reset where we could just remove “n” recent commits.

![i5](https://user-images.githubusercontent.com/124679059/218999795-7f6719fb-9521-432a-8e06-82c34293b167.PNG)

# Cherry Pick

Cherry picking is the act of picking a commit from a branch and applying it to another. git cherry-pick can be useful for undoing changes. For example, say a commit is accidently made to the wrong branch. You can switch to the correct branch and cherry-pick the commit to where it should belong.
git cherry-pick is a useful tool but not always a best practice. Cherry picking can cause duplicate commits and many scenarios where cherry picking would work, traditional merges are preferred instead. With that said git cherry-pick is a handy tool for a few scenarios...

![i6](https://user-images.githubusercontent.com/124679059/218999902-9d4bf137-5fd3-4b57-bdb3-585341d3f482.PNG)


git cherry pick can also be passed some execution options.             
-**edit**                  
Passing the -edit option will cause git to prompt for a commit message before applying the cherry-pick operation                 
--**no-commit**                 
The --no-commit option will execute the cherry pick but instead of making a new commit it will move the contents of the target commit into the working directory of the current branch.                
--**signoff**                   
The --signoff option will add a 'signoff' signature line to the end of the cherry-pick commit message           
In addition to these helpful options git cherry-pick also accepts a variety of merge strategy options.

# Merge Conflict                
Sometimes multiple developers may try to edit the same content. If Developer A tries to edit code that Developer B is editing a conflict may occur. To alleviate the occurrence of conflicts developers will work in separate isolated branches. The git merge command's primary responsibility is to combine separate branches and resolve any conflicting edits. 
          The most direct way to resolve a merge conflict is to edit the conflicted file. Open the file in your favorite editor. For our example lets simply remove all the conflict dividers.
Resolve it using git commands-
* git status                        
The status command is in frequent use when a working with Git and during a merge it will help identify conflicted files.             
* git log --merge              
Passing the --merge argument to the git log command will produce a log with a list of commits that conflict between the merging branches.               
* git diff               
diff helps find differences between states of a repository/files. This is useful in predicting and preventing merge conflicts.

when conflict arises in a file then we will open it and it will tell us what line is creating conflict and we can select which one to pick.

![image](https://user-images.githubusercontent.com/124679059/219005029-8dcd3f39-866f-45cc-b086-6d3e7b4c0bec.png)

# Git stash
Sometimes you want to switch the branches, but you are working on an incomplete part of your current project. You don't want to make a commit of half-done work. Git stashing allows you to do so. The git stash command enables you to switch branches without committing the current branch. Generally, the stash's meaning is "store something safely in a hidden place." The sense in Git is also the same for stash; Git temporarily saves your data safely without committing.

### Some git stash operation are-                
* Git stash
* Git stash save
* Git stash list
* Git stash apply
* Git stash changes
* Git stash pop
* Git stash drop
* Git stash clear
* Git stash branch                       

![i8](https://user-images.githubusercontent.com/124679059/219000008-8987002a-7582-418a-8b07-a87f189b73b4.PNG)


**Git stash** - To save untracked files temporarily, we can use the git stash command.                          
**Git stash save** - It is used when we want to save it with some message to recognize later.                          
**Git stash list** - Used to see all the saved stashes.                           
**Git stash apply** - you can reapply the changes to your working copy and keep them in your stash.                                         
**Git stash changes/show** - We can track the stashes and their changes. It tells us changes in the file before stash and after stash operation.               
**Git stash pop** - Git allows the user to re-apply the previous commits by using git stash pop command. The popping option removes the changes from stash and applies them to your working file. The git stash pop command is quite similar to git stash apply. The main difference between both of these is this delete the stash from the stack as well.                                                             
**Git stash drop** - The git stash drop command is used to delete a stash from the queue. Generally, it deletes the most recent stash. Once the terminal is closed we cannot even revert it.                                    
**Git stash clear** - It deletes all the stashes at once.                             
**Git stash branch** - If you stashed some work on a particular branch and continue working on that branch. Then, it may create a conflict during merging. So, it is good to stash work on a separate branch.     

# Remote      
* A remote URL is Git's fancy way of saying "the place where your code is stored."
* That URL could be your repository on GitHub, or another user's fork, or even on a completely different server.                          
* The git remote command lets you create, view, and delete connections to other repositories. 
* Remote connections are more like bookmarks rather than direct links into other repositories. 
* Instead of providing real-time access to another repository, they serve as convenient names that can be used to reference a not-so-convenient URL.                                
* The git remote command is essentially an interface for managing a list of remote entries that are stored in the repository's ./.git/config file            

### Adding remote      
```         
$ git remote add origin <url>
```              
here origin is name for url  

### To check remote
```
$ git remote
```
![i1](https://user-images.githubusercontent.com/124679059/219012243-f7101a67-9c58-4218-81e1-d68241e06f4d.PNG)


# Pull & Push

### Pull
The git pull command is used to fetch and download content from a remote repository and immediately update the local repository to match that content. Merging remote upstream changes into your local repository is a common task in Git-based collaboration work flows. 
The git pull command is actually a combination of two other commands, git fetch followed by git merge.    
                   
The syntax of the git pull command is given below:
```
$ git pull <option> [<repository URL><refspec>...]  
```
Options can be -q (quiet), -v (verbose), -e(edit) and more.

**fetch + merge = pull**

**git force pull** is used for overwriting the files.  
```                                 
$ git fetch -all                     
$ git reset -hard <remote>/<branch_name>                        
$ git reset-hard master       
```                      
![i2](https://user-images.githubusercontent.com/124679059/219012950-1e47b366-e6fd-416a-887b-f11d30418558.png)

### Push
The git push command is used to upload local repository content to a remote repository. Pushing is how you transfer commits from your local repository to a remote repo. Moreover, we can say the push updates the remote refs with local refs. Every time you push into the repository, it is updated with some interesting changes that you made.        
```                          
$ git push 
```
![i4](https://user-images.githubusercontent.com/124679059/219014448-c3336e83-a092-4fff-a49f-609bc86e75cc.PNG)

Git push origin master is a special command-line utility that specifies the remote branch and directory. When you have multiple branches and directory, then this command assists you in determining your main branch and repository. git push can be considered and 'upload' command whereas, git fetch and git pull can be thought of as 'download' commands.            
```
$ git push origin master  
```
![i3](https://user-images.githubusercontent.com/124679059/219014590-1c5dfcef-5e6e-4050-813f-4e47d55de646.PNG)

# GitHub & GitLab
### GitHub:   
GitHub is a repository hosting service tool that features collaboration and access control. It is a platform for programmers to fix bugs together and host open-source projects. GitHub is designed for the developers and to help them track their changes into a project through the repository.         
GitHub is not open source.             
It allows users to have unlimited free repository.                 

### GitLab: 
* GitLab is a repository hosting manager tool that is developed by GitLab Inc and is used for the software development process. 
* It provides a variety of management by which we can streamline our collaborative workflow for completing the software development lifecycle. 
* It also allows us to import the repository from Google Code, Bitbucket, etc. 
* It allows users to make public repository.
* GitLab provides the feature of navigation into the repository.

The major difference between GitHub and GitLab is the platform each philosophy presents. 
GitHub has higher availability and is more focused on infrastructure performance, while GitLab is more focused on offering a features-based system with a centralized, integrated platform for web developers.

![i5](https://user-images.githubusercontent.com/124679059/219015564-3334753d-2b87-43af-a542-26163ba2a359.jpg)


# Merge Request
A merge request (also known as pull request) is the request to review newly written code by several colleagues before the code becomes a definitive part of the software. These reviews make sure the code is checked whether it is correct, has been written clearly and meets the agreed standards.            

### creating merge request by running git command - 

**create branch** - 
```
$ git checkout -b my-new-branch
```
**Create, edit, or delete files. The stage and commit them: **
``` 
$ git add .
$ git commit -m "My commit message"                  
```
**push branch** - 
```
$ git push origin my-new-branch
```
whenever we push some files on remote repository in different branches, no issue arises, but when we want to merge these branches to the master or main in local repository, we can do it, but when we push it to the remote repo it will create hurdle. It will not allow us to do so. It will say go to remote create a merge request compare the branches first and then push the content.
 
# Pull request 
* The git pull command is used to retrieve and download content from a remote repository and update the local repository as soon as it has been downloaded. In Git-based collaboration workflows, it is common to merge remote upstream changes into your local repository.
* The Git pull command is used to fetch and merge code changes from the remote repository to the local repository. 
* Git pull is a combination of two commands, Git fetch followed by Git merge.
* Pull request is created when you committed a change in the GitHub project, and you want it to be reviewed by other members. 
* You can commit the changes into a new branch or an existing branch.

To create a pull request -     
                           
![i6](https://user-images.githubusercontent.com/124679059/219024376-c076827a-8778-4057-bfc2-e28bada872ee.png)


# Forking
A fork is a copy of a repository that you manage. Forks let you make changes to a project without affecting the original repository. You can fetch updates from or submit changes to the original repository with pull requests.       
                                          
The main advantage of the Forking Workflow is that contributions can be integrated without the need for everybody to push to a single central repository. Developers push to their own server-side repositories, and only the project maintainer can push to the official repository. This allows the maintainer to accept commits from any developer without giving them write access to the official codebase.

![i7](https://user-images.githubusercontent.com/124679059/219024804-6beffbee-1b57-4241-8225-8261579fe35b.png)

Deleting a fork will not delete the original upstream repository. You can make any changes you want to your fork—add collaborators, rename files, generate GitHub Pages—with no effect on the original. You cannot restore a deleted forked repository.