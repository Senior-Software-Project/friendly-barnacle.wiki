Back to [Contents Table](https://github.com/Senior-Software-Project/friendly-barnacle/wiki)

## How To:
#### 1. Update your local and remote branch with latest commits from main.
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
#### 2. DevOps
&nbsp;2.1 Maintain and update the node/Expo environment:
- `npm install`
&nbsp;2.2  Check enforced code style:
&nbsp;&nbsp;2.2.1 List styling errors:
- 'npx eslint . --ext .js,.jsx,.ts,.tsx`
&nbsp;&nbsp;2.2.2 Fix styling errors with eslint. Lists remaining errors you need to fix manually:
- `npx eslint --fix . --ext .js,.jsx,.ts,.tsx`