# Github
## Create feature branch
For every feature we implement we need to create a new branch. A feature is not a high level view or complete concept, but rather small sized changes that add a specific functionality. 

In our project a branch can be to implement the discriminator, the generator, gail library classes for agents and runners, a new test example script or the integration of the dataset. 

Please try to keep the changes within a branch as small as possible, but as big enough so that the code is a self contained feature that can be added to the master and adds a finished functionality.

### Commands

```
# Switch to the master branch (You can also use any other branch if you want)
git checkout master

# Copies all remote changes into your local repository
git pull

# Creates a new branch (Currently only on your machine)
git checkout -b <new-branch-name>

# Tries to push the branch to the server (Will always fail; See below)
git push
```
The `git push` command produces an error message in which the whole command to push a new branch is specified. 
I find it more convenient to just do `git push` and then copy and paste the command from the message, but you can also directly do
```
git push --set-upstream origin <new-branch-name>
``` 

## Commit changes
Whenever you have added changes to your branch you can create commits that act as save points. The commits display a history of your work which documents what you have done. Additionally a commit has a message specified which shows up in the history. This message should describe what you have done from a high level perspective, not from a code perspective. A good commit message is for example: _Added part XY for feature Z_.

The commits are stored on your local machine until you push them. They don't need to be pushed to the server directly, but there can be made multiple commits locally and then, when you finish your work for the day, you can push all commits to the server.

Nonetheless it is best to push as often as possible as the code on the server can never be lost and all other group members can see your changes.

### Commands
```
# Switch to the bark-ml root directory
cd <bark-ml-root-directory>

# Adds all files that are not in the .gitignore to the current staging
git add .
``` 
Now you have all your changes added to the staging. Git will then add everything to your next commit. You can view which files are currently added with `git status`.

To then create a commit with all the changes call one of the following:  
```
# Creates a new commit and opens your default editor to write a commit message
git commit

# Creates a new commit without an editor but directly sets the commit message
git commit -m "<commit message>"
``` 



***

# Workflow
