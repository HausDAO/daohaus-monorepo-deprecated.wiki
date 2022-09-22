---
tags: v3, infrastructure, ops, guide
---

# Infrastructure Guide Walkthrough (9/21/22)

- We should keep *consumers* of the guide in mind as we build this out

## Monorepo Setup

Our monorepo is scaffolded with `nx`. The [nx documentation](https://nx.dev/) has a lot of useful content if you're looking for a more general overview. This section contains information for key files and commands that we utilize in our monorepo setup.

### Key nx Monorepo Files

Let's take a look at key files used in the `nx` monorepo setup.

#### `workspace.json`
  - Maps to all of the projects
  - This is how`nx` knows what to reference when we run commands such as `nx run ui:build`
    - The project name coming after `nx rn` needs to be included in this list, and the command after the colon must exist in that project's config!
  - Referenced in each project's`tsconfig` as well
  - When generating a new app or library using our generators these are updated

#### `nx.json`
  - Global configuration for `nx`
  - Don't need to touch this very often, but we did customize the `targetDefaults`:
```json 
 "targetDefaults": {
    "build": {
      "dependsOn": ["^build", "tsc"]
    }
  },
  ```
  - When running `build` this also runs `tsc` so that we include TypeScript checks (`tsc`) since `vite` doesn't do this by default

### Key App and Library Files

Let's dive a step deeper and look at key files in each project (apps and libraries).

#### `project.json`

Each project has a `project.json` generated at the root. This is a similar to the scripts section of a `package.json` file. It defines the commands and what they're executing. This is typically a plugin's executor.

Let's look at an example from the Hub app package:

```json
"targets": {
    "build": {
      "executor": "@nxext/vite:build",
```
- In this example, the Hub`build` command targets the `@nxext/vite:build` plugin's `build` executor and runs that when running `nx run hub-app:build`
  - For a deeper understanding into what's going on behind the scenes, you can go to each plugin's code on GitHub and find the `executors.json` file which define the arguments for the executor
  - These args are where we get the options used in the `project.json

We utilize `dependsOn` and `configurations` in certain project's `project.json`s. Let's take a look at an example from the `ui` library.

```json
  "build": {
      "outputs": ["{options.outputPath}"],
      "executor": "@nrwl/workspace:run-commands",
      "options": {
        "outputPath": "dist/libs/ui",
        "command": "tsc --project libs/ui/tsconfig.lib.json --emitDeclarationOnly --skipLibCheck",
        "color": true
      },
      "dependsOn": [
        {
          "target": "vite-build",
          "projects": "self"
        },
        {
          "target": "build-storybook",
          "projects": "self"
        }
      ]
    },
```
  - `dependsOn`
    - Can stack commands on top of each other 
      - In the example from the `ui` library, in order to run `build`, `vite-build` and `build-storybook` need to run first
      - Any commands listed in the `dependsOn` array need to run successfully *first* before the project's `build` command will run
  - `configurations`
    - We don't currently leverage this much, but this adds a subcommand (in the example, within `storybook`)
    - We use this in the `build-storybook` comamnd in the `project.json` from the `ui` library:

```json
    "build-storybook": {
      "executor": "@nrwl/storybook:build",
      "outputs": ["{options.outputPath}"],
      "inputs": [{ "env": "NODE_ENV" }],
      "options": {
        "uiFramework": "@storybook/react",
        "outputPath": "dist/storybook/ui",
        "config": {
          "configFolder": "libs/ui/.storybook"
        },
        "quiet": false
      },
      "configurations": {
        "ci": {
          "quiet": true
        }
      }
    },
```
 - `nx run ui: build-storybook:ci`
      - Inheret all the config and also overwrite the `quiet` config value in the initial build command
- Can add configurations within each command -- such as subgraph parameters
    - Rinkeby as the key and then the options for the specific blockchain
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