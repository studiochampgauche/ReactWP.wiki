# ReactWP Wiki

Welcome to the ReactWP wiki.

This wiki is meant to document how ReactWP works internally and how to build on top of it.

ReactWP is a hybrid WordPress + React framework where:

- WordPress remains responsible for content, server context, and editorial data
- React powers the runtime application layer, transitions, and templates
- the loader, route system, and asset pipeline work together to support modern interactive frontends

## What this wiki covers

The goal of this wiki is to explain the architecture behind ReactWP in a practical way.

It focuses on:

- how routes are created and updated
- how the loader works
- how transitions are handled
- how route data moves from PHP to REST to React
- how critical assets are declared and displayed

## Current documentation

- [Routes](./ROUTES)  
  Explains how ReactWP resolves, creates, and updates routes across WordPress, REST, and React.

## Suggested reading order

If you are discovering the project, this is a good order to follow:

1. Read the main [README](./README)
2. Read [Routes](./ROUTES)
3. Continue with loader and transition documentation as the wiki expands

## ReactWP at a glance

At a high level, ReactWP works like this:

1. WordPress resolves the first route on the server
2. The theme injects that route into the frontend through `CURRENT_ROUTE`
3. React boots with that initial route
4. `RouteContext` becomes the runtime route source of truth
5. Client-side navigations fetch future routes through REST
6. The loader preloads and displays route-specific critical assets
7. Page transitions coordinate the visual handoff between routes

## Important concepts

Some of the most important concepts in the framework are:

- `CURRENT_ROUTE`  
  The initial route payload injected by PHP at boot time

- `RouteContext`  
  The active route source of truth during runtime

- `CRITICAL_ASSETS`  
  The route-aware map of critical fonts and medias exposed to the frontend

- `Loader`  
  The system that preloads, caches, displays, and reveals critical assets

- `window.loader`  
  A technical runtime state object used to coordinate the loader pipeline

## Notes

This wiki is being built progressively.

The goal is not only to document what ReactWP does, but also to make it easier for other developers to understand how the framework is meant to be extended.
