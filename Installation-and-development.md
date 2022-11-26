### ❗ Do not upload your local config files ❗ 
Before you start developing, use this commands to tell git that you don't want to update the standard configuration files:
```
git update-index --skip-worktree .\.cproject
git update-index --skip-worktree .\.settings\
```
If you want to undo this, just do:
```
git update-index --no-skip-worktree .\.cproject
git update-index --no-skip-worktree .\.settings\
```