We rage to build the machine!

Then Sage to dial it in...

## Modes

- [Rage](https://github.com/HausDAO/daohaus-monorepo/wiki/Rage)
- [Sage](https://github.com/HausDAO/daohaus-monorepo/wiki/Sage)

## Workflow

Our initial approach is oriented around the [Invisible Suburbs GitHub Project](https://github.com/orgs/HausDAO/projects/3/views/1) Kanban view and the associated issues that can be created/connected to repos in our DAOhaus GitHub organization.

We intend to start with this approach and refine and iterate and see if we experience any pain points that a more involved tool such as Linear can solve. We want to meet folks where they're used to working and limit the amount of friction as we're setting up new processes.

<img width="1263" alt="workflow-screenshot" src="https://user-images.githubusercontent.com/522182/157773449-96dc4d18-9426-4b6c-8254-144c229162a2.png">

- Backlog
- Design
- [Specification](https://github.com/HausDAO/daohaus-monorepo/wiki/Specification)
- [Development](https://github.com/HausDAO/daohaus-monorepo/wiki/Development)
- [Review](https://github.com/HausDAO/daohaus-monorepo/wiki/Review)
- Testing
- Done

For developer focused information about our git processes, check out the [Git Workflow](https://github.com/HausDAO/daohaus-monorepo/wiki/Git-Workflow) docs page.

### Backlog

#### Purpose

- Issues start here and detail is gradually added as it's available
- These can be bugs, feature requests, general ideas, etc.

#### Progression

- Moves when it's decided that the team should work on these
    - If design is already available (or it doesn't need design) -> **Spec**
    - If it needs design and there aren't already design files -> **Design**
        - Not all issues may require design, so some may move into **Spec** right away

<img width="244" alt="image" src="https://user-images.githubusercontent.com/522182/165830271-3077a6bd-c807-4edd-bf76-af832d5d96ae.png">

- Description: Short description of the feature
- Criteria: How will we know it is done?
- Requirements:  (Components, Data)

### Discovery

- User Story
- Considerations

### Design

- Flows
- Mockups
- Specifications

Design has their own processes and workflows, so this is mainly indicators about how to sync up on hand off to Development

#### Purpose

- Issues here require design work such as Figma wireframes
- Examples: UX/UI designs for specific features, UI mockups for specific components
- Design team will largely work within these issues and own the processes around managing this work and handoff
- Design team may have an internal process for estimating and scoping, and would add these estimates to the effort level/issue details

#### Progression

- Once there is a Figma design associated with the issue, this moves into **Spec**
- Design team can decide if they want their work to also move to **In Progress**

### [Specification](https://github.com/HausDAO/daohaus-monorepo/wiki/Specification)

- Scenarios

### [Development](https://github.com/HausDAO/daohaus-monorepo/wiki/Development)

### [Review](https://github.com/HausDAO/daohaus-monorepo/wiki/Review)

### Testing

We can leverage several types of testing. For now, this section will focus on **Manual** testing while we establish other methods.

- Automated
- Manual
- User

#### Inputs

- All PRs from the code changes (on feature branches) merged into our `develop` (or QA) branch
- QA Team (ideally comprised of various stakeholders across DAOhaus) conduct thorough and holistic tests across all impacted apps
  - This step may look different for the SDK, Subgraphs, etc. but we'd still want to test all of the changes instead of individual feature changes
  - Another area we'll want to think about is when we want to move issues to done. We can do it once the initial review happens (such as the feature branch is merged into `develop`) or we can wait until *all* feature changes are merged into prod. This will change over time since right now we're not quite at the feature release stage in prod.

### Done

### ToDo

- [ ] Create descriptions for each column
- [ ] Create definition of done for each column

## Issues

When is a draft converted to issue?

- Titles
- User Stories
- Links to specs
- Links to assets
- BDD Scenarios (Amos)
- [Milestones](https://github.com/HausDAO/daohaus-monorepo/wiki/Milestones)
    - `summoner-alpha`
- Tags

## Resources

- [Kanban](https://www.dropbox.com/s/846m0wp264qmid6/kanban.pdf?dl=0)
- [v3 Project Statuses](https://hackmd.io/j98Ildx4TYK_kN4Gqgmqsg) - WIP for addressing each of the items in the TODO section 