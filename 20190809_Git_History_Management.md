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