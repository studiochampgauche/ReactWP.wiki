# Routes

This document explains how ReactWP handles routes across WordPress, REST, React, and client-side transitions.

## Overview

ReactWP's route system is built around 3 main steps:

1. WordPress resolves the current route on first render.
2. That route is injected into the frontend through `CURRENT_ROUTE`.
3. During client-side navigation, the next route is fetched through the `/reactwp/v1/route` REST endpoint.

The goal is simple:

- WordPress keeps control of server context.
- React takes over for transitions and client-side page changes.

## Sources of truth

ReactWP uses different route sources depending on the moment in the application lifecycle.

### `CURRENT_ROUTE`

`CURRENT_ROUTE` is the initial route payload injected by PHP when the application boots.

It is created in `src/themes/reactwp/template/functions.php`.

It is used to:

- boot React with the correct page data
- initialize the loader
- provide the first route context

After boot, `CURRENT_ROUTE` should no longer be treated as the main runtime source of truth.

### `RouteContext`

`RouteContext` is the actual active route source inside the React app.

It is created in `src/themes/reactwp/js/App.jsx`.

It is used to:

- store the active route during the lifetime of the application
- update components during client-side navigation
- keep the frontend synchronized with the new page

### REST endpoint

During client-side navigation, the next route is fetched through:

- `/wp-json/reactwp/v1/route?view=/path/`

The endpoint is defined in `src/mu-plugins/plugins/reactwp/template/inc/routes/rest.php`.

## Full route lifecycle

A route in ReactWP is handled differently depending on whether it is the first page load or a client-side navigation.

On the first load, WordPress is responsible for resolving the current route and exposing it to the frontend.

After that, the React application becomes responsible for updating the active route, while WordPress provides new route payloads through REST whenever navigation happens on the client.

## First load

On first load:

1. WordPress resolves the current object with `get_queried_object()`.
2. The theme builds the route payload.
3. The payload is injected into `CURRENT_ROUTE`.
4. React boots using `CURRENT_ROUTE`.
5. The loader preloads the critical assets for that route.

The main code lives in:

- `src/themes/reactwp/template/functions.php`
- `src/themes/reactwp/js/App.jsx`

## Client-side navigation

When navigating between pages:

1. `PageTransition` blocks navigation.
2. The next route is fetched through REST.
3. The loader prepares the critical assets for the next route.
4. The leave animation runs.
5. `blocker.proceed()` lets React switch to the new page.
6. Once the new page is rendered, `Loader.display()` injects the critical medias.
7. The enter animation runs.
8. `RouteContext` becomes the new active route source.

The main code lives in:

- `src/themes/reactwp/js/inc/PageTransition.js`
- `src/themes/reactwp/js/inc/Loader.js`

## Route payloads

In ReactWP, a route is not only a URL. It is converted into a structured data object shared between WordPress, the REST API, and the React app.

The important detail is that the initial boot payload and the current REST payload are very close, but not perfectly identical yet.

## Boot payload

The initial route payload is created in `src/themes/reactwp/template/functions.php`.

It currently looks like this:

```js
{
    id: 12,
    type: 'page',
    template: 'Default',
    pageName: 'About',
    path: '/about/',
    seo: {
        // SEO data
    },
    mediaGroups: 'home,about',
    data: {
        // ACF fields exposed to the frontend
    }
}
```

## REST payload

The client-side route payload is created in `src/mu-plugins/plugins/reactwp/template/inc/routes/rest.php`.

It currently looks like this:

```js
{
    id: 12,
    type: 'page',
    pageName: 'About',
    path: '/about/',
    seo: {
        // SEO data
    },
    mediaGroups: 'home,about',
    data: {
        // ACF fields exposed to the frontend
    }
}
```

## Fields

### `id`

Context identifier.

Examples:

- post/page/CPT: `12`
- user: `'user_4'`
- term: `'term_7'`

### `type`

Logical route type.

Examples:

- `page`
- `post`
- `user`
- `term`

### `template`

Expected React template for the page.

### `pageName`

Human-readable page name.

Used for:

- page titles
- some meta fallbacks
- UI display logic

### `path`

URL pathname relative to the site root.

Examples:

- `/`
- `/about/`
- `/author/john/`

### `seo`

SEO data for the route.

Typically contains:

- titles
- descriptions
- OG image
- a `pageName` fallback

### `mediaGroups`

List of critical media groups that should be loaded for the route.

It can be:

- a string where each group is separated by a comma
- empty if no media groups are needed

Example:

- `'home,projects'`

### `data`

Object containing ACF fields exposed to the frontend.

## PHP route resolution

The current route system supports 3 main contexts.

### Posts, pages, and custom post types

The REST endpoint first attempts to resolve the path to a WordPress post using:

```php
$post_id = url_to_postid($url);
```

If an ID is found:

- the object becomes a `WP_Post`
- the final ID is the post ID
- the final type is `$obj->post_type`

### Authors

If no post is found, ReactWP then attempts to resolve the route as an author archive:

```php
if(($segments[0] ?? null) === 'author' && !empty($segments[1])){
    $obj = get_user_by('slug', $segments[1]);
}
```

If a user is found:

- the final ID becomes `user_{ID}`
- the final type becomes `user`

### Terms

If no author is found, ReactWP then attempts to resolve the route as a public taxonomy term.

The system:

- loops through public taxonomies
- tries to resolve a term by slug
- compares the real term path to the requested path

If it matches:

- the final ID becomes `term_{term_id}`
- the final type becomes `term`

The resolution code lives in:

- `src/mu-plugins/plugins/reactwp/template/inc/routes/rest.php`

## ACF field group resolution

ACF field groups are not resolved the same way for every context.

### Post

```php
acf_get_field_groups(['post_id' => $id]);
```

### User

```php
acf_get_field_groups([
    'user_id' => $obj->ID,
    'rest' => true
]);
```

### Term

```php
acf_get_field_groups([
    'term_id' => $obj->ID,
    'rest' => true
]);
```

ReactWP then:

- filters active groups
- filters groups with `show_in_rest`
- reads each field
- extracts `seo`
- extracts `media_groups`
- places the remaining fields into `data`

## Route creation in PHP

The initial route payload is created in the theme at boot time.

The theme:

- resolves the queried object
- determines the route type
- resolves the page name
- reads ACF groups and fields
- extracts SEO data
- extracts media groups
- injects everything into `CURRENT_ROUTE`

This happens in:

- `src/themes/reactwp/template/functions.php`

The REST endpoint then recreates the same logic for client-side navigations.

This happens in:

- `src/mu-plugins/plugins/reactwp/template/inc/routes/rest.php`

## Routes inside React

### Initialization

Inside React:

- `RouteContext` is created in `src/themes/reactwp/js/App.jsx`
- `currentRoute` is initialized using `CURRENT_ROUTE`

Example:

```jsx
const [currentRoute, setCurrentRoute] = useState(CURRENT_ROUTE);
```

### Consumption

Components then consume `currentRoute` from the context.

Example:

```jsx
const { currentRoute } = useContext(RouteContext);
```

The page is then rendered using:

- `Metas`
- the matching React template
- the route props

### Runtime updates

During client-side navigation:

- `PageTransition` fetches the next route
- calls `setCurrentRoute(newRouteData)`
- React rerenders using the new route

This allows the application to:

- keep the same SPA flow
- change metas and templates
- update route-specific medias and ACF data

## Relationship with the Loader

The loader is not the business source of truth for routes.

The loader:

- reads the active route
- preloads critical assets
- injects medias into targets
- manages the technical loading pipeline

The route itself remains owned by:

- `CURRENT_ROUTE` at boot
- `RouteContext` afterwards

In other words:

- routes describe what page is active
- the loader reacts to that route and prepares the visual layer

## Important notes

### `CURRENT_ROUTE` is not the runtime route

`CURRENT_ROUTE` is mainly useful for the first page load.

After that, the actual active route should come from `RouteContext`.

### The route payload should stay stable

The more consistent the route payload remains between:

- PHP boot payload
- REST payload
- React consumption

the easier the framework becomes to maintain.

A stable route payload also makes it easier to:

- create predictable templates
- manage route-specific SEO
- preload route-specific assets
- extend the framework later

### `window.loader` is not the route source of truth

`window.loader` stores technical runtime state for the loader pipeline.

Depending on the property, this state can be either:
- a promise, such as `download`, `display`, `fonts`, `medias`, or `init`
- or a plain state value, such as `isLoaded`

These values can be used to coordinate loading steps.

Examples:

- `window.loader.download.then(...)`
- `window.loader.display.then(...)`
- `window.loader.fonts.then(...)`

However, `window.loader` should not become the place where route business logic lives.

The active route itself should remain owned by:

- `CURRENT_ROUTE` during boot
- `RouteContext` during runtime

## Summary

ReactWP's route system follows this logic:

- WordPress resolves the first route
- the theme injects it into `CURRENT_ROUTE`
- React boots with that route
- `RouteContext` becomes the runtime source of truth
- `PageTransition` fetches future routes through REST
- `Loader` preloads and displays the critical assets associated with each route

In short:

- PHP provides the initial route context
- REST provides future routes
- React owns the active route at runtime
- the loader orchestrates the visual experience around that route
