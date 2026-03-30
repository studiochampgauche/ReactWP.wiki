# Current State

This document describes the current state of ReactWP, what is already solid, what is still evolving, and what expectations are reasonable when using the project today.

## Overview

ReactWP already has a real architecture.

It is not just a theme with React attached to it.

At the same time, it is still evolving and should be understood as an actively shaped framework rather than a fully frozen platform.

The project is already strong in several key areas, especially around:

- route handling
- loader orchestration
- page transitions
- route-aware asset loading
- hybrid WordPress + React behavior

## What already feels solid

The parts that already form a strong foundation include:

- initial route boot through `CURRENT_ROUTE`
- runtime route ownership through `RouteContext`
- client-side route fetching through REST
- route-aware critical asset loading
- a dedicated cache layer for JSON and medias
- a clear separation between preload and display
- customizable loader and page transition animations
- a hybrid SEO model with server-first and client-side behavior

These are not small features.

Together, they already make ReactWP feel more like a framework than a one-off starter.

## What is currently documented

ReactWP now has dedicated docs for:

- routes
- loader
- page transitions
- cache
- assets
- templates

This is an important part of the project's current maturity because it turns internal architecture into something other people can actually follow.

## What is still evolving

Some areas are still clearly in active evolution.

Examples include:

- template conventions and registry growth
- route payload shape decisions as the framework expands
- extension patterns for new route types
- refinement of customization APIs
- documentation breadth and onboarding flow
- long-term project conventions around assets and naming

This does not mean the architecture is unstable.

It means the framework is still choosing which parts should become official patterns.

## Current route model

The current route system already supports:

- posts, pages, and custom post types
- authors
- taxonomy terms

This is a strong base for a hybrid WordPress application layer.

The route pipeline currently includes:

- PHP boot payload generation
- REST payload generation
- route context updates in React
- loader and transition coordination around those route changes

## Current template model

The template model is already functional but still intentionally simple.

At the moment:

- route payloads include `template`
- the React app resolves templates from a manual registry
- the current fallback is `Default`

This keeps the system understandable, even if it is not yet a fully expanded template ecosystem.

## Current loader and transition model

This is one of the strongest parts of ReactWP right now.

The current system already provides:

- route-aware asset preparation
- separate preload and display phases
- image, video, and audio handling
- DOM target replacement
- first-load loader animation
- client-side leave and enter transitions
- customizable GSAP factories for both loader and page transitions

This gives the framework a distinctive application feel.

## Current SEO model

The current SEO model is also a strong part of the architecture.

It already combines:

- server-rendered SEO for first load
- route payload SEO for runtime
- client-side meta updates after navigation

This is one of the clearest examples of ReactWP's hybrid philosophy.

## Current developer experience

The project already has several strengths for developers:

- a clear source/build split
- separated core, mu-plugin, plugin, and theme layers
- route-aware thinking instead of isolated template thinking
- explicit extension points for motion and asset behavior
- a growing documentation base

The main area still being improved is discoverability.

The architecture is increasingly coherent, but new users still benefit a lot from guided docs and conventions.

## What to expect today

A reasonable expectation today is:

- ReactWP is already capable of powering serious custom WordPress projects
- it is especially well suited to projects that want a stronger frontend application layer
- it still benefits from a developer who is comfortable reading both PHP and React code

In other words, it is already useful in production-minded work, but it is still maturing as a framework product.

## Recommended mindset

If you use ReactWP today, the best mindset is:

- treat it as a strong architectural base
- rely on the documented extension points
- keep project conventions explicit
- expect the framework to continue getting clearer over time

## Summary

ReactWP is currently in a strong and promising stage.

It already has:

- a real route system
- a real loader system
- a real transition system
- a real hybrid SEO model
- a meaningful documentation base

At the same time, it is still evolving toward a more fully standardized and polished framework experience.

In short:

- the foundation is real
- the direction is clear
- the next gains come from polish, conventions, and continued documentation
