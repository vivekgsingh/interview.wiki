
**Create an account**

Create an account on GitHub

**Initialisation**

Fork the 'official' server-side repository interview. This creates your own server-side copy at 

https://github.com/vivekgsingh/interview


Clone the new server-side copy to your local system

git clone https://github.com/username/interview

and move to the created "interview" repository

cd interview

Add Git remote path for the 'official' repository to the local clone

convention:

origin = name of the remote for your forked repository (automatically created when you run git clone)
upstream = name of the remote for the official repository.
create the upstream remote:

git remote add upstream https://github.com/vivekgsingh/interview
Check if the connection with the github works

git remote -v


**Create a new branch**

Before you create a new branch, make sure that:
you are in the master branch (i.e., the checked out branch is master)

git checkout master

the master branch on your local machine is up-to-date with the official master branch

git pull upstream master

Create a new local feature branch and switch to it

git checkout -b feature_branch_name

Notes: -b argument is to switch directly to the created branch

Push the branch on github :

git push origin feature_branch_name

**Notes:**
execute git branch to find out the local branches (the branch marked with an * is the checked out branch).
execute git branch -r to find out the remote branches.