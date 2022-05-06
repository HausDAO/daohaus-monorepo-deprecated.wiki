Review looks different for each category of work being done. As we move toward specific feature work this may change, but for now we'll have different inputs and outputs for each category. Additionally, we'll refine the differences between Rage reviews and Sage reviews.

#### Inputs (Code Changes)

- Pull Request with completed template (be sure to link the connected GitHub issue as well)
  - The PR template is automatically used when making a PR from `develop` -- here's a [link if you want to check it out](https://github.com/HausDAO/daohaus-monorepo/blob/develop/.github/pull_request_template.md)
  - Please be sure to fill out the details, especially linking to the connected issue
- Folks will self-assign to review the PR, and we can determine how many reviewers we would like for Rage and Sage

#### Review Process (Code Changes)

- Reviewer pulls down the specific branch on the PR and runs locally (for example, pull down and run a feature branch such as `feature/component-library-input` and test the following:
  - Does the branch run without errors?
  - Does the branch build locally without errors? (Check each package impacted by the change)
- For Rage, we should aim to check that the Rage experiment covers the areas set out in the Rage Report
- For Sage, we should be taking a deeper look at code quality, scalability, and sustainability
- For any changes involving UI, we'll want to include the Design team either synchronously (in a pair session for larger changes) or asynchronously (via a deployed Storybook or preview branch, if possible)
- If there is need for a larger discussion [create a Discussion thread](https://github.com/HausDAO/daohaus-monorepo/discussions)
  - If a larger concern comes up in Review, we can leverage these discussion threads for a conversation about next steps and what we may want to change to get the PR through Review

**Upon Successful Review** 
- We're not currently moving into Testing, so if the PR passes Review and is *Approved* by *at least 1* reviewer, then the PR can be merged into `develop`
- When merging, add a comment to the PR that references the initial Issue with a message such as "This PR closes #1"
- After doing that the original Issue can be moved to **Done**

#### Inputs (Research and Rage Reports)

- Link to the Rage Report (or Research document) and the GitHub issue
- Clear questions and next steps

#### Outputs (Code Changes)

- Code changes that are reviewed and approved are merged into the `develop` branch (of Rage or Sage) and then the branch is deleted
  - Note: We can decide if we want to squash or not
- Near the end of the Sprint cycle we can do QA and testing across *all* of the changes that we merged in during the Sprint