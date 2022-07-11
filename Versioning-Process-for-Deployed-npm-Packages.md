## Overview

Now that several of our `npm` packages are deployed we have to bump the versions in the `package.json` for each impacted package. Each time we make a change that adds or removes anything from the package we have to adjust this before merging into `master` or the publication process will throw an error.

We have a basic process in place that we began using when initially deploying our packages for the 7/1/22 Alpha release. We have plans in place to iterate and improve this process, but we also wanted to document the current approach so that folks know the steps involved and what to be mindful of when making package changes.

## Impacted Packages

This only applies to packages in our `libs` folder that are published to `npm` and not to any of our apps. As of now, these are the affected packages:

- SDK
- Component Library
- Commons
- DAOhaus Connect
- TxBuilder


Each of these is currently published on `npm` (mostly as alpha releases). The current version is contained in each package's `package.json` file. 

## When to Update

- When we merge a feature or fix branch into our `develop` branch (or even directly into `master` in the case of a critical fix) the version needs to be bumped in the affected package's `package.json`.
- Once the version has been updated the package will publish to `npm` when merged into `master`
- Version bumps can be done on a separate PR indicating this

## Example Process

- 1) Feature branch such as `feature/my-new-feature` adding a feature to the SDK is approved and merged into `develop`
  - As this is a change to a published package we need to bump the version in the `package.json`
- 2) New PR is made on `develop` indicating a version increase
- 3) The `develop` branch is merged into `master` which kicks off the `npm` publish script

If the version hasn't been bumped before step #3 the publish will fail, and the build will fail
