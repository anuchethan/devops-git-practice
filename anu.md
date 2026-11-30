
# GIT COMMANDS REFERENCE – DAYS 22–25

## 1. Setup and Configuration
git --version
git config --global user.name "Anu"
git config --global user.email "email@example.com"
git config --list
git init
git clone URL

## 2. Basic Workflow
git status
git add file.txt
git add .
git commit -m "message"
git log
git log --oneline
git diff
git diff --staged

## 3. Branching
git branch
git branch feature1
git checkout feature1
git checkout -b feature1
git switch main
git switch -c feature1
git branch -d feature1
git branch -M main

## 4. Remote
git remote -v
git remote add origin URL
git remote set-url origin URL
git remote remove origin
git push origin main
git push -u origin main
git pull origin main
git fetch origin
git clone URL

## 5. Merge and Rebase
git merge feature1
git merge --abort
git rebase main
git rebase --abort
git rebase --continue

## 6. Stash
git stash
git stash push -u
git stash list
git stash pop
git stash apply
git stash drop
git stash clear

## 7. Cherry-pick
git cherry-pick COMMIT_ID
git cherry-pick --continue
git cherry-pick --abort

## 8. Reset
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1

## 9. Revert and Recovery
git revert COMMIT_ID
git reflog

## 10. GitHub Collaboration
Fork a repository using GitHub.
Create a feature branch.
Push your feature branch.
Create a Pull Request.
Review code.
Merge Pull Request.

