# Aim
Build your own repository from the remote.  
## Get SSH Public Key
### Reference
https://www.runoob.com/w3cnote/view-ssh-public-key.html
### Notes
1. `ssh-keygen -t rsa -C "youremail@example.com"` get your ssh public key;  
2. Get into the directory of where you initialized git;  
3. `cd ~/.ssh` to enter where your ssh keys are placed;  
4. `ll -a` which is the abbreviation of `ls -la`, and you can find several files storing ssh key;  
5. `cat id_rsa.pub` shows the public key.
## Build Remote Repository
### Reference
https://www.runoob.com/git/git-remote-repo.html
### Notes
`git remote add $NAME [url]` add a remote repository.  
Then open www.github.com in browser and add your ssh public key into the ssh key settings of github.  
`git remote` check up your remote repositories.  
There will have some questions if your ssh pubic key have some problems. For example, if you have problems when you adding ssh public keys into github, you won't create or enter a remote repository successfully.  
I once couldn't create a new ssh key because of the wrong format I submitted. After I made a difference, there's no trouble left.  
`git fetch $REMOTE_REPO_NAME` help to get remote repository down.   
`git merge $REMOTE_REPO_NAME/$LOCAL_REPO_NAME` help to merge the remote and the local together.  
If we had do some operations to files no matter in the local or in the remote, we can use the former two instructions.  
For example, if we change the content of README.md, we can find changes of it.  
And the way to remove or create a remote repository is similar to create local repository.  
`git remote add $REPO_NAME [url]`  
`git remote rm $REPO_NAME`