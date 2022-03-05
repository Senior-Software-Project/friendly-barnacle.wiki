Back to [Contents Table](https://github.com/Senior-Software-Project/friendly-barnacle/wiki)

## How To:
#### 1. To update your local and remote branch with latest commits from main.
***
>Switch to the main branch to keep your local project up to date:
- `git switch main`
>To inform local git repository of changes in remote:
- `git fetch origin `
>Terminal output shows updates to repo branches
>To show commits ahead/behind; fetch may update status message:
- `git status`
- `git pull origin main`
- `git switch {your-branch-name}`
- `git merge main`
>Check for conflicts in output, resolve conflicts mentioned in output.
To update your remote branch with changes from your local branch, including merges:
- `git push origin {your-branch-name} `
***