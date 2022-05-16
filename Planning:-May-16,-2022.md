## Agenda

### v2: [Robot Apartments](https://github.com/orgs/HausDAO/projects/4/views/2)

#### Moloch Token Wrapper

- Wraps around shares to integrate with tools such as Clarity
- Usecase: Tools that support ERC20 but not Moloch shares
- Has been used in Wargames by wrapping the FederationDAO so that Collabland detects the Loot

![new-boost](https://user-images.githubusercontent.com/522182/168634893-44f1ee37-e4e9-4592-8c1c-43a6c2844a87.png)

#### [daohaus-app](https://github.com/HausDAO/daohaus-app/)

- [Pulse](https://github.com/HausDAO/daohaus-app/pulse)

<img width="921" alt="daohaus-app" src="https://user-images.githubusercontent.com/522182/168616774-560ffff2-6fe4-46cb-862e-c5095c8951aa.png">

##### Last Week

- 11 New Issues
- 5 Issues Closed

##### Total

- 28 Open Issues

Are there any high priority bugs that need to be squashed this week?

- Ceramic node we're using is no longer working so we may need to deploy our own node -- we may want to spin up our own node for this
- Switch to new endpoint so that we're functional today

### Other

#### Poster UX Review

- Still in triage, but looking for interested folks on this
- Lower priority than bug triage but could be good first issue for new devs

#### [daohaus-website](https://github.com/HausDAO/daohaus-website)

- [Pulse](https://github.com/HausDAO/daohaus-website/pulse)

<img width="921" alt="daohaus-website" src="https://user-images.githubusercontent.com/522182/168617430-b94d49d3-7943-433b-a5ea-de871041b2e3.png">

##### Last Week

- 1 New Issue
- 1 Issue Closed

##### Total

- 6 Open Issues

### v3: [Invisible Suburbs](https://github.com/orgs/HausDAO/projects/3/views/3)

#### Done

<img width="212" alt="invisible-suburbs-done" src="https://user-images.githubusercontent.com/522182/168618395-c4dd373b-48bb-4edf-beab-ccf8e0479850.png">

<img width="222" alt="invisible-suburbs-last" src="https://user-images.githubusercontent.com/522182/167446562-3600bc35-8d45-4e0d-8dcd-edeb8491e2ad.png">

#### [`daohaus-monorepo`](https://github.com/HausDAO/daohaus-monorepo/)

- [Pulse](https://github.com/HausDAO/daohaus-monorepo/pulse)

<img width="919" alt="daohaus-monorepo-insights" src="https://user-images.githubusercontent.com/522182/168618642-e3015a1a-a322-4f7c-9449-e0dc6669ee59.png">

#### [`daohaus-rage`](https://github.com/HausDAO/daohaus-rage/)

- [Pulse](https://github.com/HausDAO/daohaus-rage/pulse)

<img width="919" alt="daohaus-rage-insights" src="https://user-images.githubusercontent.com/522182/168618847-0d5eebd5-1cb8-4a11-a1d1-bc4bce55707e.png">

#### [Review](https://github.com/orgs/HausDAO/projects/3/views/3)

- In good shape
- [Create DAOs Table Component](https://github.com/HausDAO/daohaus-monorepo/issues/107) needs to be merged

#### Development

##### [`daohaus-connect`](https://github.com/orgs/HausDAO/projects/3/views/3?filterQuery=label%3A%22daohaus-connect%22)

- [Create Daohaus Connect Unconnected/Connected States](https://github.com/HausDAO/daohaus-monorepo/issues/120)
- [Wrong Network States](https://github.com/HausDAO/daohaus-monorepo/issues/121) is built but needs integrating into the context
- Can be used as it is to connect, so we can roll it out for testing and also build & refine the atoms in parallel
- PRs coming through soon
- Will be moving into error handling, toasts, and avatars after these
- Have a list of new issues that need to be created
- State spec brainstorming

##### [`hub`](https://github.com/orgs/HausDAO/projects/3/views/3?filterQuery=label%3Ahub)

- Making good progress
- Main UI components implemented
- Design review during component sync
- Sync on ops this Wednesday
- This week focusing on data pipeline (working on handling the aggregated data points)
    - Potentially via Lambdas or a Kubernetes config to do the processing
- Missing toolbar
- Connect to real data with DAOhaus Connect

##### [`haus-components`](https://github.com/orgs/HausDAO/projects/3/views/3?filterQuery=label%3A%22haus-components%22)

- Draft PR from Agnes
- Refactor wrapper
    - Rowdy and Jord synced with question on passing arrays into the wrapper components
- Checkbox is ready to go -- will make a PR without the wrapped version
- Sync on table component 

##### [`contracts`](https://github.com/orgs/HausDAO/projects/3/views/3?filterQuery=label%3Acontracts)

- Delaying audits
- Impact Summoner
- Will require Subgraph updates

##### `blocked`

**[v2](https://github.com/orgs/HausDAO/projects/4/views/2?filterQuery=label%3Ablocked)**

- [Lit Integration Boost](https://github.com/HausDAO/daohaus-app/issues/1774)
- [DAOHaus + Harmony One Integration](https://github.com/HausDAO/daohaus-app/pull/1433)

**[v3](https://github.com/orgs/HausDAO/projects/3/views/3?filterQuery=label%3A%22blocked%22)**

- None

#### Specification

- Working on getting aligned on Summoner details
    - Will require outputs from this week's Ops sync
- Detailed issues for Summoner Alpha this week
- Reviewing component library tickets to ensure consistency

#### Design

- Implementing global styles into the Pattern Library
- Finalizing Hub designs and different states
- [Transaction Pending UX/U](https://github.com/HausDAO/daohaus-monorepo/issues/17)

- Summoner refinements
- Discovery work being done for the Proposals for Core UI
- Hub Alpha sync in design meeting
    - Going through all of the different states that were identified in the initial user stories sync
- Working on the global styles and UI 
    - Global banners, notifications, etc.
    - General layout
- What do we want to do for spinners for loading states?
    - Spinners? Skeletons?
    - Skeletons are useful when there is a data shape, but we'll still want to leverage spinners when we don't know what the data shape is / when an entire page is loading

#### Discovery

- Working on prototypes around proposals

### Priorities for This Week

- Getting close with [`daohaus-connect`](https://github.com/orgs/HausDAO/projects/3/views/3?filterQuery=label%3A%22daohaus-connect%22)
- Continue building [`hub`](https://github.com/orgs/HausDAO/projects/3/views/3?filterQuery=label%3Ahub), sync with design, extract components
- Finish some [`haus-components`](https://github.com/orgs/HausDAO/projects/3/views/3?filterQuery=label%3A%22haus-components%22)
- Resolve merge issues with [`contracts`](https://github.com/orgs/HausDAO/projects/3/views/3?filterQuery=label%3Acontracts)

### Other Projects

- Rangers working on website update
    - Will require some comms around what Magesmiths are up to

### Thoughts

- A lot of distractions
- A lot of progress through the early stages of the design system
- Work together to increase speed
- Dedicate time to refactor and focus on continuous improvement

### Notes

### ToDo

#### This Week

- [ ] Share Planning notes in Magesmiths
- [ ] Share [May 13 Retro](https://miro.com/app/board/uXjVOASC9bk=/?share_link_id=873136296338) notes
- [ ] Create issue to connect Hub to real data with DAOhaus Connect
- [ ] Create issue to refactor wrapper for components
- [ ] Create new daohaus-connect issues from Jord's list

#### Last Week

- [x] Share notes in Magesmiths
- [x] Create Ceramic/Jest issue
- [ ] Create component naming issue
- [ ] Ensure that the Hub specs are updated and see what can be pulled out into the component library as molecules
- [ ] Create `react-table` exploration issue
- [ ] v2: Card to remove the *Allies* page due to UberHaus updates
- [ ] Schedule time to deprecate/spec out onboarding app for the v2 based on UberHaus updates
