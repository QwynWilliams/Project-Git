# project-git

File project information: step by step on creating a new repo. 
1. Cd documents(go to documents)
2. Create document(mkdir "example name")
3.access that new doc (cd "example name")

4.use (PWD) to see if your in the right doc file
5.(echo "# project-git" >> README.md) to add a readme so you can access and make changes
6.(cat README.md) lets you see if the text you added was put into the readme doc created
7.Initialize the git now (git init)

8.(git add .) to add what you just put into the readme file so it can soon be committed
9.(git status) to see if the status turned green and ready for commit
10.(git commit -m "first commit") commits it. The -m "first commit" just a message not needed
11.(git status) run this again to see that their is nothing left to commit
12.(git branch -m main) (figure out why this is needed)

13.(git remote add origin "copy and paste the SSH") so you can connect to the repo in GitHub
14.(git push -u origin main) so that you can add the file readme file to your repo in GitHub
15.(open -e readme.md ) to open the doc file readme you created so that you can add text, etc.
16. Save (press enter in the file. Which is this file this text is being created from) and exit
17. Go back to terminal

18. (Git status) to see status is red because of the new text you added in the doc file readme
19.(git add .)
20. (Git commit -m "descriptive message of what you did") 
21. (Git push) now should show up in the git hub repo


Additional information added from new branch (projectgit): 245582 GNC safe password

22. When you are done taking your new branch and merging the info to the main. You need to go back to the original branch from your terminal. (Git checkout main) and then (get pull) to update your local repository w/ the new info because it's updated on the remote one already.



