# Routes

This document explains how ReactWP handles routes across WordPress, REST, React, and client-side transitions.

## Overview

ReactWP's routing system is built around 3 main steps:

1. WordPress resolves the current route on first render
2. That route is injected into the frontend through `CURRENT_ROUTE`
3. During client-side navigation, the next route is fetched through the `/reactwp/v1/route` REST endpoint

The goal is simple:
- WordPress keeps control of server context
- React takes over for transitions and client-side page changes

## Sources of truth

### 1. `CURRENT_ROUTE`
`CURRENT_ROUTE` is the initial route payload injected by PHP when the application boots.

It is created in:

- [functions.php](https://github.com/studiochampgauche/ReactWP/blob/master/src/themes/reactwp/template/functions.php)

It is used to:
- boot React with the correct page data
- initialize the loader
- provide the first route context

After boot, `CURRENT_ROUTE` should no longer be treated as the main runtime source of truth.

### 2. `RouteContext`
`RouteContext` is the actual active route source inside the React app.

It is created in:

- [App.jsx](https://github.com/studiochampgauche/ReactWP/blob/master/src/themes/reactwp/js/App.jsx)

It is used to:
- store the active route during the lifetime of the application
- update components during client-side navigation
- keep the frontend synchronized with the new page

### 3. REST endpoint
During client-side navigation, the next route is fetched through:

- `/wp-json/reactwp/v1/route?view=/path/`

The endpoint is defined in:

- [rest.php](https://github.com/studiochampgauche/ReactWP/blob/master/src/mu-plugins/plugins/reactwp/template/inc/routes/rest.php)

## Full route lifecycle

A route in ReactWP is handled differently depending on whether it is the first page load or a client-side navigation.

On the first load, WordPress is responsible for resolving the current route and exposing it to the frontend.

After that, the React application becomes responsible for updating the active route, while WordPress provides new route payloads through REST whenever navigation happens on the client.

## First load

On first load:

1. WordPress resolves the current object with `get_queried_object()`
2. The theme builds the route payload
3. The payload is injected into `CURRENT_ROUTE`
4. React boots using `CURRENT_ROUTE`
5. The loader preloads the critical assets for that route

The main code lives in:

- [functions.php](https://github.com/studiochampgauche/ReactWP/blob/master/src/themes/reactwp/template/functions.php)
- [App.jsx](https://github.com/studiochampgauche/ReactWP/blob/master/src/themes/reactwp/js/App.jsx)

## Client-side navigation

When navigating between pages:

1. `PageTransition` blocks navigation
2. The next route is fetched through REST
3. The loader prepares the critical assets for the next route
4. The leave animation runs
5. `blocker.proceed()` lets React switch to the new page
6. Once the new page is rendered, `Loader.display()` injects the critical medias
7. The enter animation runs
8. `RouteContext` becomes the new active route source

The main code lives in:

- [PageTransition.js](https://github.com/studiochampgauche/ReactWP/blob/master/src/themes/reactwp/js/inc/PageTransition.js)
- [Loader.js](https://github.com/studiochampgauche/ReactWP/blob/master/src/themes/reactwp/js/inc/Loader.js)

## Route payload

A ReactWP route is represented by a normalized payload shared between PHP, REST, and React.

## General shape

A route typically returns an object similar to this:

```js
{
    id: 12,
    type: 'page',
    template: 'Default',
    pageName: 'About',
    path: '/about/',
    seo: {
        pageName: 'About'
    },
    mediaGroups: 'home,about',
    data: {
        // ACF fields exposed to the frontend
    }
}
