# Three Areas of Git

Git has three main areas:

### 1. Working Directory
- Where you create, edit and delete files.
- These are untracked changes.

### 2. Staging Area (Index)
- Where you add files before committing.
- Command: `git add <file-name>`
- Command to add all files: `git add .`

### 3. Repository (.git)
- Where committed files are permanently saved.
- Command: `git commit -m "message"`

### Flow:
Working Directory -> Staging Area -> Repository
`git add` -> `git commit`
