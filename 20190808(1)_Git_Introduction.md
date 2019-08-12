# Aim 
Get information about git, and do our best to use it properly.
## Brief Introduction of Git
### Reference
https://www.runoob.com/git/git-tutorial.html
### Note
Git differs from SVP, but the latter one I don't know well either, so I didn't get much from this page.
## Git Install Setup
### Reference
https://www.runoob.com/git/git-install-setup.html
### Notes
Way 1:(CentOS yum install)  
First, we need install some packages which are needed to be installed for the later installation of git.  
`yum install curl-devel expat-devel gettext-devel openssl-devel zlib-devel`  
Second, install git.  
`yum -y install git-core`  
Third, check the version of git.  
`git --version`  
Way 2:(Source code install)  
The latest source code package can be download at this website:https://git-scm.com/download  
We need to download these packages needed by git as well.  
Then unzip the download package of git.  
`tar -zxf git-1.7.2.2.tar.gz`//the version is the latest one, it can't be 1.7.2.2 already,maybe 1.8.0.0 or something else  
`cd git-1.7.2.2`//the version number must be changed into yours as well  
`make prefix=/usr/local all`  
`sudo make prefix=/usr/local install`//if you did the last line as root-group user, you can neglect this line.  
## Configuration
### Reference
https://www.runoob.com/git/git-install-setup.html
### Notes
We can change messages in the configuration file. However I can't find these configuration files in my directories. One explanation is I didn't have a repository.  
`git config --global user.name "$USER_NAME"`  
`git config --global user.email $USER_EMAIL`  
If you want to change the default text editor, vi/vim, into other editors, for example, emacs, you can use the code behind.  
`git config --global core.editor emacs`(Though there's no need for me to do so)  
And there's a method to check the differences.  
`git config --global merge.tool vimdiff`  
We can check up these configurations from codes:  
`git config --list`  