# Globals

This document explains the main globals used by ReactWP, where they come from, what shape they have, and how they should be understood.

## Overview

ReactWP uses a small set of globals to bridge PHP, WordPress, and the frontend runtime.

Some of these globals originate in PHP and are then localized into JavaScript.

Others exist only at runtime inside the browser.

The most important distinction is:

- some globals are bootstrapping values
- some globals are frontend configuration
- some globals are technical runtime objects

They do not all play the same role.

## Main globals

The most important globals currently used by ReactWP are:

- `CL`
- `SYSTEM`
- `CRITICAL_ASSETS`
- `CURRENT_ROUTE`
- `RWP_SEO`
- `window.loader`
- `window.gscroll`

## `CL`

`CL` exists in two forms in ReactWP.

### PHP

In PHP, `CL` is a constant defined from the current locale.

It is defined in:

- `src/mu-plugins/plugins/reactwp/template/init.php`

Current implementation:

```php
define('CL', substr(get_locale(), 0, 2));
```

Typical PHP values include:

- `'fr'`
- `'en'`

### JavaScript

In JavaScript, `CL` is localized as an object.

It is localized in:

- `src/mu-plugins/plugins/reactwp/template/init.php`

Current structure:

```js
CL.value
```

This means the current language code is accessed in JavaScript through:

```js
CL.value
```

Typical JS values include:

- `CL.value === 'fr'`
- `CL.value === 'en'`

`CL` is used in places such as:

- `Metas.jsx`
- multilingual field naming conventions
- admin-driven language-aware content logic

## `SYSTEM`

`SYSTEM` is a frontend configuration object localized from PHP.

It is localized in:

- `src/mu-plugins/plugins/reactwp/template/init.php`

Current keys include:

- `public`
- `baseUrl`
- `homeUrl`
- `adminUrl`
- `ajaxUrl`
- `restUrl`

Typical usage includes:

- building REST URLs
- building client-side OG URLs
- using site-level frontend config in JavaScript

Example:

```js
SYSTEM.restUrl
SYSTEM.baseUrl
```

## `CRITICAL_ASSETS`

`CRITICAL_ASSETS` is a frontend global localized from PHP.

It is localized in:

- `src/mu-plugins/plugins/reactwp/template/init.php`

Its role is to expose the globally declared critical asset groups used by the loader.

Current structure:

```js
CRITICAL_ASSETS = {
    medias: {
        home: [...]
    },
    fonts: {
        home: [...]
    }
};
```

The exact group names are project-defined.

This object is mainly consumed by:

- `Loader.js`

For more detail, see:

- [`ASSETS`](https://github.com/studiochampgauche/ReactWP/wiki/Assets)
- [`LOADER`](https://github.com/studiochampgauche/ReactWP/wiki/Loader)

## `CURRENT_ROUTE`

`CURRENT_ROUTE` is the initial route payload localized from PHP.

It is localized in:

- `src/themes/reactwp/template/functions.php`

Its role is to boot the React application with the current server-resolved route.

Typical fields include:

- `id`
- `type`
- `template`
- `pageName`
- `path`
- `seo`
- `mediaGroups`
- `data`

Example shape:

```js
CURRENT_ROUTE = {
    id: 12,
    type: 'page',
    template: 'Default',
    pageName: 'About',
    path: '/about/',
    seo: {...},
    mediaGroups: 'about,hero',
    data: {...}
};
```

Important note:

`CURRENT_ROUTE` is mainly a boot payload.

It should not be treated as the long-term runtime route source of truth after the app has started.

At runtime, that role belongs to:

- `RouteContext`

## `RWP_SEO`

`RWP_SEO` is a frontend global localized from PHP by the SEO plugin.

It is localized in:

- `src/plugins/reactwp-seo/template/inc/render.php`

Its role is to expose default SEO values to the client-side SEO layer.

Typical values include:

- blog name
- default description
- default OG image

It is mainly consumed by:

- `src/themes/reactwp/js/inc/Metas.jsx`

Example usage:

```js
RWP_SEO.blogName
RWP_SEO.og_image
```

## `window.loader`

`window.loader` is a browser runtime object created in JavaScript.

It is initialized in:

- `src/themes/reactwp/js/App.jsx`

Its role is to store technical runtime state for the loader pipeline.

Typical properties include:

- `isLoaded`
- `fonts`
- `medias`
- `download`
- `display`
- `init`

Depending on the property, the value may be:

- a promise
- or a plain state value

Examples:

```js
window.loader.download.then(...)
window.loader.display.then(...)
window.loader.fonts.then(...)
window.loader.isLoaded
```

Important note:

`window.loader` is not the route source of truth.

It stores technical loader state, not route business state.

## `window.gscroll`

`window.gscroll` is a browser runtime object used by the current smooth scrolling system.

It is used in places such as:

- loader reveal timing
- page transition scroll locking
- route change scroll reset
- hash navigation

This is a runtime implementation detail of the scrolling layer rather than a PHP-localized boot value.

## PHP-origin vs runtime-only globals

It is useful to separate globals into two families.

### PHP-origin globals

These originate in PHP and are then exposed to JavaScript:

- `CL`
- `SYSTEM`
- `CRITICAL_ASSETS`
- `CURRENT_ROUTE`
- `RWP_SEO`

### Runtime-only globals

These exist mainly in the browser runtime:

- `window.loader`
- `window.gscroll`

This distinction helps avoid mixing content boot data with technical runtime state.

## Source of truth vs technical runtime

One of the most important distinctions in ReactWP is:

- `CURRENT_ROUTE` is a boot payload global
- `RouteContext` is the runtime route source of truth
- `window.loader` is technical runtime state

This means it is valid to use:

- `window.loader.download.then(...)`
- `window.loader.display.then(...)`

But route business logic should still be driven by:

- `CURRENT_ROUTE` during boot
- `RouteContext` during runtime

## Best practices

### Do not treat all globals as equivalent

Some are configuration, some are boot payloads, and some are runtime technical objects.

### Keep route truth in the route system

Use `RouteContext` for active route logic and keep `window.loader` focused on the loading pipeline.

### Use globals intentionally

If a value is already exposed through a meaningful global such as `SYSTEM` or `CRITICAL_ASSETS`, use it instead of rebuilding the same information elsewhere.

## Summary

ReactWP uses a small set of globals to connect PHP and the frontend runtime.

The main ones are:

- `CL`
- `SYSTEM`
- `CRITICAL_ASSETS`
- `CURRENT_ROUTE`
- `RWP_SEO`
- `window.loader`
- `window.gscroll`

In short:

- some globals bootstrap the app
- some globals configure the frontend
- some globals track runtime technical state
- and `CL` specifically exists both as a PHP constant and a JavaScript object
