Back to [Contents Table](https://github.com/Senior-Software-Project/friendly-barnacle/wiki)

## How To:
1. #### Update your local and remote branch with latest commits from main.

   1. Switch to the main branch to keep your local project up to date:
      - `git switch main`
   1. To inform local git repository of changes in remote:
      - `git fetch origin `
   1. Terminal output shows updates to repo branches
      To show commits ahead/behind; fetch may update status message:
      - `git status`
      - `git pull origin main`
      - `git switch {your-branch-name}`
      - `git merge main`
   1. Check for conflicts in output, resolve conflicts mentioned in output.
      To update your remote branch with changes from your local branch, including merges:
      - `git push origin {your-branch-name} `

2. #### DevOps

   1. Maintain and update the node/Expo environment:
      - `npm install`
   1. Check enforced code style:
      1. List styling errors:
         - `npm run checkStyle` or `npx eslint . --ext .js`
      1. Fix styling errors with eslint. Lists remaining errors you need to fix manually:
         - `npm run fixStyle` or `npx eslint --fix . --ext .js`
   1. Check that your branch passes tests.
      1. Generate a basic test report:
         - `npm run testFinal`
      1. Run tests with every change in src files:
         - `npm run test`
       