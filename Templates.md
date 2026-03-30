# Templates

This document explains how ReactWP resolves and renders React templates from route data, how templates are registered, what props they receive, and how fallback behavior works.

## Overview

In ReactWP, templates are React components selected from route data.

They are not chosen by WordPress PHP templates at render time inside the frontend app.

Instead, the route payload contains a template name and the React app maps that name to a component.

In short, the template system answers this question:

which React component should render the current route?

## Main files

The main template-related files are:

- `src/themes/reactwp/js/App.jsx`
- `src/themes/reactwp/js/templates/Default.jsx`
- `src/themes/reactwp/js/templates/NotFound.jsx`
- `src/themes/reactwp/template/functions.php`

## Template flow

The template flow in ReactWP is:

1. PHP builds the route payload
2. the payload includes a `template` value
3. React receives that route through `CURRENT_ROUTE` or `RouteContext`
4. the app looks up the matching template component
5. the route is rendered with that component

This means template resolution is data-driven.

## Template source

At boot, the template value comes from the initial route payload defined in:

- `src/themes/reactwp/template/functions.php`

The current implementation extracts it from ACF through:

- `react_template`

and then exposes it as:

- `template`

inside `CURRENT_ROUTE`.

Example:

```php
if(isset($acf['react_template'])){
    $pageTemplate = $acf['react_template'];
    unset($acf['react_template']);
}
```

Then:

```php
'template' => $pageTemplate,
```

## Runtime route templates

At runtime, the React app reads the current route from:

- `RouteContext`

and looks up the corresponding template in `App.jsx`.

The current lookup is:

```js
const Template = templates[currentRoute.template] || templates.Default;
```

This means:

- if the requested template exists in the map, ReactWP renders it
- if it does not exist, ReactWP falls back to `Default`

## Template registry

Templates are registered in `App.jsx` through a plain object map.

Current example:

```js
const templates = {
    Default: lazy(() => import('./templates/Default'))
};
```

This map is the current source of truth for which React templates the app can render.

## Current state

At the moment, the active template map only includes:

- `Default`

There is also a `NotFound.jsx` file in the templates folder, but it is not currently part of the `templates` map used by route rendering.

That means the current runtime fallback is:

- `Default`

not `NotFound`

## Adding a template

To add a new template, the current system expects 2 things:

1. create the React component inside `src/themes/reactwp/js/templates/`
2. register it in the `templates` object in `App.jsx`

Example:

```js
const templates = {
    Default: lazy(() => import('./templates/Default')),
    About: lazy(() => import('./templates/About')),
    Author: lazy(() => import('./templates/Author')),
    Term: lazy(() => import('./templates/Term'))
};
```

Once the map contains the template, a route can render it as long as its `template` value matches the map key.

## Template naming

Template resolution is string-based.

That means this route:

```js
{
    template: 'Author'
}
```

expects a matching registry entry:

```js
Author: lazy(() => import('./templates/Author'))
```

The names must match exactly.

## Route props passed to templates

The current route element builds a `routeProps` object and spreads it into the template.

Current props include:

- `id`
- `type`
- `template`
- `pageName`
- `path`
- `mediaGroups`
- `data`

This happens in:

- `src/themes/reactwp/js/App.jsx`

Example:

```js
const routeProps = {
    id: currentRoute.id,
    type: currentRoute.type,
    template: currentRoute.template,
    pageName: currentRoute.pageName,
    path: currentRoute.path,
    mediaGroups: currentRoute.mediaGroups,
    data: currentRoute.data
};
```

Then:

```jsx
<Template {...routeProps} />
```

## What a template should expect

A React template should be written as a route-aware page component.

That usually means it can rely on receiving:

- identity information such as `id` and `type`
- display information such as `pageName`
- route context such as `path`
- route asset metadata such as `mediaGroups`
- ACF content through `data`

This lets templates stay focused on presentation while the route system provides the page data.

## Example template

A simple template can look like this:

```jsx
'use strict';
import React from 'react';

const About = ({ pageName, data }) => {
    return (
        <section>
            <h1>{pageName}</h1>
            <div>{data?.intro}</div>
        </section>
    );
};

export default About;
```

## Lazy loading

Templates are currently imported with:

- `React.lazy(...)`

This means template code is split and loaded lazily when needed.

That keeps the template layer more flexible and avoids forcing every template into the first bundle.

## Relationship with routes

The template system depends directly on route payloads.

The route tells ReactWP which template should be rendered.

Because of that, a stable route payload shape is important for template predictability.

In other words:

- routes provide the template name
- the template registry resolves that name
- the template receives route props

## Relationship with WordPress

WordPress is responsible for creating the initial route payload.

That includes the initial `template` value injected into `CURRENT_ROUTE`.

At the moment, the frontend template layer is therefore driven by WordPress data, but rendered entirely in React.

This is one of the key hybrid ideas in ReactWP:

- WordPress decides the page context
- React decides the component tree

## Relationship with SEO and assets

Templates do not own everything about a route.

Alongside the template render:

- `Metas` consumes route SEO data
- the loader consumes route asset group data

So a route usually drives 3 things at once:

- the template component
- the SEO output
- the critical asset selection

## Fallback behavior

The current fallback behavior is simple:

```js
templates[currentRoute.template] || templates.Default
```

If a template name is missing, unknown, or not registered, ReactWP falls back to `Default`.

This keeps the app from crashing because of one missing template mapping.

## Best practices

### Keep template names stable

Because resolution is string-based, frequent renaming can easily create mismatches between:

- route payloads
- ACF values
- React template map keys

### Keep templates focused on rendering

Templates should primarily render route data.

They should not become the place where route resolution rules or loading pipeline logic live.

### Register every template explicitly

The current registry is manual by design.

That makes the mapping easy to audit and understand.

### Use a clear fallback

Keeping `Default` as a known safe fallback makes the system easier to reason about.

## Important notes

### The template map is currently manual

ReactWP does not auto-discover templates from the filesystem.

If a template file exists but is not registered in `App.jsx`, it will not be resolved by name.

### Template parity between boot and runtime matters

If the initial route payload contains a template value but future route payloads do not, the system becomes inconsistent.

For a clean route system, both boot and runtime route payloads should expose the same template field.

### Templates are React concerns, not PHP view files

Even though WordPress provides the route context, the rendered page component in the application layer is a React template.

## Summary

ReactWP templates are resolved from route data and rendered through a manual React template registry.

They:

- receive a `template` name from the route payload
- are mapped through the `templates` object in `App.jsx`
- receive route props such as `id`, `type`, `pageName`, `path`, `mediaGroups`, and `data`
- fall back to `Default` when no registered match exists

In short:

- WordPress defines the route context
- the route payload defines the template name
- React resolves and renders the matching template component
