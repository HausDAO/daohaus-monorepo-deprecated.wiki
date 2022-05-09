## Agenda

### [Robot Apartments](https://github.com/orgs/HausDAO/projects/4/views/2)

#### [daohaus-app](https://github.com/HausDAO/daohaus-app/)

- [Pulse](https://github.com/HausDAO/daohaus-app/pulse)

<img width="928" alt="daohaus-app" src="https://user-images.githubusercontent.com/522182/167445194-8399bd3b-9197-4564-8818-6c2ca418a049.png">

##### Last Week

- 1 Issue Open
- 0 Issues Closed

##### Total

- 14 Issues in Pipeline 

Are there any high priority bugs that need to be squashed this week?

#### [daohaus-website](https://github.com/HausDAO/daohaus-website)

- [Pulse](https://github.com/HausDAO/daohaus-website/pulse)

<img width="928" alt="daohaus-website" src="https://user-images.githubusercontent.com/522182/167446301-ab485299-6b6d-44b8-b61e-4b625100ad58.png">

### [Invisible Suburbs](https://github.com/orgs/HausDAO/projects/3/views/3)

#### Done

<img width="222" alt="invisible-suburbs-done" src="https://user-images.githubusercontent.com/522182/167446562-3600bc35-8d45-4e0d-8dcd-edeb8491e2ad.png">

##### Last Week

<img width="239" alt="invisible-suburbs-last" src="https://user-images.githubusercontent.com/522182/166258544-1724c6e1-95c1-45fd-bdaf-7b5791c4f183.png">

#### [`daohaus-monorepo`](https://github.com/HausDAO/daohaus-monorepo/)

- [Pulse](https://github.com/HausDAO/daohaus-monorepo/pulse)

<img width="927" alt="daohaus-monorepo-insights" src="https://user-images.githubusercontent.com/522182/167446797-cb5a3ec6-7044-4cbc-9499-2d898ebdae50.png">

#### [`daohaus-rage`](https://github.com/HausDAO/daohaus-rage/)

- [Pulse](https://github.com/HausDAO/daohaus-rage/pulse)

<img width="927" alt="daohaus-rage-insights" src="https://user-images.githubusercontent.com/522182/167446908-c964eb58-3c4e-4bf0-b9ed-bdbe916f7822.png">

### Priorities for This Week

- Ship [`daohaus-connect`](https://github.com/orgs/HausDAO/projects/3/views/3?filterQuery=label%3A%22daohaus-connect%22)
- Continue building [`haus-components`](https://github.com/orgs/HausDAO/projects/3/views/3?filterQuery=label%3A%22daohaus-connect%22+label%3A%22haus-components%22)
- Clear the board

#### Design

- [hub](https://github.com/orgs/HausDAO/projects/3/views/3?filterQuery=label%3Ahub)

#### Specification

- [summoner](https://github.com/orgs/HausDAO/projects/3/views/3?filterQuery=summoner+label%3Asummoner)

#### Development

- [`daohaus-connect`](https://github.com/orgs/HausDAO/projects/3/views/3?filterQuery=label%3A%22daohaus-connect%22)
- [`haus-components`](https://github.com/orgs/HausDAO/projects/3/views/3?filterQuery=label%3A%22daohaus-connect%22+label%3A%22haus-components%22)
- [contracts](https://github.com/orgs/HausDAO/projects/3/views/3?filterQuery=label%3Acontracts)
- [blocked](https://github.com/orgs/HausDAO/projects/3/views/3?filterQuery=label%3Ahub+label%3Ablocked)

### Thoughts

- A lot of work-in-progress
- Do not assign the issue to yourself until you pull it in and are actively working on it

### Notes

#### Robot Apartments

- Lit Protocol Integration: 
    - Blocked -- Keating has reached out to Lit but hasn't heard back yet and is going to follow up
- Website:
    - Documentation is ongoing

#### Invisible Suburbs

- 10 issues closed out last week and 7 merged PRs
- 15 issues added
- **DAOhaus Connect** and **Hub**
    - Having issue with Ceramic, but Sam and Keating have figured a way to move forward with Hub development without needing to fully resolve the Jest issues
    - For Connect there are functions to get ENS domains but we'll have to add the Ceramic functionality after this is resolved
    - Create new issue for what can't be resolved (Jest)
    - Goal is to ship the DAOhaus Connect Alpha feature package this week

#### Design

- Summoner
    - Color explorations for Summoner
        - Close to final options
        - Will be sharing the colors in a poll for folks to see
    - Sam and JP doing fully detailed feature speccing for the user stories and scenarios
- Hub
    - Iterations based on feedback from last week's sync
        - After this, will be ready for detailed Figma specs and component library work
    - Exploration with `react-table` this week

#### Contracts

- PRs have been merged into the main branch but Bill has another branch with cleanup that needs to be detangled and merged into `baal-zodiac`
    - Still have some conflicts to resolve in Bill's branch (Can't get tests to run)
    - May be worth deploying to Rinkeby to make sure it's not too big
    - Contains `Events` that'll likely need subgraph updates

#### Uberhaus

- Uberhaus flow has changed, so will need updates around removal of the *Allies* page in v2
    - Let's remove it!
- May need to get some dedicated time to get some updates
    - Updates may be able to be made as a separate onboarding app
    - Basically the Yeeter with a few more options
    - May use v2 components or a RaidGuild design
    - Jam session this week to spec about deprecating things in v2 and start speccing this out

#### Hydra

- MCV
- Willing to pay for audit
- Need 1-off UI

### ToDo

- [x] Share notes in Magesmiths
- [x] Create Ceramic/Jest issue
- [ ] Create component naming issue
- [ ] Ensure that the Hub specs are updated and see what can be pulled out into the component library as molecules
- [ ] Create `react-table` exploration issue
- [ ] v2: Card to remove the *Allies* page due to UberHaus updates
- [ ] Schedule time to deprecate/spec out onboarding app for the v2 based on UberHaus updates
