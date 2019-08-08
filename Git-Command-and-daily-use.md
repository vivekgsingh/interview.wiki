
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