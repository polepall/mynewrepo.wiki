### Commands used to install git:
**ubuntu:**
1. sudo apt-get install git
2. mkdir FirstGitCommit
3. echo Hello World>raju.txt
4.  echo dummy > README.md
5. git config --global user.name "polepall"
6. git config --global user.email "polepalli.lakshmipathi@gmail.com"
7. cd FirstGitCommit
8. git init
9. git add *
10. git status
11. git commit -m "Initial Commit"
12. git remote add origin https://github.com/polepall/mynewrepo
13. git push -u origin master 

**How to clone a repository from github**
1. git clone https://github.com/polepall/mynewrepo

** How to modify files in git
1. rm raju.txt
2. echo bye > bye.txt
3. git rm raju.txt
4. git status
5. git add *
6. git commit -m "minor versions"
7. git push origin master

** How to pull data from git hub
git pull https://github.com/polepall/mynewrepo

** How to work with branches
1. git checkout -b dev-branch
2. echo new > newfile1
3. echo new > newfile2
4. git status
5. git add *
6. git commit -m "new dev branch"
7. git push origin dev-branch
8. git checkout master
9. git merge dev-branch
10. git status
11. git push
12. git branch -d dev-branch

