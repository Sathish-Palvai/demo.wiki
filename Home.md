# Welcome to the git wiki!

To delete a delivered file from repository using git.

**### Use git rm:**

1. git rm file1.txt
1. git commit -m "remove file1.txt"

But if you want to remove the file only from the Git repository and not remove it from the filesystem, use:
1. git rm --cached file1.txt
1. git commit -m "remove file1.txt"

And to push changes to remote repo
1. git push origin branch_name  
