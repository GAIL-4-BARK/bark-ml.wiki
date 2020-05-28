# Github
We use Github as it gives us the flexibility to work on the same code simultaneously without interrupting each other. We can collaborate to the project by implementing different features each on our own and then add the finished implementations to our shared master branch.

Additionally we can save our work periodically to prevent data loss and keep it up to date with the original bark-ml repository.

The general Github file status lifecyle is as following:

![Github workflow chart](https://www.ericmichaelstone.com/wp-content/uploads/2009/10/git_file_status_lifecycle.jpg)

Which looks on the command line like:
```
# Pull to get all changes that may be made on the branch from elsewhere
git pull

# Create a new file (This can also be done in VS Code or any other editor)
touch new_file.py            

# Edit the new file (Again in any editor)
vim new_file.py

# Add the file to the staging area
git add new_file.py

# Create a commit (Choose one of the two commands)
git commit new_file.py  // Adds only the new_file.py to the commit
git commit -a           // Adds all files to the commit

# Push the local changes to the server
git push
```

***

## Get the status of your work
At any point you can get the status of your work. This shows you which files are modified, but not yet added to git, the ones already added, how many commits there are to pull or push and many more information.
```
git status
```

## Feature branches
The general workflow is really nice explained in this 
[Github workflow introduction](https://guides.github.com/introduction/flow/). 
The main point is:

![Github work flow](https://github.com/GAIL-4-BARK/bark-ml/blob/best_practice_wiki/docs/images/github_workflow.png)
 
For every feature we implement we need to create a new branch. A feature is not a high level view or complete concept, but rather small sized changes that add a specific functionality. 

In our project a branch can be to implement the discriminator, the generator, gail library classes for agents and runners, a new test example script or the integration of the dataset. 

Please try to keep the changes within a branch as small as possible, but as big enough so that the code is a self contained feature that can be added to the master and adds a finished functionality.

### Commands

```
# Switch to the master branch (You can also use any other branch if you want)
git checkout master

# Copy all remote changes into your local repository
git pull

# Create a new branch (Currently only on your machine)
git checkout -b <new-branch-name>

# Try to push the branch to the server (Will always fail; See below)
git push
```
The `git push` command produces an error message in which the whole command to push a new branch is specified. 
I find it more convenient to just do `git push` and then copy and paste the command from the message, but you can also directly do
```
git push --set-upstream origin <new-branch-name>
``` 

***

## Add and remove files to the staging
### Add files to the staging
Files need to be added for Github to know that it should track them.   
```
git add <filename>  # Adds only the file
git add <folder>    # Adds the folder and all its sub directories
git add .           # Adds all files that were changed in the current directory and all sub directories
```

### Remove files from staging
If you accidentally added a file that you created for example for trying out some code snippets and now want to remove again, as it is no code that we need for the project, you can do:
```
# Tells github to remove the file from the staging (Does not delete the file from disk)
git rm <filename>   

# Completely remove the file (This deletes the file without moving it to trash, be careful)
rm <filename>
```

***

## Commit changes
Whenever you have added changes to your branch you can create commits that act as save points. The commits display a history of your work which documents what you have done. Additionally a commit has a message specified which shows up in the history. This message should describe what you have done from a high level perspective, not from a code perspective. A good commit message is for example: _Added part XY for feature Z_.

The commits are stored on your local machine until you push them. They don't need to be pushed to the server directly, but there can be made multiple commits locally and then, when you finish your work for the day, you can push all commits to the server.

Nonetheless it is best to push as often as possible as the code on the server can never be lost and all other group members can see your changes. But please also don't create a commit for every single line of code, as it extends the history unnecessarily and makes it hard to later on reconstruct the work you have done.

### Commands
```
# Switch to the bark-ml root directory
cd <bark-ml-root-directory>

# Add all files that are not in the .gitignore to the current staging
git add .
``` 
Now you have all your changes added to the staging. Git will then add everything to your next commit. You can view which files are currently added with `git status`.

To then create a commit with all the changes call one of the following:  
```
# Create a new commit and open your default editor to write a commit message
git commit

# Create a new commit without an editor but directly set the commit message
git commit -m "<commit message>"
``` 

***

## Helpful resources
* [Git ready (German)](http://de.gitready.com/)
* [Git ready (English)](http://gitready.com/)

***

# Workflow
