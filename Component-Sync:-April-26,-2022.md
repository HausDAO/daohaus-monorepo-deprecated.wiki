## Updates Summary

- Button colors have been updated to use the new system color palette
- Connect Wallet has been refactored to use the pattern library components
- Adrienne refactored the Summoner App form to allow for us to build out things that are immediately useful and simplify the process
- Components added to the Storybook

## Summoner Changes

- Aiming to simplify the UI
- Removed the accordion and can add it back in later if we decide it'll improve the UX
- Modeling to current hard mode:
    - Drop in all addresses into the Textarea
- Design currently in between state of easy and hard mode, so aiming to streamline the user stories for our audience
- Christina is working on copy updates and proofreading for the Tooltip content
    - Possibly doing A/B testing on the language

## Questions

- When we release the Summoner it's likely not going to be exciting for people, so do we want to brand it as "community developer edition" and mention that the "user facing edition" is coming soon
    - This is the hard mode, with more coming
    - If this is our first release for v3 we'll want to frame like this to get away from some of the potential criticism about this being less feature-rich than v2
    - What needs to be included in our release as far as "ribbon cutting" goes?
- Global Banner 
    - Can also lead into a molecule for the component library
    - How do we want to persist these? How are we adding them?

## Storybook Review/Walkthrough

- Structural change -- components are being bundled together 
    - Form atoms are grouped inside a Form directory in Atoms
- Walkthrough of the theme support, docs, and the Storybook structure

## Notes

- Adrienne pulling in from the pattern library Figma

## Next Steps

- Jord is finishing up https://github.com/HausDAO/daohaus-monorepo/issues/96 (updating the styles) and put into a PR