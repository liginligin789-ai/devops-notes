# Git Commands

| Command | What it does | Example | What I observed |
| --- | --- | --- | --- |
| git config | Set user name and email | git config --global user.name "LIGIN" | My name is saved for all commits |
| git init | Create a new local repo | git init | .git folder created |
| git clone | Copy remote repo to computer | git clone <url> | Full repo downloaded |
| git status | Show working / staged status | git status | Shows modified and untracked files |
| git add | Move file to staging area | git add file.md | File turned green in status |
| git commit | Save staged changes to repo | git commit -m "Add notes" | New commit created in log |
| git log | Show commit history | git log --oneline | Short history shown |
| git diff | Show unstaged changes | git diff | Shows red/green lines |
| git restore | Discard changes / unstage | git restore file.md | Change gone |
| git reset | Undo commits | git reset --soft HEAD~1 | Commit removed but change stayed |
| git remote -v | Show remote URL | git remote -v | Shows origin fetch and push URL |
| git push | Send local commits to GitHub | git push | Commits appeared on GitHub |
