## Brief Description
- The repo would have three kinds of branches: `master`, `develop`, and feature branches.
- All feature developments would create new a feature branch from `develop`, and then merge the branch back to `develop` via creating a PR (Pull Request).
- At the end of each sprint, 
   1. a PR would be created to merge `develop` to `master`, and 
   2. a version tag would be created in Github.


## Feature Development (Happy Path)

1. Checkout to the `develop` branch locally
   - `git checkout develop`

2. Create a new feature branch from `develop` locally
   - `git checkout -b <your_feature_branch_name>`

3. Do code changes & developments locally

4. Push your feature branch, which consisting of your code changes, to the Github repo.
   - `git push`

5. Create a PR (Pull Request)
   - The PR should describe:
      1. Describe your code changes
      2. Mention/Link the associated Github Issue
      3. Describe testing/validations you have done
      4. Attach any output screenshots, if required

6. Wait for other teammates review your PR and approve it.

7. If approved, merge it! 
   - This would merge your feature branch into `develop`


## Handling Merge Conflicts

1. Checkout to your feature branch.

2. Pull the latest codes from `develop`
   - `git merge origin/develop`

3. Resolve conflicts
   - PS: If you want to abort the merge process, type `git merge --abort`.

4. Stage the conflict files that you have modified.
   - `git add <the_conflict_file>`

5. Continue the merge after you have resolved all conflicts
   - `git commit --continue`

6. If the editor pops up with the merge commit message, save and quit it by typing:
   - `:wq`

7. Push your feature branch back to Github.
   - `git push`

## Reference
- [Gitflow Workflow | Atlassian Git Tutorial](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)