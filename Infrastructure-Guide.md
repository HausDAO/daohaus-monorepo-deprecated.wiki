## Monorepo Setup

- `workspace.json`
    - Maps to all of the projects -- allows `nx` to know what to reference wh en we do something such as `nx run ui:build` -- the name is included here
    - Referenced in the `tsconfig` as well for the library names
  - When generating a new app or library using our generators these are updated
- `nx.json`
  - Global configuration for `nx`
  - Don't need to touch this very often, but we did customize the `targetDefaults` 
    - When running `build` this also runs `tsc` so that we're doing typescript checks since vite doesn't do this by default
- Inside each library/app:
  - `project.json`
    - Similar to the scripts section of a `package.json` -- defines the commands and what they're executing (a plugin's executor)
      - Going to the package GH page you'll see `executors.json` which define the arguments
      - This is where we get the options from -- look at the `args`
    - `dependsOn`
      - Can stack commands on top of each other 
      - "In order to run build, you need to execute vite-build for this package first."
    - `configurations`
      - We don't currently leverage this much, but this adds a subcommand (in the example, within `storybook`)
        - Can add configurations within each command -- such as subgraph parameters
        - Rinkeby as the key and then the options for the specific blockchain
        - `nx run ui: build-storybook:ci`
          - Inheret all the config and also overwrite the `quiet` config value in the initial build command
- We'd want to chain the commands (such as `build`) that are used in our CI flows
- `nx affected:command`
  - If your code has changed relative to the base branch (BASE), then it'll run the connected command for each step
    - Every app/library should have a `lint`, `test`, and `build` command and a build command
      - If the app/library doesn't have a command of the same name, it won't run when `affected` runs -- name must be the same!
  - Test this with the generate commands to make sure that these exist
    - If they're not supported we'd want to fork and customize for DH needs
  - Would be good to enforce at the code level than relying on maintaining docs about it
  - In the docs, reference the `nx` plugin documentation about `affected` -- see what we can leverage from existing docs 
- To improve our CI:
  - We could leverage a tool called 

## Deployments and Services

- Configuring Skynet DNS:
  - Sam went through a tutorial about this
  - Portal is the domain name -- siasky.net -- see what other portal operators exist 
    - Will need another DNS value but this'll be in the DNS configuration docs

## Packaging

- Refer to vite docs for frontend packaging explanations
- Recognize when we're going down a bad rabbithole -- 
  - Indicators would be heavy changes to the vite config
  - Adding a bunch of polyfills to solve problems 
  - Heavy modifications to the `package.json`
- Try to keep as much in the monorepo as possible