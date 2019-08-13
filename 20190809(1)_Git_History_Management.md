# Aim
Find a way to get logs and commit history.
## Git History Management
### Reference
https://www.runoob.com/git/git-commit-history.html
### Notes
`git log` can show us the entire log of git.  
`git log -oneline` can show us the outline of log.  
`git log --reverse --oneline` can show us the outline of log from the end to the opening.  
`git log --author=$GIT_USER_NAME --oneline -5` can show the log of user you assigned.  
`git log --oneline --before={3.weeks.ago} --after={2010-04-18} --no-merges` This is just an example, and if we want to select log of certain dates or something we should follow this format.  
## Git Tag Management
### Reference
https://www.runoob.com/git/git-tag.html
### Notes
`git tag -a v1.0`   
> *   d5e9fc2 (HEAD -> master) Merge branch 'change_site'  
>|\    
>| * 7774248 (change_site) changed the runoob.php  
>* | c68142b 修改代码  
>|/    
>* c1501a2 removed test.txt、add runoob.php  
>* 3e92c19 add test.txt  
>* 3b58100 第一次版本提交  

`git log --oneline --decorate --graph` can help.  

The aim of using tag is to make search the log/commit version more convenient.  