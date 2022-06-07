## Overview

Application state is a core challenge we investigated when considering the v3 architecture. We spent time evaluating our lessons learned coming out of v2 and its Context-based approach to state management as well as v3's architectural needs. Since v3 is split into several modular apps, we have the opportunity to evaluate state on an app-by-app basis. This allows us the opportunity to make a decision that is driven by the problems that each app is solving, and provides us with the freedom to experiment with approaches.

One of the core decisions we find ourselves facing is whether or not we need to leverage a state management library such as [Redux](https://redux.js.org/) or if we're able to use React hook solutions such as context, state, and reducers. 

we've decided to use a framework/rubric

## Context and Redux

## When to Choose Redux

