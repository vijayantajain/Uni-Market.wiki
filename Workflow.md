# WORKFLOW

This document describes the development process that we will adapt to develop efficiently **Uni-Market**

## Main Workflow

Following are the steps to add a new feature and merge it to the existing branch

### STEPS

0. Pull
1. New Branch
2. Code
3. Merge
4. Test
5. Pull Request
6. Code Review

### Pull

Before you start coding, make sure your `local/master` is up-to-date with the `origin/master`. Therefore in your master type the following command

> `git pull origin master`
> 

### 1. New Branch

After your `local/master` is up-to-date with `origin/master`, create a new feature branch with the following name style - `your_initials_what_feature` (e.g. - `vj_add_checkout`). Type the following command to create a new branch.

> `git checkout -b <branch_name>`

### 2. Code

On your `feature-branch` write the features. Following the coding conventions listed in the other document.

**After writing your feature also write tests that cover those features (preferably write the tests first and then the code).**

### 3. Merge

While you were working on your feature branch there is a possibility that someone else pushed to the `staging`. Therefore you should then update your `local-staging` with the code in step 1 and then merge it with your branch.

Type the following commands after updating your `local/staging`.

>`(on-your-feature-branch) git merge staging`


### 4. Test

Run tests after merging with the master to make sure that your features are compatible with the existing code base.

In case some tests fail, fix them up with descriptive commit messages.

### 5. Pull Request

Push your branch to the `origin ` using -

> `git push origin <branch_name>`

and create a `pull request`. In the pull request message, use the larger box to describes in bullet points the main features of the branch.

After you create a pull request, `Travis CI` will the additional tests as well. Most likely there won't be any test failing. If there are fix them.


### 6. Code Review

After you create a pull request another developer **must** review your code and provide feedback. Especially about coding and commenting styles.

After the reviewer has given you `+1` in comments, the feature will be merged by the code owner!

## References

For more details use the link below 

[GitHub - jamiebuilds/git-workflow: Git workflow for teams](https://github.com/jamiebuilds/git-workflow)

