# Github
We use Github as it gives us the flexibility to work on the same code simultaneously without interrupting each other. We can collaborate to the project by implementing different features each on our own and then add the finished implementations to our shared master branch.

Additionally we can save our work periodically to prevent data loss and keep it up to date with the original bark-ml repository.

The general workflow is really nice explained in this 
[Github workflow introduction](https://guides.github.com/introduction/flow/). 
The main point is:

![Github work flow](https://github.com/GAIL-4-BARK/bark-ml/blob/best_practice_wiki/docs/images/git/github_workflow.png)

***

## Get the status of your work
At any point you can get the status of your work. This shows you which files are modified, but not yet added to git, the ones already added, how many commits there are to pull or push and many more information.
```
git status
```

## Create a feature branch 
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

You should run the `bazel test //...` command before every push and look at the output if something broke or your code is failing somewhere unexpected.

![Github workflow chart](https://www.ericmichaelstone.com/wp-content/uploads/2009/10/git_file_status_lifecycle.jpg)

### Commands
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

## Create a pull request
A pull request is the place where all your commits, comments and discussions relating to a feature branch reside. Open a new pull request for every branch that you want to be merged into master later.

You open a pull request via [Create a pull request](https://github.com/GAIL-4-BARK/bark-ml/pulls). The procedure is shown below.

Important is to set the assignee to yourself, the reviewer to someone from your team and to set the project to our GAIL 4 BARK project.

![Create a request gif](https://github.com/GAIL-4-BARK/bark-ml/blob/best_practice_wiki/docs/images/git/create_pull_request.gif)

***

## Review and discuss your changes
When your changes are pushed and your pull request is created you should have specified a reviewer. The task of the reviewer is now to open the pull request, check your changes and give you feedback or approve the work.

The first step is to see if all checks are working correct. We should have all tests working at all time and you should have a close look if there is one not working. The CI will give you the stack traces on the failing tests. We only merge to master if all tests work as expected.

Furthermore it is really important that the new implemented code is tested thoroughly. So look through the changed files, see if there are test files for the new changes and give feedback if there are no tests or if they should be extended.

Ask Marcel Bruckner if there are failing checks and you are not sure if they fail on purpose.

![Review process](https://github.com/GAIL-4-BARK/bark-ml/blob/best_practice_wiki/docs/images/git/review_process.gif)

### Rework
When you are finished with the review inform the original creator so that he can start rework.

The tasks now are to open the pull request and look at all the comments left in the code. You then have to open the branch on your local machine, add the feedback of the reviewer to the code and push again. After that inform the reviewer again and start a new review-rework cycle until everything is fine.

![Rework](https://github.com/GAIL-4-BARK/bark-ml/blob/best_practice_wiki/docs/images/git/rework.png)

***

## Run CI tests
Open [Github Actions](https://github.com/GAIL-4-BARK/bark-ml/actions) and see if the CI tests are working. If there are tests that fail, open them and look at the stacktraces. Try to fix the errors on your local machine and run `bazel test //...` to see if the tests now succeed locally. If they do, commit and push again to the server. 

## Merge in master
Our feature branches should always be up to date with the current master. Therefore we merge the master branch into our branches to combine the changes on master with our changes.

This ensures that when we later on merge our branch to master, the differences are as small as possible and that there are in the best case no merge conflicts.

We now are at a branch where all changes are commited and pushed to the server.

```
# Switch to master
git checkout master

# Pull the remote changes
git pull 

# Back to your branch
git checkout <your-branch>

# Merge master into your branch
git merge master
```

Hopefully this does not produces error. If it does, github provides a list of files that it could not merge automatically. Open these files in a code editor and  decide which parts to take from master and which from your branch. The erroneous parts look like:
```
<<<<<<< HEAD
This is code from your branch that conflicts with the remote code
=======
This is remote code that wants to be merged into your branch 
>>>>>>> new_branch_to_merge_later
```
Now you have to decide which parts to keep and then just remove the `<<<<<<< HEAD`, `=======`, `>>>>>>>` and unwanted code parts. 

If there are problems where you are not sure which code parts to keep, ask Marcel Bruckner. **Please never hastly delete code that is not from you** unless you are totally sure that it is not needed anymore with your new changes. 

***

## Merge master
If now your implementation of the new feature is finished, the reviewer has no feedback anymore, all tests pass and master is merged into your feature branch, it is finally time to merge the branch into master.

Please ask Marcel Bruckner if you are unsure if you do it correct, he is always happy to help!

If you feel secure with merging, then you do:

![Close pull request](https://github.com/GAIL-4-BARK/bark-ml/blob/best_practice_wiki/docs/images/git/close_pull_request.gif)

***

## Helpful resources
* [git-scm](https://git-scm.com/docs)
* [Git ready (German)](http://de.gitready.com/)
* [Git ready (English)](http://gitready.com/)
* [Atlassian Git Tutorial](https://www.atlassian.com/de/git/tutorials/)

***
