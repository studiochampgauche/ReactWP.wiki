# Template Conventions

This document explains the current template conventions in ReactWP and recommends a clear strategy for naming, assigning, and rendering templates.

## Overview

ReactWP resolves frontend templates from route data.

That means template behavior is not only a React concern.

It also touches:

- admin field conventions
- route payload shaping
- React template registration
- fallback behavior

This page focuses on the conventions that keep that system understandable.

## Main files

The most important template-related files are:

- `src/themes/reactwp/template/functions.php`
- `src/mu-plugins/plugins/reactwp/template/inc/routes/rest.php`
- `src/mu-plugins/plugins/reactwp/template/inc/admin.php`
- `src/themes/reactwp/js/App.jsx`
- `src/themes/reactwp/js/templates/`

## Current implementation

The current implementation works like this:

1. the admin setup can expose a `react_template` field
2. PHP extracts `react_template` from ACF
3. that value becomes `template` in the route payload
4. React reads `currentRoute.template`
5. `App.jsx` resolves the matching React component from the `templates` map
6. if no match exists, ReactWP falls back to `Default`

## Current admin field

The framework currently creates a field named:

- `react_template`

This field is registered through the admin setup in:

- `src/mu-plugins/plugins/reactwp/template/inc/admin.php`

It is one of the main bridges between content context and the frontend application template layer.

## Current runtime lookup

The current runtime lookup is:

```js
const Template = templates[currentRoute.template] || templates.Default;
```

This means template names must match the keys used in the `templates` map.

## Naming convention

The clearest convention is:

- use PascalCase template names
- use the same name in ACF, route payloads, and the React template registry
- use the same name for the component file when possible

Examples:

- `Default`
- `Author`
- `Term`
- `Search`
- `Project`

This makes the template pipeline easier to read across PHP and React.

## File naming convention

A clean convention is:

- `Default.jsx`
- `Author.jsx`
- `Term.jsx`
- `Search.jsx`

and matching registry entries such as:

```js
const templates = {
    Default: lazy(() => import('./templates/Default')),
    Author: lazy(() => import('./templates/Author')),
    Term: lazy(() => import('./templates/Term'))
};
```

## Recommended assignment strategy

There are two main strategies a project can use.

## Strategy 1: admin-driven templates everywhere

In this strategy:

- posts, pages, custom post types, users, and terms all rely on the `react_template` field

This is flexible, but it can also become less predictable if the project allows too many free-form values.

## Strategy 2: mixed convention

A cleaner long-term convention for many projects is:

- posts, pages, and custom post types choose their template through `react_template`
- user routes use a fixed template such as `Author`
- term routes use a fixed template such as `Term`

This keeps editorial flexibility where it matters most while making framework-level route contexts easier to reason about.

## Why the mixed convention is often stronger

It gives you:

- flexible templates for content-driven pages
- stable conventions for author and taxonomy routes
- fewer ambiguous template values across non-post contexts

This is not yet a hardcoded framework rule in the current code, but it is a strong convention to consider if you want the system to feel more standardized.

## Fallback convention

The current fallback is:

- `Default`

This is a good convention to keep because it provides a stable safe template whenever a route payload is missing a valid match.

## Template responsibilities

A React template should mainly be responsible for:

- rendering route data
- defining the page structure
- exposing stable DOM targets for medias when needed

A template should usually not be the place where:

- route resolution happens
- route payload shaping happens
- loader orchestration happens

Those concerns belong to other layers of the framework.

## Media placeholder convention

If a template expects route-aware critical medias, it should provide stable placeholder targets that match the declared asset targets.

Examples of existing conventions include structures such as:

- `.inner-img .img`
- `.inner-video .video`
- `.inner-audio .audio`

This keeps templates aligned with the loader display logic.

## Best practices

### Keep names stable

Do not rename template keys casually once routes, ACF fields, and template imports depend on them.

### Prefer explicit registry entries

Manual template registration is easier to audit than implicit auto-discovery.

### Keep `Default` as the safe fallback

This gives the frontend a predictable recovery path.

### Standardize route-context templates when useful

Using fixed names such as `Author` and `Term` for route-specific contexts can make the framework easier to understand.

## Summary

ReactWP templates work best when they follow a clear naming and assignment convention.

The key ideas are:

- use predictable PascalCase names
- keep the route payload and template registry aligned
- use `Default` as the fallback
- consider fixed contextual names like `Author` and `Term` where appropriate

In short:

- `TEMPLATE-CONVENTIONS.md` is about keeping the template layer understandable across PHP, ACF, routes, and React
