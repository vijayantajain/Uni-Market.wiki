# WORKFLOW

This document describes the development process that we will adapt to develop efficiently **Uni-Market**.

## Main Workflow

Following are the steps to add a new feature and merge it to the existing branch.

**NOTE** - We will be using the `dev` as the main branch to which we will `pull`/`push` from/to.

### STEPS

0. Pull
1. New Branch
2. Code
3. Merge
4. Test
5. Pull Request
6. Code Review

### 0. Pull

Before you start coding, make sure your `local/dev` (the `dev` branch at your local machine) branch is up-to-date with the `origin/dev` (`dev` branch at GitHub). Therefore in your `dev` branch type the following command.

> `git pull origin dev`

### 1. New Branch

After your `local/dev` is up-to-date with `origin/dev`, create a new feature branch with the following name convention- `your_initials_what_feature` (e.g. - `vj_add_checkout`). Type the following command to create a new branch.

> `git checkout -b <branch_name>`

This command would create a new branch and simultaneously checkout that branch. It is equivalent to the following two commands

>`git branch <branch_name>`
>`git checkout <branch_name>`

### 2. Code

On your `feature-branch` try to make changes in incremental way rather than a giant commit! It helps with code review. 

**After writing your feature also write tests that cover those features (preferably write the tests first and then the code).**

### 3. Merge

While you were working on your feature branch there is a possibility that someone else pushed to the `dev`. Therefore you should then update your `local/dev` with the code in step 1 and then merge it with your branch.

Type the following commands after updating your `local/dev` while you are in your feature-branch - 

>`(on-your-feature-branch) git merge dev`

### 4. Resolve Conflicts/Test

In case there are conflicts, resolve them and then run tests.

In case some tests fail, fix them up with descriptive commit messages.

### 5. Pull Request

Push your branch to the `origin ` with the same name that you were using on you local machine - 

> `git push origin <branch_name>`

After that create a `pull request` with base as the `dev` branch. In the pull request message, use the larger box to describes in bullet points the main features of the branch.

### 6. Code Review

After you create a pull request request a code review from at least one other member.

To review code, click on the `Files Changed` tab where you can see what has been added and deleted. You can write comments by clicking on `Review Changes` and assign it a label as (accept, request changes, or decline).

Reviewers can review code by clicking on code review section on the right-side 

## References

For more details use the link below 

[GitHub - jamiebuilds/git-workflow: Git workflow for teams](https://github.com/jamiebuilds/git-workflow)

