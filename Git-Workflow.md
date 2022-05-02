**Purpose**: Outline the current iteration of our git workflow.

## Overview

Our git workflow is evolving as our team and processes change, so this will always be a living document. This captures the current workflow as of May 2022. 

## Branching Process

- Create feature branches from `develop` -- this is our default branch in both the Sage and Rage monorepos
- Prefix feature branches such as `feature/{name}` where `{name}` is what you're working on:
  - Example: `feature/haus-price-component`
  - Try to scope feature branches to a single issue/feature as much as possible
- Prefix fix branches with `fix/{name}` where `{name}` is what is being fixed
- When working, try to keep your branch as up to date as possible by either:
  - Pull down `develop` when there are changes and `rebase` into your branch, fixing merges as they come up
  - Merge `develop` into your branch to keep it up to date
  - Check out this explanation for the difference: [Atlassian Git tutorials: Merging vs. Rebasing](https://www.atlassian.com/git/tutorials/merging-vs-rebasing#:~:text=Merging%20is%20a%20safe%20option,onto%20the%20tip%20of%20main%20.)

## Commits 

We don't have any set styleguide in place for commit messages, but we try to keep our commit messages descriptive and informative. We don't require any squashing prior to PR, but this is something that can help keep commit history cleaner.

- Try to keep your commits descriptive and informational while writing them when possible
- Optional: Squash your commits prior to PR
  - This is a solid writeup if you're interested: ([Squash Commits into One](https://www.internalpointers.com/post/squash-commits-into-one-git)) 
- If you need to edit a `git commit`, you can use `git commit --amend` to rewrite with another message
  - Check out this explanation: [Atlassian Git tutorials: git amend](https://www.atlassian.com/git/tutorials/rewriting-history)

## Pull Requests

- Generally, try to keep pull requests as small as possible. This helps with review and legibility
- When ready to make a PR, fill out the PR template and **please link the issue closed by the PR**
- Keeping your feature branch up to date and having clean, descriptive commits will help with review and legibility

## Review

For an overview of our review process, check out [our Wiki page on our Review process](https://github.com/HausDAO/daohaus-monorepo/wiki/Review).



