# Adding a Route Type

This document explains how to think about adding a new route type to ReactWP and which parts of the system need to stay aligned when you do it.

## Overview

Adding a route type in ReactWP is not only a REST change.

A route type usually touches several layers at once:

- PHP route resolution
- route payload creation
- React route rendering
- template mapping
- SEO behavior
- potentially asset groups and template conventions

This is because a route type is not just a URL match.

It is a full route payload that the application layer needs to understand.

## Current route types

The current system already supports:

- posts, pages, and custom post types
- authors
- taxonomy terms

The current REST route resolution order is:

1. post / page / CPT
2. author
3. term

This logic currently lives in:

- `src/mu-plugins/plugins/reactwp/template/inc/routes/rest.php`

## What "adding a route type" really means

To add a route type, ReactWP needs to know:

- how to recognize the route from a path
- what object it represents
- what `id` and `type` should be returned
- what `pageName` should be
- what `template` should be
- what `path` should be
- what SEO data should be exposed
- what route `data` should be sent to React

In other words, you are extending the route contract, not just adding another conditional.

## The route payload must stay consistent

When adding a route type, try to keep the route payload shape aligned with the existing route system.

A route payload should still feel like:

```js
{
    id: ...,
    type: ...,
    template: ...,
    pageName: ...,
    path: ...,
    seo: ...,
    mediaGroups: ...,
    data: ...
}
```

The exact values will differ, but the overall shape should remain predictable.

## Main places to update

When adding a route type, the main places to review are:

- `src/mu-plugins/plugins/reactwp/template/inc/routes/rest.php`
- `src/themes/reactwp/template/functions.php`
- `src/themes/reactwp/js/App.jsx`
- `src/themes/reactwp/js/templates/`
- `src/plugins/reactwp-seo/template/init.php`

## Step 1: resolve the route in REST

The REST route handler is where ReactWP decides what object a path refers to during client-side navigation.

That means the first step is:

- add logic in `rest.php` that can recognize and resolve the new path

Examples of possible future route types might include:

- a search route
- a custom archive route
- a special virtual route

When adding a new resolver, be careful about:

- resolution order
- ambiguity with existing route types
- path normalization

## Step 2: build the route payload

Once the route is resolved to an object or context, ReactWP still needs a payload.

That payload should define:

- `id`
- `type`
- `template`
- `pageName`
- `path`
- `seo`
- `mediaGroups`
- `data`

This is the step where the new route type becomes useful to the frontend.

## Step 3: align first load and runtime

This is one of the most important rules.

If a route type exists during client-side navigation, it should also make sense during the initial PHP boot flow when possible.

That means:

- update the route creation logic in `src/themes/reactwp/template/functions.php`
- update the runtime route creation logic in `src/mu-plugins/plugins/reactwp/template/inc/routes/rest.php`

If only one of those two places supports the new route type, the system becomes inconsistent.

## Step 4: choose a template strategy

Every route type should have a clear template strategy.

Typical approaches are:

- a route-specific fixed template such as `Author` or `Term`
- an admin-driven template field for post-like objects
- a project convention with a known fallback such as `Default`

After choosing the template name, make sure it is registered in:

- `src/themes/reactwp/js/App.jsx`

and implemented in:

- `src/themes/reactwp/js/templates/`

## Step 5: decide what `data` means for that route

The `data` field should stay useful and predictable.

Ask:

- what content does the frontend need for this route type?
- does it come from ACF?
- does it come from WordPress core fields?
- does it need transformation before it becomes useful in React?

Keep the route payload readable instead of dumping unrelated values into `data`.

## Step 6: review SEO behavior

If the new route type affects SEO, review:

- `src/plugins/reactwp-seo/template/init.php`

You may need to define:

- title behavior
- description behavior
- OG type
- URL logic
- robots behavior

This is especially important for routes that are not simple singular posts.

## Step 7: review assets and templates

If the new route type uses:

- route-specific medias
- route-specific font groups
- a new placeholder structure

then review:

- asset group naming
- `mediaGroups`
- template markup targets
- loader expectations

The route payload, assets, and templates should work together.

## Example extension mindset

Suppose you want to add a search route type.

A clean approach might be:

1. detect search paths in the REST resolver
2. return a route payload with:
   - `type: 'search'`
   - `template: 'Search'`
   - `pageName` based on the search query
   - route-specific `seo`
   - route-specific `data`
3. add a matching PHP boot version when the initial request is a search page
4. register `Search` in the template registry
5. create `Search.jsx`
6. review SEO title and robots behavior if needed

The important part is not the exact implementation.

The important part is updating all the relevant layers, not only one.

## Best practices

### Keep the payload shape stable

A new route type should still fit the same mental model as existing routes.

### Keep resolution order explicit

If multiple route types could match a path, the order matters.

Make that choice intentionally.

### Keep boot and runtime aligned

Do not let first-load and client-side route behavior drift apart.

### Keep template naming deliberate

Use predictable names and register them explicitly in the React app.

### Keep route types understandable

A route type should solve a real need and be easy to explain.

If a new route type feels hard to describe, the abstraction may not be clean yet.

## Summary

Adding a route type in ReactWP means extending a full route pipeline, not just adding a new URL match.

A clean route type should define:

- how the path is resolved
- what payload is returned
- which template should render it
- how SEO should behave
- how boot and runtime stay aligned

In short:

- extend the resolver
- extend the payload
- extend the template layer
- keep the route contract consistent across the whole framework
