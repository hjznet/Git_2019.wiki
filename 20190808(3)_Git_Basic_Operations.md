# Aim 
Do our best to hold the usage of git basic operations.
## Basic Operations
### Reference
https://www.runoob.com/git/git-basic-operations.html
### Notes
First, create a new repository to make the following operations in a small and safe place.  
Second, clone your target repository from github.com(if you are unsatisfied with the cloning speed, you can clone that repository from gitee.com, only if your address is in China.)  
Third, we can do some basic operations now.  
`touch HJZNET.md`  
`git status -s`(1)  
`git add HJZNET.md`  
`git status -s`(2)  
We can see in the terminal that, the operaitions (1) & (2) can lead to two different results, even though they're same to each other in fact.  
Because after doing (1) we added the file to the repository.  
Then we can add something into the empty file HJZNET.md and add it later.  
`git status -s`(3)  
The states shown on the screen are different as well.  
And the instruction `git diff` can show how two files differes from each other.  
The operations above are just aiming to the files, but we should commit the change and the file itself into the repository, here comes to instruction `git commit`.  
If you find faults with your changed file but have already add it, you can `git reset` to avoid it commited along with other files.  
The `git rm` and `git mv` to remove files and rename files are similar to shell, if having some questions with these two instructions, `git --help` can solve the problems.  
## Branches Management
### Reference
https://www.runoob.com/git/git-branch.html
### Notes
First `git branch test` to create a new branch, and then `git checkout test` to change the present branch from master to test.  
Second, so some changes in the present branch then you `git merge test` to commit changes into the branch master.  
`git branch` can help you know branches.  
Other usages about branches can be gotten by `git branch --help`.  