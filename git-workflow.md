We are using git worktree on this project. That means instead of switching between branches locally, we have different folders for main and feature branches. Here are the steps:

### Creating a new branch:
1. Main is up-to-date. 
in main branch:

2. `git pull` in main

3.`git worktree add -b <branch_name> ../<path>`

This creates a new local folder and links it to the main.
In feature branch:
use the standard commands you know already `add, commit -m, push` etc. Using [Conventional Commit format](https://github.com/mbmb-mbmb/MiniRT/wiki/conventional-commits).

### When feature is ready:
if main is ahead `git rebase origin/main`

1. Pull request in github

2. add reviewers



